# 魚拓 URL のリプライ投稿 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 同じ実行で投稿したツイートについて、魚拓を取得できたら元ツイートへのリプライで魚拓 URL を投稿する。

**Architecture:** `XNotifier` は直近の投稿で得たツイート ID を `last_tweet_id` に保持し、`reply_with_archive()` でリプライを投稿する（`_post_tweet()` は bool を返したまま。既存の多数のモックを壊さないため）。`main()` は通知が `"sent"` だった件のツイート ID と、`_archive_outages()` が取得した魚拓 URL を `_PendingNotification` に載せ、魚拓の後の新しい手順でリプライを送ってから最後の保存を行う。

**Tech Stack:** Python 3.14, tweepy（`Client.create_tweet(text=..., in_reply_to_tweet_id=...)`）, pytest + pytest-mock

**Spec:** `docs/superpowers/specs/2026-11-29-archive-reply-design.md`

## Global Constraints

- リプライ本文: `魚拓（元ページが削除された場合はこちら）: <魚拓URL>`（文字列はこのまま）
- リプライも月間カウンタに数える（`increment_notification_count()`）。`can_send_notification()` が False、または `should_notify_change(sm, "status_change")` が False ならリプライしない
- ベストエフォート: リプライの失敗・例外は WARNING のみ。終了コード・通知済みマーク・`failed_outage_ids` に反映せず、再試行しない
- リプライしない件: 通知が `"skipped"`、403 duplicate で成功扱い（ID 不明）、DRY RUN（魚拓自体を取らないので対象が生じない）
- docstring・コメント・ログは日本語。テストは `Test...` クラスでグルーピング
- コミット前に `uv run ruff check --fix . && uv run ruff format .`

## Review Focus

1. 前の投稿が成功し次の投稿が失敗/duplicate になったとき、古い `last_tweet_id` が残って別ツイートにリプライしてしまう → `_post_tweet()` の冒頭で必ず `None` に戻す（Task 1 のテストで固定）
2. 通知で月間上限ちょうどに達した直後の実行内リプライ → リプライしない（Task 2）
3. リプライの投稿関数が `requests` の例外を投げる → `main()` は 0 を返し、通知済みマーク・魚拓記録は保存される（Task 2）
4. 通知が `"skipped"` で魚拓だけ取れた件 → リプライしない（Task 2）
5. リプライ成功時にカウンタが +1 され、その値が state.json に保存される（Task 2）

---

### Task 1: XNotifier にツイート ID の保持とリプライ投稿を追加する

**Files:**
- Modify: `src/notifier.py`（`__init__`、`_post_tweet`、新メソッド `reply_with_archive`）
- Modify: `tests/conftest.py`（`notifier` フィクスチャで `instance.last_tweet_id = None` を設定）
- Test: `tests/test_notifier.py`（`TestPostTweetErrors` に追加、新クラス `TestReplyWithArchive`）

**Interfaces:**
- Produces:
  - `XNotifier.last_tweet_id: str | None` — 直近の `_post_tweet()` で実際に投稿できたツイートの ID。DRY RUN・失敗・duplicate・`response.data` なしでは `None`
  - `XNotifier._post_tweet(self, message: str, in_reply_to_tweet_id: str | None = None) -> bool` — `in_reply_to_tweet_id` があれば `create_tweet(text=message, in_reply_to_tweet_id=...)`、無ければ従来通り `create_tweet(text=message)`
  - `XNotifier.reply_with_archive(self, tweet_id: str, archive_url: str) -> bool`

- [ ] **Step 1: 失敗するテストを書く**

`TestPostTweetErrors` の `failing_notifier` と同じ要領で `notifier.client = mocker.Mock()` を使う。

```python
class TestLastTweetId:
    def test_success_sets_last_tweet_id(self, mocker, notifier):
        mocker.patch("src.notifier.DRY_RUN", False)
        notifier.client = mocker.Mock()
        notifier.client.create_tweet.return_value = mocker.Mock(data={"id": "111"})
        assert notifier._post_tweet("hello") is True
        assert notifier.last_tweet_id == "111"

    def test_failure_after_success_clears_last_tweet_id(self, mocker, notifier):
        """前回の ID が残ると別のツイートにリプライしてしまう"""
        mocker.patch("src.notifier.DRY_RUN", False)
        notifier.client = mocker.Mock()
        notifier.client.create_tweet.side_effect = [
            mocker.Mock(data={"id": "111"}),
            tweepy.TweepyException("api error"),
        ]
        notifier._post_tweet("first")
        assert notifier._post_tweet("second") is False
        assert notifier.last_tweet_id is None

    def test_duplicate_clears_last_tweet_id(self, mocker, notifier):
        # 1 回目成功（id=111）→ 2 回目 _forbidden("... duplicate content.")
        # → 戻り値 True、last_tweet_id is None

    def test_dry_run_leaves_last_tweet_id_none(self, mocker, sample_outage):
        mocker.patch("src.notifier.DRY_RUN", True)
        notifier = XNotifier()
        notifier.notify_new_outage(sample_outage)
        assert notifier.last_tweet_id is None


class TestReplyWithArchive:
    def test_posts_reply_to_given_tweet(self, mocker, notifier):
        mocker.patch("src.notifier.DRY_RUN", False)
        notifier.client = mocker.Mock()
        notifier.client.create_tweet.return_value = mocker.Mock(data={"id": "222"})
        url = "https://web.archive.org/web/20261113010726/https://www.toshima.co.jp/trouble/detail/123"
        assert notifier.reply_with_archive("111", url) is True
        notifier.client.create_tweet.assert_called_once_with(
            text=f"魚拓（元ページが削除された場合はこちら）: {url}",
            in_reply_to_tweet_id="111",
        )

    def test_reply_failure_returns_false(self, mocker, notifier):
        # create_tweet が requests.exceptions.ConnectionError → False（例外を伝播しない）
```

- [ ] **Step 2: 失敗を確認する**

Run: `uv run pytest tests/test_notifier.py -k "LastTweetId or ReplyWithArchive" -v`
Expected: FAIL（`AttributeError: ... last_tweet_id` / `reply_with_archive`）

- [ ] **Step 3: 実装する**

`__init__` で `self.last_tweet_id: str | None = None`。`_post_tweet()` の冒頭（DRY RUN 判定より前）で `self.last_tweet_id = None`、成功時のみ `response.data["id"]` を `str` で入れる（`response.data` が無ければ `None` のまま）。`reply_with_archive()` は本文を組み立てて `_post_tweet(message, in_reply_to_tweet_id=tweet_id)` を返す（本文は URL 1 つで 280 以内に収まるので切り詰めは不要）。既存呼び出しの `create_tweet(text=message)` の引数は変えない（既存テストの assert を壊さないため）。conftest の `notifier` フィクスチャにも `instance.last_tweet_id = None` を足す。

- [ ] **Step 4: 通過を確認する**

Run: `uv run pytest tests/test_notifier.py tests/test_conftest_guard.py -v`
Expected: 全件 PASS

- [ ] **Step 5: コミット**

```bash
uv run ruff check --fix . && uv run ruff format .
git add src/notifier.py tests/conftest.py tests/test_notifier.py
git commit -m "feat: 投稿したツイート ID を保持し魚拓のリプライを投稿できるようにする"
```

---

### Task 2: main() で魚拓の取得後に元ツイートへリプライする

**Files:**
- Modify: `src/main.py`（`_PendingNotification`、通知ループ、`_archive_outages`、新ヘルパー `_reply_with_archives`、手順 8 と 9 の間）
- Test: `tests/test_main.py`（新クラス `TestArchiveReply`）
- Modify: `CLAUDE.md`（「魚拓取得（Wayback Machine）」節）、`README.md`（192 行目「魚拓の URL はツイートには載せません」を含む魚拓節）

**Interfaces:**
- Consumes: Task 1 の `XNotifier.last_tweet_id`、`XNotifier.reply_with_archive(tweet_id, archive_url) -> bool`
- Produces:
  - `_PendingNotification` に `tweet_id: str | None = None`、`archive_url: str | None = None` を追加（既定値つき、末尾）
  - `_reply_with_archives(state_manager: StateManager, notifier: XNotifier, targets: list[_PendingNotification]) -> tuple[int, int]` — `(投稿件数, 失敗件数)`。`tweet_id` と `archive_url` が両方ある件だけを対象にする

- [ ] **Step 1: 失敗するテストを書く**

既存の `allow_sending`・`archiver`・`fetch`・`_write_state`・`_read_state`・`_archived` を使う。投稿は `src.main.XNotifier._post_tweet` を、ID を設定する副作用つきでモックする:

```python
def _posting(mocker, ids):
    """呼ばれるたびに last_tweet_id を ids の順に設定して True を返す _post_tweet"""
    it = iter(ids)
    def fake(self, message, in_reply_to_tweet_id=None):
        self.last_tweet_id = next(it)
        return True
    return mocker.patch("src.main.XNotifier._post_tweet", autospec=True, side_effect=fake)


class TestArchiveReply:
    def test_replies_archive_url_to_sent_tweet(...):
        # 新規 1 件、_posting(mocker, ["111", "222"])、archiver.archive.side_effect = _archived
        # main() == 0
        # 2 回目の _post_tweet 呼び出しの in_reply_to_tweet_id == "111"、
        # 本文が _archived(new.url) の URL を含む
        # 保存後の stats.total_notifications_this_month == 2

    def test_no_reply_when_archive_failed(...):
        # archiver.archive.return_value = None → _post_tweet は 1 回だけ、カウンタ 1

    def test_no_reply_when_notification_skipped(...):
        # 月間上限（count=MONTHLY_TWEET_LIMIT）で新規通知が skipped、魚拓は取得
        # → _post_tweet 呼び出し 0 回

    def test_no_reply_when_limit_reached_by_notification(...):
        # count=MONTHLY_TWEET_LIMIT - 1、新規 1 件 → 通知で上限到達 → リプライなし、カウンタ == 上限

    def test_no_reply_when_reduced_ratio_reached(...):
        # count=int(MONTHLY_TWEET_LIMIT * 0.90) - 1、新規 1 件 → 通知後 90% 到達 → リプライなし

    def test_no_reply_without_tweet_id(...):
        # _post_tweet を last_tweet_id を設定しない True でモック（duplicate 相当）→ 呼び出し 1 回

    def test_reply_exception_does_not_affect_exit_code(...):
        # 1 回目は ID "111" を設定して True、2 回目（リプライ）は requests.exceptions.ConnectionError
        # → main() == 0、notified_statuses と archives が保存される、カウンタ 1
```

- [ ] **Step 2: 失敗を確認する**

Run: `uv run pytest tests/test_main.py -k TestArchiveReply -v`
Expected: FAIL（リプライが呼ばれない）

- [ ] **Step 3: 実装する**

- `main()` で `notifier = XNotifier()` を変数に取り、ループで `result == "sent"` なら `item.tweet_id = notifier.last_tweet_id`
- `_archive_outages()` で `record_archive()` の直後に `item.archive_url = archived_url`
- `_reply_with_archives()`: 対象ごとに `can_send_notification()` と `should_notify_change(sm, "status_change")` を評価し、False なら INFO を出してスキップ（失敗に数えない）。`reply_with_archive()` を `try/except Exception` で包み、True なら `increment_notification_count()`、False/例外は WARNING で失敗に数える
- 手順 8（魚拓）と手順 9（保存）の間に呼ぶ。件数があれば「魚拓のリプライを n 件投稿、m 件失敗」（m > 0 なら WARNING、それ以外 INFO）。手順 9 のコメントを「魚拓の記録とリプライのカウンタを保存する」に直す
- 手順 9 の保存失敗は従来通り終了コードを変えない（リプライ済みのカウンタが失われると最悪で月数件の過少計上になるだけで、二重投稿にはならない。この理由をコメントに残す）

- [ ] **Step 4: 通過を確認する**

Run: `uv run pytest -v`
Expected: 全件 PASS

- [ ] **Step 5: ドキュメントを更新する**

CLAUDE.md の魚拓節に「取得できた魚拓は、同じ実行で投稿したツイートへのリプライで示す（`_reply_with_archives()`）。リプライもカウンタに数え、上限・90% の絞り込みに当たれば出さない。ベストエフォートで失敗は WARNING のみ。ツイート ID は state に保存しないので過去のツイートへは遡らない」を追記し、順序の記述を「通知ループ → 巻き戻し → 保存 → 魚拓 → リプライ → 保存」に直す。README 192 行目の「魚拓の URL はツイートには載せません」を、元ツイートへのリプライで示す旨に書き換える。

- [ ] **Step 6: コミット**

```bash
uv run ruff check --fix . && uv run ruff format .
git add src/main.py tests/test_main.py CLAUDE.md README.md
git commit -m "feat: 魚拓を取得したら元のツイートにリプライで魚拓 URL を投稿する"
```
