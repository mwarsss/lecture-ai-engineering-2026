# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：（`GEMINI_API_KEY` 未設定のため `--trace` 実LLM実行は未実施）
- STEP 3 の [tool call]：（`app/mcp_servers.json` に `fetch` を追加し、`--list-tools` で `fetch_fetch` を確認済み。`--trace` 実LLM実行は未実施）
- STEP 4 の [tool call]：（`app/mcp_servers.json` に `aws` を追加し、`--list-tools` で `aws_aws___*` の5ツールを確認済み。`--trace` 実LLM実行は未実施）
- 気づき・疑問：
  - `app/mcp_agent.py --list-tools` では `command` で起動するサーバー（`glossary`, `fetch`）と `url` で接続する外部サーバー（`aws`）が同じ形式で一覧され、モデル側からはすべて「`<サーバー名>_<ツール名>`」として同じ形で見えることが確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎・実装・発展
- やったこと：
  - **基礎**：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、エージェント側（`app/mcp_agent.py`, `app/mcp_servers.json`）を変更せずに `glossary_get_lecture_summary` を公開した。
  - **実装**：`app/tools.py` に `make_quiz(lecture: int | None = None, count: int = 3) -> str` を追加し、`app/mcp_server.py` に `server.tool()(tools.make_quiz)` として公開した。`count`（1〜10）と `lecture`（登録済みの回）の範囲チェックを行い、範囲外の場合は案内メッセージを返すようにした。
  - `tests/test_mcp_server.py` に `TestModel` を使った配線テスト（`glossary_get_lecture_summary` / `glossary_make_quiz` の公開確認、MCP 経由での `glossary_make_quiz` 呼び出し確認）と範囲外引数の検証テストを追加した。
  - **発展**：普段利用している **Claude Code** の MCP 設定仕様を公式ドキュメントで調査し、演習の `app/mcp_servers.json` と比較した。
    - 確認日：2026-11-29
    - 参照した公式ドキュメント：https://code.claude.com/docs/en/mcp
    - **設定の書き場所（ファイル名・場所／コマンド）**：
      - プロジェクト共有用：リポジトリ直下の `.mcp.json`（`mcpServers` キー配下に記述）。
      - 個人用（ローカル／ユーザー全体）：`~/.claude.json`。
      - CLI コマンド：`claude mcp add`（例：`claude mcp add --transport http --scope project <name> <url>`）、`claude mcp list`、`claude mcp get <name>`、`claude mcp remove <name>`。
      - 対比：`app/mcp_servers.json` は単一の JSON ファイル（リポジトリ内の `app/` 配下）に固定で書く方式。
    - **コマンドで起動するサーバー（`"command"` に相当する書き方）**：
      - `.mcp.json` では `"mcpServers"` 内に `"command"` と `"args"`（stdio トランスポート）を書く点では `app/mcp_servers.json` と同じ。
      - CLI では `claude mcp add --transport stdio <name> -- <command> <args...>` で登録できる。
    - **URL で接続するサーバー（`"url"` に相当する書き方）**：
      - `.mcp.json` では `"type": "http"`（または `"sse"`）と `"url": "https://..."` を併記する（`app/mcp_servers.json` は `"url"` のみで `"type"` 不要）。
      - CLI では `claude mcp add --transport http <name> <url>` で登録できる。
    - **適用範囲（そのプロジェクトだけか、全プロジェクトか）**：
      - `local`（既定、`~/.claude.json` にプロジェクトパス紐づけ・個人限定）、`user`（`~/.claude.json`・全プロジェクト共通）、`project`（`.mcp.json`・リポジトリ共有でそのプロジェクトのみ）の 3 つのスコープを `--scope` で切り替えられる。
      - 対比：`app/mcp_servers.json` にはスコープ切り替えの仕組みがなく、このリポジトリのエージェント専用。
- 結果：
  - `uv run pytest -q` で全24件（既存21件＋追加3件）がパスした。
  - `uv run python -m app.mcp_agent --list-tools` で、`glossary`（3ツール）、`fetch`（1ツール）、`aws`（5ツール）の計9ツールがモデルに公開されることを確認した。
  - Claude Code の公式仕様を調査し、`.mcp.json`（`mcpServers`）が `app/mcp_servers.json` と共通の JSON 構造を持ちつつ、`--scope`（`local` / `user` / `project`）や `"type": "http"` の明示、CLI（`claude mcp add`）、初回承認プロンプトなどの運用機能が追加されていることを確認した。
  - （実 LLM による `--trace` 確認は `GEMINI_API_KEY` 設定後に実施予定。）
- 気づき・疑問：
  - MCP サーバー側でツールを追加して再起動するだけで、エージェント側のコードを一切変えずに新しいツールがモデルへ渡るため、ツール開発とエージェント開発を分離しやすい。
  - 範囲外の引数に対して例外で落とすのではなく分かりやすい案内文字列を返すことで、MCP 越しにモデルがエラー理由を受け取って言い換えや再試行をしやすくなる。
  - Claude Code のように `project`（`.mcp.json`）と `local` / `user`（`~/.claude.json`）を分けることで、チームで共有するサーバー設定と個人のローカル設定・認証情報を混同せずに管理でき、さらに `.mcp.json` 初回読み込み時の承認確認によって意図しない外部コマンド実行を防いでいる点が実用的だと分かった。
