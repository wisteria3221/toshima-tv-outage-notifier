# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

としまテレビの障害情報ページ (https://www.toshima.co.jp/trouble/) をスクレイピングし、障害の発生やステータス変更時にX（Twitter）へ通知するPythonベースの監視システム。GitHub Actions 上で動作し、外部 cron（cron-job.org）から約10分ごとに起動される。

## 開発コマンド

### セットアップ
```bash
# uv のインストール（未インストールの場合）
# macOS/Linux: curl -LsSf https://astral.sh/uv/install.sh | sh
# Windows: powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# 依存パッケージのインストール（dev依存関係含む）
uv sync --all-extras

# 環境変数テンプレートのコピー
cp .env.example .env
# .envを編集してX APIの認証情報を設定
```

### 実行
```bash
# 通常実行（Xへ投稿する）
uv run python -m src.main

# DRY RUN（Xへの投稿をスキップ、テスト用）
DRY_RUN=true uv run python -m src.main
```

### テスト
```bash
# 全テスト実行
uv run pytest

# 特定のテストファイルを実行
uv run pytest tests/test_scraper.py
uv run pytest tests/test_state_manager.py

# 詳細出力
uv run pytest -v

# ログ出力付き
uv run pytest -s
```

### 依存関係の変更
CI は `uv sync --frozen` で実行するため、依存を追加・更新したら必ず `uv.lock` を更新してコミットする（更新し忘れると CI が失敗する）。
```bash
# パッケージを追加（pyproject.toml と uv.lock を同時に更新）
uv add <package>
uv add --optional dev <package>   # dev 依存の場合

# pyproject.toml を直接編集した場合はロックファイルのみ更新
uv lock
```

### Linting & Formatting
```bash
# Ruff でコードをチェック
uv run ruff check .

# 自動修正可能な問題を修正
uv run ruff check --fix .

# コードをフォーマット
uv run ruff format .

# チェックとフォーマットを一度に実行
uv run ruff check --fix . && uv run ruff format .
```

### cc-sdd（SDD スキル）の更新
DevContainer には Node.js が含まれており、`npx` で cc-sdd を実行できる。`.claude/skills/` と `.kiro/` を再生成する。
```bash
# まず --dry-run で差分をプレビュー（既存ファイルを上書きしないか確認）
npx cc-sdd@latest --claude-skills --lang ja --dry-run

# 問題なければ実行
npx cc-sdd@latest --claude-skills --lang ja
```
注意: 実行すると `CLAUDE.md` や `.kiro/steering` も更新されうる。`git diff` でレビューしてからコミットすること。下記のプロジェクトスキルも `.claude/skills/` にあるので、`--dry-run` の差分でこれらを消したり上書きしたりしないか確かめる。

## プロジェクトスキル

運用作業は `.claude/skills/` のスキルを使う（cc-sdd の `kiro-*` は末尾の SDD 節を参照）。同梱のスクリプトは標準ライブラリだけで動く。GitHub は `gh` のログインを使い、cron-job.org と Healthchecks の API キーは `.env`（`CRONJOB_API_KEY` / `HEALTHCHECKS_API_KEY`）から読む。

| スキル | 使う場面 |
|---|---|
| `verify-push` | push・PR のマージの後に、Lint and Test と push 後初回の障害チェック（終了コード・state のコミット・Healthchecks への ping）を確認する。スクリプトはバックグラウンドで実行する（最大 25 分ほど待つ） |
| `update-dependencies` | Dependabot の PR の処理と依存の一括更新。uv の PR が複数あると `uv.lock` が衝突するので 1 本にまとめる |
| `investigate-alert` | Healthchecks のアラート・Actions の失敗・`startup_failure` の原因を、Actions・Healthchecks・cron-job.org の 3 か所から切り分ける。過去のアラートは `--from` / `--to` で期間を指定する |
| `cron-job-org-api` | cron-job.org のジョブの確認・一時停止・再開・PAT の差し替え（API は 1 日 100 リクエストまで） |
| `healthchecks-api` | Healthchecks のチェックの確認・Period と Grace の変更・一時停止・ping 履歴 |

## アーキテクチャ

### コアデータフロー

1. **スクレイピング** ([src/scraper.py](src/scraper.py)) → としまテレビのWebサイトから障害情報一覧を取得
2. **状態管理** ([src/state_manager.py](src/state_manager.py)) → 現在の障害情報と保存済み状態を比較して変更を検出
3. **通知** ([src/notifier.py](src/notifier.py)) → 変更をX（Twitter）へ投稿
4. **魚拓取得** ([src/archiver.py](src/archiver.py)) → 検出した障害（通知がスキップされた件を含む）の詳細ページを Wayback Machine に保存し、魚拓 URL を状態に記録（ベストエフォート。認証情報が無ければスキップ）
5. **永続化** → 状態を [data/state.json](data/state.json) に保存し、GitHub Actions経由でリポジトリへコミット

### 主要コンポーネント

**`OutageInfo` データクラス** ([src/scraper.py](src/scraper.py))
- 1件の障害を表すコアデータ構造
- フィールド: `id`, `date`, `status`, `title`, `area`, `url`（保存時刻は state_manager 側で付与する）
- `status` の値: 日付直後の括弧内テキストがそのまま入る（`""` = 括弧なし = 進行中）。典型値は `"終了"`, `"復旧"`, `"完了"`, `"仮復旧"`, `"調査中"` だが固定の列挙ではなく、メンテナンス告知では `"2026年3月12日"` のような予定日が入った実例もある。固定値を前提にした分岐を書かないこと

**状態ファイルフォーマット** ([data/state.json](data/state.json))
- 既知の全障害を通知履歴とともに追跡
- 各障害には `notified_statuses` 配列があり、重複通知を防ぐ
- 各障害には `archives` 配列があり、魚拓の記録（`status` / `archived_at` / `url`）を追記する（スキーマ 1.2。`archives` を持たない旧形式のファイルも変換せずそのまま読む。読み込んだ `schema_version` は現行より旧いときだけメモリ上で現行にし、新しい版数はそのまま残す。dirty にはしない）
- 月間通知カウンターを含み、レート制限に使用
- 月が変わると自動的にカウンターをリセット（月判定は UTC。ワークフローの `TZ=Asia/Tokyo` は影響しない）

**通知レート制限** ([src/notifier.py](src/notifier.py) の `can_send_notification()` / `should_notify_change()`)
- X API Freeプランは月500ツイートまで
- システムは安全マージンとして月450ツイートに制限（`MONTHLY_TWEET_LIMIT`、Free枠500の90%）
- しきい値は定数化（`_RATE_LIMIT_CRITICAL_RATIO=0.96`, `_RATE_LIMIT_REDUCED_RATIO=0.90`）
- 90%以上使用時: 新規障害のみ通知し、ステータス変更は**破棄**する（`"skipped"`。`update_outages()` で新ステータスが保存されるため、翌月カウンタがリセットされても再検出されない。README の「翌月に遡って通知されることはない」はこの仕様）。96% のしきい値も現状は同じ挙動で、将来の段階的制限用に分けてある。魚拓のリプライも投稿数に数え、90% 以上では出さない
- 上限（450 件）到達時: 新規障害も**破棄**する。`update_outages()` で state に登録されるため、翌月カウンタがリセットされても再検出・通知されない。障害は数時間で収束するためリアルタイム性を優先し、遡って通知しないのが意図した仕様。レビューで「取りこぼし」として指摘しないこと
- 送信可否は `can_send_notification()`、変更種別ごとの絞り込みは `should_notify_change()` を参照。どちらも `_process_notification()` で **1 件ごと**に評価する（1 回の実行で複数件送るとカウンタが進むため、件ごとに見ないと上限を超える）。ループ前のまとめ判定は置かない（結果が件ごとのスキップと同じでログだけ異なり、スキップの意味を変えるときに 2 箇所直す必要があるため）

### 変更検出ロジック

**新規障害の検出** ([src/state_manager.py](src/state_manager.py) の `get_changes()`)
- 障害IDが保存済み状態に存在しない → 新規障害

**ステータス変更の検出** ([src/state_manager.py](src/state_manager.py) の `get_changes()`)
- 現在のステータスと保存済みステータスを比較
- 新しいステータスが `notified_statuses` 配列に含まれていない場合のみ通知
- ステータスが変更されていない場合の重複通知を防ぐ

**状態更新フロー** ([src/state_manager.py](src/state_manager.py) の `update_outages()` / `mark_notified()`)
- `notified_statuses` を保持しながら既存障害を更新
- 新規障害は空の `notified_statuses` 配列を持つ
- `mark_notified()` は通知成功後にステータスを配列に追加

## 環境変数

X API用（ローカルでは `.env` に、GitHub Actionsではシークレットに設定）。`.env` は [src/config.py](src/config.py) の先頭で `load_dotenv()` により読み込む（`DRY_RUN` や `LOG_LEVEL` は import 時に評価されるため、`main.py` 側で読むと間に合わない）:
- `X_API_KEY` - Consumer Key
- `X_API_SECRET` - Consumer Secret
- `X_ACCESS_TOKEN` - Access Token
- `X_ACCESS_TOKEN_SECRET` - Access Token Secret

オプション:
- `DRY_RUN=true` - Xへの投稿をスキップ（テスト用）
- `LOG_LEVEL=INFO` - ログレベル設定（DEBUG, INFO, WARNING, ERROR）
- `WAYBACK_ACCESS_KEY` / `WAYBACK_SECRET_KEY` - Wayback Machine（archive.org）の S3 キー（任意。両方設定すると障害詳細ページの魚拓を取る。未設定なら魚拓だけスキップし通知は止まらない。ローカルでは `.env`、Actions ではシークレット）

GitHub Actions のみ（シークレット）:
- `HEALTHCHECKS_URL` - Healthchecks.io の Ping URL（任意。未設定なら死活報告ステップをスキップ）

## GitHub Actions

**ワークフロー**: [.github/workflows/check-outage.yml](.github/workflows/check-outage.yml)
- 外部 cron（cron-job.org）から 10 分ごと（毎時 `:07` `:17` … `:57`）に `workflow_dispatch` で起動するのが主系。`schedule`（毎時 `:27` の 1 時間に 1 回）は GitHub 側で間引かれるためフォールバック。主系と同じ分に揃えてある（ずらすと主系稼働中に 10 分未満の間隔で取得してしまう。重なっても `concurrency` で直列化され 2 本目は変更なしで終わる）
- 間隔を 10 分より詰めない（障害は 1.5〜3 時間続き 5 分未満の改善は小さい一方、としまテレビ側のサーバー負荷と GitHub の利用規約上のリスクが増える）。変更時は Healthchecks の Period/Grace も合わせる
- `concurrency: group: check-outage` で重複起動を直列化（state.json の push 衝突防止）
- Actionsタブから手動実行可能
- `data/state.json` の変更を `[skip ci]` フラグ付きで自動コミット
- push が拒否された場合（人が main に push した直後など。`concurrency` は Actions 同士しか直列化しない）は `git pull --rebase -X theirs` して 1 回だけ再試行する。投稿済みの状態をコミットできないと次回二重投稿になるため。`state.json` が衝突したらランの内容を優先する（投稿済みツイートを反映しているのはラン側。人の編集はやり直せる）。行単位のマージは JSON の構文を保証しないので push 前に `python3 -m json.tool` で検証し、壊れていればジョブを失敗させる。rebase 先は `GITHUB_REF_NAME`（`main` 固定ではない）
- Healthchecks への報告はコミットステップの `outcome` も見る。push に失敗したら checker が 0 でも `/fail` を送る（投稿済みの状態が保存されず次回二重投稿の恐れがあるため）
- `data/state.json` を手で直すときは、cron-job.org のジョブを一時停止し実行中のランが無いのを確認してから push する（ランと同じ箇所を直すと上記の `-X theirs` でランの内容が勝ち、人の修正が黙って消える）
- cron-job.org のジョブ操作（一時停止・再開・PAT 差し替え）は `cron-job-org-api` スキル、Healthchecks の操作は `healthchecks-api` スキルを使う。ジョブ結果ごとの対応表とシークレットの期限管理は [.kiro/steering/operations.md](.kiro/steering/operations.md) を参照
- Lint とテストは実行しない（10 分ごとに重複させないため、[lint.yml](.github/workflows/lint.yml) に移した）。依存も本体分のみ（`uv sync --frozen`、dev extras なし）。テストが壊れたコードでも main に入れば障害チェックはそのまま走るので、push 後は lint.yml の結果を確認すること（push 後初回の障害チェックまで含めて `verify-push` スキルで確認できる）
- リポジトリ設定でシークレットの設定が必要（X API の 4 つは必須。`WAYBACK_ACCESS_KEY` / `WAYBACK_SECRET_KEY` は任意で、Run outage checker ステップの `env` 経由で渡す。未設定でもジョブは動き魚拓だけスキップされる）

**Lint・テストワークフロー**: [.github/workflows/lint.yml](.github/workflows/lint.yml)
- push / PR 時に `ruff check` と `ruff format --check`、`pytest` を 1 ジョブで順に実行する（checkout と依存インストールを重複させないため。Lint が失敗してもテストは `if: !cancelled()` で実行する）
- フォーマット差分だけでも失敗するので、コミット前に `uv run ruff format .` を通しておくこと

**Dependabot**: [.github/dependabot.yml](.github/dependabot.yml)
- `devcontainers`（Feature のロック）、`github-actions`（`actions/checkout` 等）、`uv`（`uv.lock`）を週次で更新する。`uv` の PR はロックファイルも更新されるので、CI の `uv sync --frozen` と整合する
- ワークフローのアクションはコミット SHA + 版のコメント（`@<sha> # v10.3.3`）で固定している（シークレットと `contents: write` を扱うため、タグの書き換えによるサプライチェーン攻撃に備える）。Dependabot は SHA とコメントを一緒に更新する。手で追加・更新するときもタグではなく SHA で書く
- setup-uv は `cache-python: true` / `prune-cache: false` で CPython と依存の wheel をキャッシュする（10 分ごとの実行で毎回ダウンロードしないため）。uv 本体のバージョンは固定していない（毎回最新。固定すると手動更新が必要になり、壊れた実績も無いため見送った）。ジョブの `env` で `UV_PYTHON_PREFERENCE: only-managed` を指定し、uv 管理の Python だけを使う（ubuntu-26.04 のランナーにはシステムの Python 3.14 があり、指定しないとそちらの古いパッチ版で動き、`cache-python` が保存対象を見つけられず毎回 warning になる）

## 実装上の重要なポイント

**コーディング規約・環境**
- Python 3.14 以上。バージョンの正本は `.python-version`（CI と Dev Container が参照）
- docstring・コメント・ログメッセージは日本語で書く。ドメインデータは `@dataclass`、テストは対象ごとの `Test...` クラスでグルーピングする。詳細は [.kiro/steering/tech.md](.kiro/steering/tech.md) を参照
- スクレイパーのテストは [tests/fixtures/trouble_list.html](tests/fixtures/trouble_list.html) の保存 HTML に依存する。本番と同じく `<a>` 内に `<p class="date">` と `<p class="ttl">` が分かれた構造にしてあるので、サイト構造の変更に追従する際はフィクスチャも更新する
- [tests/conftest.py](tests/conftest.py) の autouse フィクスチャ `never_post_for_real` が `tweepy.Client.create_tweet` を必ず失敗させる。ローカルの `.env` に本物の認証情報があっても、モックを忘れたテストから本番投稿が走らないための保険。投稿処理そのものを試験するテストは `client` をモックに差し替える

**スクレイピング戦略**
- 取得対象は障害情報一覧の 1 ページ目のみ（`fetch_outage_list(max_pages=1)`）
- 日本語テキストから日付、ステータス、タイトル、地域を抽出するために正規表現を使用
- ステータス抽出: テキスト先頭（日付直後）の括弧内テキストのみ（`_RE_STATUS` は `match` で先頭固定）。地理的用語は除外し、タイトル途中の括弧（例「（STB）」）はステータスにしない
- 地域抽出: 括弧内の地理的用語（丁目、付近、地区、区、全域、駅など。`_AREA_KEYWORDS`）を識別。キーワードはステータスの否定判定と共有しているので、追加するときは実在のステータス（復旧、仮復旧、調査中、予定日など）に含まれない語に限る
- リトライロジック: 接続エラー・タイムアウト・5xx・408/429（`is_transient_status()` / `TRANSIENT_CLIENT_ERRORS`。[src/config.py](src/config.py) に置き、archiver と区分を共有する）は 5回まで指数バックオフ（1/3/9/27 秒）で再試行。1ページ目を取得できなければ `UpstreamUnavailableError`
- 上記以外の 4xx（404 の URL 変更、403 の UA ブロックなど）はリトライしても変わらないので即座に `UpstreamRejectedError`。`main()` は 1 を返す（2 にすると恒久的な破損が警告止まりで埋もれる）。ただし 2 ページ目以降の 4xx は「最終ページの次が無い」正常系なので、`fetch_outage_list()` が警告のみで打ち切り、取得済みの結果を返す
- 同じ障害 ID へのリンクが 1 ページに複数あっても `_parse_list_page()` が最初の 1 件に重複排除する（サムネイル画像リンクや「詳しくはこちら」が追加されると同じ障害が 2 件になり二重投稿するため）
- `ToshimaScraper` はコンテキストマネージャで、`main()` は `with` で使ってセッションを閉じる

**状態の保持**
- 既存障害の更新時は必ず `notified_statuses` を保持する
- ツイートが実際に成功した場合にのみステータスを通知済みとしてマーク
- 状態ファイルが唯一の信頼できる情報源 - 状態が破損すると重複/欠落通知が発生
- 既存の状態ファイルが読めない・形式が不正な場合は `StateFileError` で停止し `main()` は 1 を返す（初期状態で続行すると全障害を再通知し履歴を上書きするため）。ファイルが存在しない場合だけ初期状態で開始する
- `mark_notified()` は state に存在する障害しかマークしないため、通知ループの**前**に `update_outages()` を呼んで新規障害を state に登録しておく（順序を逆にすると新規障害の `notified_statuses` が常に空になる）

**通知処理の共通化** ([src/main.py](src/main.py))
- 新規障害・ステータス変更の通知は `_process_notification()` ヘルパーに集約
- 戻り値は `"sent"` / `"skipped"`（レート制限等の意図的スキップ）/ `"failed"`（投稿失敗）の3値
- 「通知可否判定 → 投稿 → 通知済みマーク → カウンタ加算」の順序を保証
- 投稿関数が例外を投げた場合も `"failed"` に変換する。tweepy は接続エラーを `TweepyException` に包まず `requests` の例外のまま投げるため、捕捉しないと `main()` の外側まで抜けて状態が保存されず、同じ実行で成功した通知のマークが失われて次回二重投稿になる
- 投稿関数は `functools.partial` で束縛し、ループ内ラムダの遅延束縛を回避
- X が同一本文の投稿を 403（duplicate content）で拒否した場合、`_post_tweet()` は **成功扱い（True）** にして通知済みマークさせる。投稿成功後に state の push が失敗した場合などに起こり、失敗扱いにすると「巻き戻し → 次回同じ本文を再投稿 → 再び 403」を毎回繰り返すため。それ以外の 403（権限不足など）は失敗のまま
- レート制限で `"skipped"` になった件数は `main()` が最後に 1 回の WARNING にまとめる（`can_send_notification()` は 1 件ごとに呼ばれるので INFO に留める）

**通知失敗をサイレントにしない**
- 投稿が1件でも失敗（`"failed"`）したら `main()` は **1 を返す**。ただし状態は保存する
- 失敗した障害だけ `rollback_outages()` で `update_outages()` 前の内容に戻してから保存する（新規なら削除、ステータス変更なら旧ステータスに戻す）。これで未通知の障害は次回実行で再検出・リトライされ、同じ実行で成功した通知のマークとカウンタは失われない（失われると次回二重投稿になる）
- `update_outages()` の直前に `snapshot_outages()` で控えを取る。この順序を崩すと巻き戻しが効かない
- ワークフローは終了コード `2` 以外のときに `data/state.json` をコミットする（`if: always()`。キャンセル・時間切れ・強制終了で `exit_code` が無い場合も含む。魚拓の前に保存した投稿済みの状態を捨てると次回二重投稿になるため。`save_state()` は一時ファイルから差し替えるので途中で殺されても壊れないが、コミット前に `json.tool` で検証する）。`2` は状態を保存しないのでコミットするものが無い。ジョブは `1` で失敗扱いになり取りこぼしに気づける
- ジョブには `timeout-minutes: 20` を付けている（Healthchecks の Grace 30 分より短く）。X への投稿も tweepy のセッションに `REQUEST_TIMEOUT` を付けている（tweepy は既定で timeout なしで呼ぶため、X が応答を止めると上限まで固まる）
- 過去にX APIの `402 Payment Required`（従量課金のクレジット切れ）で約6ヶ月間サイレントに通知が欠落した事例があり、その再発防止策

**終了コードの使い分け** ([src/main.py](src/main.py) の `EXIT_*` 定数)
- `0`: 成功 / `1`: 通知失敗・ページ解析不能・予期しない例外 / `2`: 上流サイトに到達できない
- `2` は [src/scraper.py](src/scraper.py) の `UpstreamUnavailableError`（1ページ目をリトライ後も取得できない）に対応。としまテレビ側の接続タイムアウトやランナー側の DNS 失敗が原因で、プログラムの不具合ではないためワークフローでは警告のみでジョブは成功扱いにする
- 「ページは取れたが 0 件」は構造変更の疑いがあるので `1`（失敗）のまま。4xx 応答（`UpstreamRejectedError`）も同じ理由で `1`
- 過去 2 ヶ月の Actions 失敗 31 件のうち 30 件がこの上流要因だった（2026-10 調査）
- 終了コードの意味や Healthchecks への送り分けを変えるときは `src/main.py`・`check-outage.yml`・README の 3 箇所を同時に更新する

**未起動検知（dead-man's switch）**
- GitHub の `schedule` はベストエフォートで、実績では 1 日 48 回想定に対し 4〜7 回しか起動しない期間があった。起動しなかった実行は履歴に残らず気づけない
- ワークフロー末尾で Healthchecks.io に ping する（シークレット `HEALTHCHECKS_URL`、未設定ならスキップ）。成功時のみ通常 ping、終了コード 2 は `/log`、それ以外は `/fail`

**魚拓取得（Wayback Machine）** ([src/archiver.py](src/archiver.py))
- 契機と対象: 新規検出・ステータス変更のうち通知結果が `"sent"` または `"skipped"` だった件の詳細 URL（`OutageInfo.url`）のみ。`"failed"` の件は対象外（巻き戻しで state から外れ、次回再検出時に取る）。一覧ページは取らない
- 順序は「通知ループ → 巻き戻し → 保存 → 魚拓 → リプライ → 保存」（`main()` の手順 7〜10、`_archive_outages()` / `_reply_with_archives()`）。通知の後に回すのは速報性のため（1 件あたり最大 `WAYBACK_TIMEOUT`=120 秒かかり、通知の前や合間に挟むとツイートがその分遅れる。この上限は保存要求の再試行から完了確認までを通した `archive()` 全体の期限。各 HTTP 要求のタイムアウトも残り時間に切り詰めるが、requests の timeout は接続と読み取りに別々に効くので超過は通常最大 1 要求ぶん `REQUEST_TIMEOUT` 以下。応答を少しずつ送り続ける異常なサーバーでは上限が無いが許容している）。魚拓の**前**に一度保存するのは、魚拓中にランナーが落ちても投稿済みのマークとカウンタを失わないため（失うと次回二重投稿になる）。魚拓・リプライの後の保存は記録もリプライも無ければ dirty でないのでスキップされ、書き込みに失敗しても例外を記録するだけで終了コードは変えない（通知済みの状態は前の保存で書き込み済み。リプライのカウンタが失われても月数件の過少計上で済み、二重投稿にはならない）
- 取得できた魚拓は、同じ実行で投稿したツイートへのリプライで示す（`_reply_with_archives()`、本文は `XNotifier.reply_with_archive()`）。ツイート ID は通知ループで `_process_notification()` が `"sent"` を返した直後に `XNotifier.last_tweet_id` から控える（次の件の投稿で上書きされるため）。リプライもカウンタに数え、上限・90% の絞り込み（`should_notify_change(sm, "status_change")`）に当たれば INFO を出して出さない（失敗に数えない）。ベストエフォートで失敗・例外は WARNING のみ（終了コード・通知済みマーク・`failed_outage_ids` に反映せず、再試行しない）。末尾に「魚拓のリプライを n 件投稿、m 件失敗」を出す（m > 0 なら WARNING）。通知が `"skipped"` の件、403 duplicate で成功扱いにした件（ID 不明）、DRY RUN（魚拓を取らない）はリプライしない。ツイート ID は state に保存しないので過去のツイートへは遡らない
- ベストエフォート: `WaybackArchiver.archive()` は例外を送出せず、失敗はすべて WARNING + `None` に正規化する。`main` 側もさらに `try/except Exception` で隔離し、終了コード・通知済みマーク・月間カウンタ・`failed_outage_ids` には反映しない。失敗した件は記録せず、以降の実行でも再試行しない（意図した仕様。レビューで「取りこぼし」として指摘しないこと）。ただし 1 件の処理の中では一時的な失敗を再試行する: 保存要求（POST）の 5xx・408/429・通信エラー・非 JSON は `WAYBACK_SUBMIT_RETRY_WAIT` 秒後に 1 回だけ再試行し、完了確認（ステータス問い合わせ。保存要求の直後はほぼ pending なので最初の問い合わせの前にも `WAYBACK_POLL_INTERVAL` 秒待つ）の同種の失敗は期限まで問い合わせを続ける（SPN2 のジョブ自体は動き続けて完了するため、1 回の失敗で諦めると実在する魚拓を捨てることになる）。401/403/404 などそれ以外の 4xx はキーの失効や無効な job_id なので再試行せず、HTTP ステータスを警告に出す（scraper と同じ区分）。1 回の実行で魚拓に費やす時間は `WAYBACK_RUN_BUDGET`（300 秒）までで、`main` はこの期限を `archive(url, deadline=...)` にも渡して処理中の件をその時点で打ち切り、残りの件は失敗として数えて諦める（対象が多い実行で Healthchecks の猶予 30 分を超えないため。状態は魚拓の前に保存済みなので通知には影響しない）。時間切れの WARNING にはどちらの期限（1 件の上限か実行全体の時間予算か）で打ち切ったかを出す。末尾に「魚拓を n 件取得、m 件失敗」を出す（m > 0 なら WARNING。対象なし・認証情報なし・DRY RUN で試行 0 件のときは出さない）
- 認証情報（`WAYBACK_ACCESS_KEY` / `WAYBACK_SECRET_KEY`）が揃っていなければ生成時に WARNING を 1 回出して無効化し、`archive()` は何も送らず `None`。対象が 0 件の実行では archiver を生成しない（毎回警告を出さないため）。値はログ・例外メッセージ・状態ファイルに出さない（`Authorization: LOW key:secret` ヘッダはセッションにだけ設定）。`get_wayback_credentials()` は前後の空白・改行を取り除き、それでもヘッダにできない文字（改行・制御文字・非 ASCII）が残れば値を出さずに WARNING を出して無効化する（そのままヘッダにすると requests が拒否し、例外メッセージにキーが載ってログに漏れるため）
- DRY RUN では `main` が archiver を生成せず（要求を送らず）、対象 URL を INFO に出して「[DRY RUN] 魚拓の取得を n 件スキップしました」で締める。認証情報の有無より先に判定するので、キーを持たないローカル環境でも同じログになる。archiver 側は DRY RUN を知らない（判定は main に集約し、二重に持たない）
- 記録は `StateManager.record_archive()` で障害エントリの `archives` 配列に追記する（`{"status", "archived_at", "url"}`、`archived_at` は UTC ISO 8601）。同じステータスの記録が既にあっても追記する。旧形式のエントリには初回追記時に配列を作る
- SPN2 の `if_not_archived_within` は `WAYBACK_IF_NOT_ARCHIVED_WITHIN`=60 秒。既定の 45 分のままだと新規検出から 45 分以内の復旧で検出時の古いキャプチャが返るため、実行間隔（10 分）より短くして変更のたびに新しいキャプチャを作る。`capture_all` は付けず、404 の詳細ページ（`error:not-found`）は記録しない
- テスト: [tests/conftest.py](tests/conftest.py) の autouse フィクスチャ `no_wayback_credentials` が両方の環境変数を削除し、ローカルの `.env` に本物のキーがあっても保存要求が出ないようにする（`never_post_for_real` と同じ目的）。[tests/test_main.py](tests/test_main.py) は autouse で `src.main.WaybackArchiver` をモックしているので、本物の archiver を使うテストは個別に patch し直す。期限の判定は conftest の `fake_clock`（偽の時計。main と archiver は `from time import monotonic, sleep` で参照しているので `src.archiver.monotonic` / `src.main.monotonic` を差し替える。test_archiver の `no_sleep` は `src.archiver.sleep` を差し替え、待機した秒数だけ時計を進める）で試す。`time.monotonic` 自体を差し替えたり、固定の並びで返すモックにしない（前者は他のライブラリの時計まで止め、後者は計測箇所が増えると StopIteration で壊れる）

**メッセージフォーマット** ([src/notifier.py](src/notifier.py) の `_format_new_outage_message()` / `_format_status_change_message()`)
- ヘッダーとタイトル行の決定は `_header_and_title_format()` に共通化。復旧/終了/完了（`_RESOLUTION_STATUSES`）なら "【としまテレビ {status}情報】" + "{title} が{status}しました"、それ以外のステータスがあれば既定ヘッダー + "{title}（{status}）"、ステータスなしなら既定ヘッダー + "{title}"
- 既定ヘッダーは新規障害が "【としまテレビ 障害情報】"、ステータス変更が "【としまテレビ 障害情報更新】"（変更後が空文字なら "進行中" と表記）
- 新規障害でも検出時点のステータスを反映する。初検出時に既に「復旧」の障害を進行中として通知すると、復旧が通知済みになり続報が出ないため
- 文字数判定は `weighted_length()`（X の規則: CJK・全角は 2、URL は 23 として数える）で行い、`len()` は使わない。280 を超える場合は `_compose_message()` がタイトルだけを `...` 付きで切り詰め、ヘッダーと「詳細: URL」行は必ず残す。固定行だけで超える異常時の `_truncate_message()` も先頭行と末尾の URL 行は残して間の行だけを切る（`_cut_to_weight()` は URL を 1 文字ずつ数えるため、全体を切ると URL の途中で切れてリンクが壊れる）

**月のロールオーバー**
- 月が変わると通知カウンターが自動的にリセット
- `increment_notification_count()` と `get_notification_count_this_month()` の両方でチェック


# Agentic SDLC and Spec-Driven Development

Kiro-style Spec-Driven Development on an agentic SDLC

## Project Context

### Paths
- Steering: `.kiro/steering/`
- Specs: `.kiro/specs/`

### Steering vs Specification

**Steering** (`.kiro/steering/`) - Guide AI with project-wide rules and context
**Specs** (`.kiro/specs/`) - Formalize development process for individual features

### Active Specifications
- Check `.kiro/specs/` for active specifications
- Use `/kiro-spec-status [feature-name]` to check progress

## Development Guidelines
- Think in English, generate responses in Japanese. All Markdown content written to project files (e.g., requirements.md, design.md, tasks.md, research.md, validation reports) MUST be written in the target language configured for this specification (see spec.json.language).

## Minimal Workflow
- Phase 0 (optional): `/kiro-steering`, `/kiro-steering-custom`
- Discovery: `/kiro-discovery "idea"` — determines action path, writes brief.md + roadmap.md for multi-spec projects
- Phase 1 (Specification):
  - Single spec: `/kiro-spec-quick {feature} [--auto]` or step by step:
    - `/kiro-spec-init "description"`
    - `/kiro-spec-requirements {feature}`
    - `/kiro-validate-gap {feature}` (optional: for existing codebase)
    - `/kiro-spec-design {feature} [-y]`
    - `/kiro-validate-design {feature}` (optional: design review)
    - `/kiro-spec-tasks {feature} [-y]`
  - Multi-spec: `/kiro-spec-batch` — creates all specs from roadmap.md in parallel by dependency wave
- Phase 2 (Implementation): `/kiro-impl {feature} [tasks] [--review required|inline|off]`
  - Without task numbers: autonomous mode (subagent per task + independent review + final validation)
  - With task numbers: manual mode (selected tasks in main context, still reviewer-gated before completion)
  - `--review off` skips task-local review; use it intentionally and keep `/kiro-validate-impl {feature}` as the final quality gate
  - `/kiro-validate-impl {feature}` (standalone re-validation)
- Progress check: `/kiro-spec-status {feature}` (use anytime)

## Skills Structure
Skills are located in `.claude/skills/kiro-*/SKILL.md`
- Each skill is a directory with a `SKILL.md` file
- Skills run inline with access to conversation context
- Skills may delegate parallel research to subagents for efficiency
- Additional files (templates, examples) can be added to skill directories
- `kiro-review` — task-local adversarial review protocol used by reviewer subagents
- `kiro-debug` — root-cause-first debug protocol used by debugger subagents
- `kiro-verify-completion` — fresh-evidence gate before success or completion claims
- Use skills explicitly requested by the user and skills relevant to the task's domain, including design, accessibility, and UX.
- Select skills from their descriptions or metadata first, then read only the selected skills and the references needed for the task.
- Follow explicit host and project rules and retain required workflow checks. Do not skip relevant skills just because the task is small.

## Development Rules
- 3-phase approval workflow: Requirements → Design → Tasks → Implementation
- Human review required each phase; use `-y` only for intentional fast-track
- Keep steering current and verify alignment with `/kiro-spec-status`
- Follow the user's instructions precisely, and within that scope act autonomously: gather the necessary context and complete the requested work end-to-end in this run, asking questions only when essential information is missing or the instructions are critically ambiguous.

## Steering Configuration
- For spec and implementation work, load the core steering files below from `.kiro/steering/`. Reuse current context rather than rereading unchanged files.
- Load additional steering only when required by project rules or relevant to the task.
- Default files: `product.md`, `tech.md`, `structure.md`
- Custom files are supported (managed via `/kiro-steering-custom`)
