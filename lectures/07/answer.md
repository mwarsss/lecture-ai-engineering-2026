# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2R79PMHQ5FTC0`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行。共有の Bedrock への切り替えも見るため `?Switching` を加えた。回答本文は長いため途中で省略）：

```text
2026-12-04T00:09:19.029000+00:00 2026/12/04/[$LATEST]28fd0045f54a47d0a29bdfc01d741cd4 Using model: us.amazon.nova-lite-v1:0
2026-12-04T00:09:20.749000+00:00 2026/12/04/[$LATEST]28fd0045f54a47d0a29bdfc01d741cd4 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-04T00:09:23.904000+00:00 2026/12/04/[$LATEST]28fd0045f54a47d0a29bdfc01d741cd4 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Bedrock is a service provided by Amazon Web Services (AWS) that simplifies the development of generative AI applicat…（以下略、全1,981文字）"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 368, "totalTokens": 373, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T00:09:23.910000+00:00 2026/12/04/[$LATEST]28fd0045f54a47d0a29bdfc01d741cd4 REPORT RequestId: a4b251d5-a524-44bc-902c-5b8e7ad9c3b1	Duration: 6766.35 ms	Billed Duration: 7118 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 351.13 ms
```

- 気づき・疑問：
  - 演習は Codespaces ではなく、自分の PC の WSL（Ubuntu）で行った。Terraform 1.17.2（devcontainer と同じ版。SHA256 を確認して導入）と AWS CLI v2 を `~/.local/bin` に入れ、Codespaces が自動で設定する `AWS_REGION=us-east-1`・`CHECKPOINT_DISABLE=1` は、`AWS_PROFILE` と一緒に環境変数のファイルにまとめて、毎回 `source` するようにした。
  - STEP 1 の `converse` は `ThrottlingException`（`Too many tokens per day`）で失敗した。ログの `Switching to the shared Bedrock role` の行のとおり、Lambda は運営の共有 Bedrock に切り替えて回答していた。自分のアカウントの Bedrock はまだ使えない状態だと分かった。
  - plan の `aws_iam_role_policy.chat_lambda_bedrock` では、`bedrock:InvokeModel` 系の `Resource` が `"*"`（すべてのモデル）になっていた。本番では、使うモデル（推論プロファイル）の ARN に絞ると最小権限に近づくと考えた。
  - `terraform plan` の画面表示ではなく、保存した計画を `terraform show | sed` で伏せてから貼ることで、アカウント ID とメールアドレスが残っていないことを `grep` で確かめてから記録した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2（2-1 まで。2-2 は未実施）
- やったこと：
  - 基礎：演習のデプロイを完了し、動作・公開範囲・構成・月額試算を記録した（下）。
  - 実装：モデルを Nova Lite → Nova Micro に変え、同じ質問で比べてから元に戻した。
  - 発展1：Lambda から Gemini API（`gemini-3.5-flash-lite`）を呼ぶようにし、API キーは Secrets Manager から読んだ。回答が複数の `parts` に分かれる失敗を見つけて直した。記録のあと元に戻した。
  - 発展2-1：Lambda のエイリアス `live` 経由の構成にし、Nova Micro の Green に 10% を流して、先に決めた基準で切り替え、Terraform と AWS CLI の 2 通りで切り戻した。
  - 実行環境：Codespaces ではなく、自分の PC の WSL（Ubuntu）で、Terraform と AWS CLI を入れて行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

#### 動作（2026-12-04 のログ）

| 項目 | 値 |
|---|---|
| 時刻（UTC） | 2026-12-04 00:09:19〜00:09:23 |
| 使ったモデル | `us.amazon.nova-lite-v1:0`（自分のアカウントは `ThrottlingException` のため、共有の Bedrock ロールに切り替えて呼び出し） |
| トークン数（`usage`） | 入力 5／出力 368（合計 373）、`stopReason: end_turn` |
| 実行時間（`REPORT`） | Duration 6,766 ms（課金 7,118 ms）、Init Duration 351 ms（コールドスタート）、メモリ 92/128 MB |

#### 公開範囲

| 対象 | 誰が使えるか | ログインしないと |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っている人は誰でも画面（HTML/JS）を読み込める | 画面は表示されるが、ログインしないと質問を送れない |
| API（API Gateway `/chat`） | Cognito の ID トークンを持つ利用者だけ（Cognito オーソライザー） | `curl` で `HTTP/2 401`。Lambda は呼ばれず、ログにも出ない |
| サインアップ | 誰もできない（画面に Create Account がなく、User Pool の自己登録も無効）。`allowed_emails` の 1 件だけを Terraform が作成 | — |
| S3（画面ファイル） | 一般公開は禁止。CloudFront（OAC）からだけ読める | S3 の URL を直接開いても読めない |

#### 構成（`terraform state list` との対応）

| 役割 | リソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`（＋`_policy`・`_public_access_block`・`_cors_configuration`）、`aws_s3_object.index_html`・`config_js`・`frontend["assets/…"]` |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`_resource.chat`、`_method.chat_post`、`_integration.chat_post`、`_authorizer.cognito`、`_deployment.chatbot`、`_stage.prod`、CORS 用の `options`・`gateway_response` |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 回答の生成（Bedrock の権限） | `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel*` と共有ロールへの `sts:AssumeRole`）、Lambda の環境変数 `MODEL_ID` |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |

#### 月額試算

前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ **20,000 回／月**。リージョンは us-east-1。

Bedrock の単価は、AWS Price List API（`aws pricing get-products --service-code AmazonBedrock`）で確認した。Nova Lite はオンデマンドで入力 $0.06／100 万トークン、出力 $0.24／100 万トークン。

| ケース | 1 回の入力／出力トークン | 1 回あたり | 月額（推論） |
|---|---|---|---|
| A：ログのとおり（単発の短い質問） | 5 ／ 368 | 5×0.06e-6 ＋ 368×0.24e-6 ≒ $0.0000886 | **約 $1.77** |
| B：会話を続ける（履歴を含め入力平均 1,000 と仮定） | 1,000 ／ 368 | $0.00006 ＋ $0.0000883 ≒ $0.000148 | **約 $2.97** |

推論以外（無料利用枠を引く前。単価は各サービスの us-east-1 の標準単価の概算で、Bedrock と違い Price List API では確かめていない）：

| サービス | 計算 | 月額 |
|---|---|---|
| Lambda | 20,000 回 × 7.1 秒 × 0.125 GB ＝ 17,750 GB 秒 × $0.0000166667 ＋ リクエスト $0.20／100 万 | 約 $0.30 |
| API Gateway（REST） | 20,000 × $3.50／100 万 | 約 $0.07 |
| CloudFront | 画面の読み込み 2,000 回 × 約 0.25 MB（gzip）≒ 0.5 GB × $0.085 ＋ HTTPS リクエスト | 約 $0.05 |
| S3 | 約 1 MB の保存と、CloudFront からの GET | $0.01 未満 |
| CloudWatch Logs | 1 回あたり約 3 KB × 20,000 ≒ 60 MB × $0.50／GB | 約 $0.03 |
| Cognito | 100 MAU（Lite。月 10,000 MAU までは無料枠の対象） | 無料枠内（枠なしなら約 $0.55） |

合計は **約 $2.3〜$4／月**（ケース A〜B、無料枠を引く前）で、主な費用は推論と Lambda の実行時間。Lambda の実行時間の大半は Bedrock の応答待ちなので、出力トークン数が増えると推論費用と Lambda 費用の両方が増える。講義のクイズ 5 のように、上位のモデルに変えると単価が数十倍になるので、モデル選びが月額にいちばん効く。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）が行ったこと：WSL への Terraform・AWS CLI の導入、`terraform plan`・`apply`・`aws` のすべてのコマンドの実行、ログの集計（バージョンごとの回数・中央値）、発展1の `index.py`・`lambda.tf` の書き換え、`answer.md` の下書き。このセッションは、コマンドを自動で承認する設定だった。
  - 自分で行ったこと：AWS アクセスポータルの初回ログイン、`aws configure sso` と `aws sso login` のブラウザでの許可、画面からのログイン（仮パスワード→新しいパスワード）と質問の送信。
  - 承認の仕方：apply の前に、AI が plan の件数と変わるリソースを要約して示し、私が段階ごとに承認した（基礎、実装の変更、発展1 の変更、エイリアス化とカナリア、切り替え）。実装と発展1 の「元に戻す」apply と、2-1 の切り戻し・ずれの解消は、「変更のちょうど逆の plan であること」を条件に先にまとめて承認し、AI が予想した件数と一致することを確かめてから適用した。plan そのものの全文を毎回自分で読んだわけではない。
  - 判断：カナリアの基準は AI の提案を読んで採用し、カナリアの結果の表を見て、切り替えると自分で判断した。
  - 2-1 は本来「自分で」行う段階だが、今回は AI にコマンドを実行させ、人は判断と承認を行う形になった。この点で、2-2 との違いは「承認の回数と、自動承認かどうか」だけになってしまったので、2-2 は確認を求める設定の別のセッションで、承認を 3 か所に限って行う。
- 気づき・疑問：
  - plan を読む習慣の効果：apply の前に、毎回 problem.md に書かれた件数（36 add、1 change、3/3/2 など）と照らしてから適用したので、想定外の削除や置き換えがないことを数字で確かめられた。実装・発展1 の戻しでは、plan が変更の「ちょうど逆」になっていることで、戻し忘れがないことも確かめられた。
  - 料金の大きさを決めるのは、インフラよりモデルと出力の長さだった。トークン単価が安いモデルでも、回答が長くなると差が小さくなる（実装の Nova Micro）。
  - 問題文の手順どおりに作っても失敗する例があった（発展1 の `parts[0]`）。実際の API の応答を、先に `curl` で丸ごと見ることが大事だと分かった。
  - 疑問：カナリアで 10% にすると、少ない呼び出しでは Green の件数がばらつく（30 回で 1 件）。利用者が少ないアプリでは、割合ではなく、決めた質問のセットを Green に直接送るほうが判断しやすいのではないか。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0` に変えた（1 か所だけ）。月額試算で推論がいちばん大きな費用だったので、より安いテキスト専用のモデルにして、回答の質・速度・費用がどう変わるかを確かめるため。Nova Micro は共有の Bedrock でも使えるモデルで、Converse API の形式も Nova Lite と同じなので、`index.py` を変えずに切り替えられる（Price List API で確認した出力単価：Lite $0.24 → Micro $0.14／100 万トークン）。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat`（update in-place）の環境変数だけで、出力の `model_id` も変わる。

```text
  # aws_lambda_function.chat will be updated in-place
      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
Plan: 0 to add, 1 to change, 0 to destroy.
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```
- 変更の前後の結果（同じ質問での違い）：同じ質問 `What is AWS Bedrock? Answer in 3 sentences.` を、`aws lambda invoke` で Lambda に直接 2 回ずつ送った（画面・API Gateway を通さず、入力をそろえるため）。

| | Nova Lite（変更前） | Nova Micro（変更後） |
|---|---|---|
| 入力／出力トークン | 12／60、12／51 | 12／79、12／80 |
| 実行時間（`REPORT` の Duration） | 927 ms、924 ms | 6,038 ms（コールドスタート＋共有 Bedrock への切り替え）、729 ms |
| `stopReason` | end_turn | end_turn |
| 1 回あたりの推論費用（Price List API で確認：入力 Lite $0.06・Micro $0.035、出力 Lite $0.24・Micro $0.14／100 万） | 約 $0.000014 | 約 $0.000012 |

  - 変更前（Lite）の回答の例：「AWS Bedrock is a managed service that offers a foundation for building, deploying, and scaling generative AI applications. It provides pre-trained foundation mo…」
  - 変更後（Micro）の回答の例：「AWS Bedrock is a service offered by Amazon Web Services (AWS) that provides a foundation for building, deploying, and scaling generative AI applications. It off…」
  - どちらも 3 文で、内容も正しかった。Micro のほうが 1 文が長く、出力トークンが約 1.4 倍になったため、単価は約 4 割安いのに、1 回あたりの費用の差は小さかった。温まった状態（2 回目）の応答は Micro のほうが速かった（729 ms 対 約 925 ms）。
  - 変更後の 1 回目は、Lambda の設定変更で実行環境が作り直され（`Init Duration` 347 ms）、さらに自分のアカウントの Bedrock で `ThrottlingException` を受けてから共有のロールに切り替える処理（ログの `Switching` の行）が入ったため、6 秒かかった。設定を変えた直後の 1 回目は遅くなるので、比べるときはコールドスタートの行を除く必要がある。
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので、`git restore` ではなく、`model_id` の行を手で `us.amazon.nova-lite-v1:0` に書き直した。`terraform plan -out=day7.tfplan` が逆向きの差分（`"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"`、`Plan: 0 to add, 1 to change, 0 to destroy.`）だけであることを確かめてから適用し、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` となった。同じ質問を送ってログが `Using model: us.amazon.nova-lite-v1:0` に戻ったこと、`terraform plan -detailed-exitcode` が 0（`No changes.`）であることを確かめた。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：A（外部の LLM API）の Gemini API、モデルは `gemini-3.5-flash-lite`（`terraform.tfvars` の `model_id` で渡す）。コードは commit `e417741` で加え、記録のあと commit `3ab7d04`（revert）で元に戻した。
- API の仕様（認証・リクエストとレスポンスの形）：

| 項目 | Bedrock（Nova、元のコード） | Gemini API（発展1） |
|---|---|---|
| 呼び出し先 | `bedrock_client.invoke_model(modelId=...)` | `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`（`urllib.request`、追加パッケージなし） |
| 認証 | Lambda の実行ロール（IAM） | ヘッダー `x-goog-api-key`（キーは Secrets Manager から読む） |
| 会話の履歴 | `messages`、役割 `user`・`assistant` | `contents`、役割 `user`・`model`（送るときだけ `assistant`→`model` に変換） |
| 本文 | `"content": [{"text": ...}]` | `"parts": [{"text": ...}]` |
| 生成の設定 | `inferenceConfig`（`maxTokens: 512`・`temperature: 0.7`・`topP: 0.9`） | `generationConfig`（`maxOutputTokens: 512`・`temperature: 0.7`・`topP: 0.9`、同じ値にそろえた） |
| 回答 | `output.message.content[0].text` | `candidates[0].content.parts[*].text` をつなげたもの（下の失敗を参照） |
| トークン数 | `usage`（`inputTokens`・`outputTokens`） | `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`） |
| 終了理由 | `stopReason` | `finishReason` |

  まず `curl` で最小の 1 リクエストを送り（キーはヘッダーのファイルから `-H @file` で渡し、コマンドラインに出さない）、HTTP 200・`promptTokenCount: 13`・`candidatesTokenCount: 61` を確認してから `index.py` を書き換えた。
- API キーの渡し方：
  1. `aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string file://<権限600のファイル>` で、Terraform を通さずに保存した（`--secret-string "$GEMINI_API_KEY"` だとキーがコマンドの引数に出るため、ファイルから渡した）。
  2. `lambda.tf` に `data "aws_secretsmanager_secret"`（名前から ARN だけを読む）、このシークレットだけを `Resource` にした `secretsmanager:GetSecretValue` の `aws_iam_role_policy.chat_lambda_gemini_secret`、Lambda の環境変数 `GEMINI_SECRET_ARN` を加えた。
  3. `index.py` は `boto3.client("secretsmanager").get_secret_value(...)` で読み、`bedrock_client` と同じくグローバル変数に入れて、2 回目以降は読まない。
  - 確認：plan の表示にも、apply 後の `terraform state pull` にも、キーの文字列が 0 件であることを `grep` で確かめた。
  - plan：`Plan: 1 to add, 1 to change, 0 to destroy.`（`aws_iam_role_policy.chat_lambda_gemini_secret` の作成、`aws_lambda_function.chat` の `source_code_hash`・`GEMINI_SECRET_ARN` の追加・`MODEL_ID` の変更）
- 観測した失敗と、その原因・修正の根拠：
  - **回答が 2 つの `parts` に分かれて返り、`parts[0]` だけでは回答が途中で切れる**：最小の `curl` の応答で、本文が `parts[0]`（「…It allows developers to easily build and」で終わる）と `parts[1]`（「 scale generative AI applications…」から始まり、`thoughtSignature` が付く）に分かれていた。problem.md の表のとおり `candidates[0].content.parts[0].text` だけを取ると、文の途中で切れた回答が画面に出る。後ろの part に思考の署名（`thoughtSignature`）が付いていたので、Gemini 3 系が思考の署名を付ける位置で本文を分けて返すことがあるためと考えられる（仕様として確かめたわけではない）。修正：`thought: true` の parts（思考そのもの）を除き、残りの parts の `text` をすべてつなげた。Lambda のログでも `"parts": 2` の応答が 2 回あり、画面に返した回答は最後まで切れていなかった。
  - **失敗時に原因が見えない問題への備え**：`urllib` は 4xx/5xx で `HTTPError` を出すので、ステータスコードと応答本文（先頭 500 文字）を `Error:` の行としてログに書くようにした（キーはヘッダーにあり、本文には出ない）。400（JSON の形の誤り）・403（キー）・404（モデル名）・429（無料枠のレート制限）を、problem.md の切り分け表と照らせるようにするため。今回の試行では 429 などは起きなかった。
  - **待ち時間**：API Gateway は 29 秒で打ち切るので、`urlopen(timeout=25)` でこちらが先に止めて 500 とログを残すようにした。
- 動作の結果（Lambda のログなど。回答本文は途中で省略）：同じ質問を 2 回と、会話の履歴付きの質問を 1 回送り、すべて 200 で回答が返った。履歴付きの質問（`Then what is Lambda? One sentence.`）にも文脈どおりに答え、役割の変換が正しいことを確かめた。

```text
2026-12-04T00:21:20.320000+00:00 2026/12/04/[$LATEST]cecb52ac... Using model: gemini-3.5-flash-lite
2026-12-04T00:21:23.229000+00:00 2026/12/04/[$LATEST]cecb52ac... Gemini response: {"finishReason": "STOP", "parts": 2, "usageMetadata": {"promptTokenCount": 13, "candidatesTokenCount": 66, "totalTokenCount": 79, ...}, "text": "AWS Bedrock is a fully managed service that provides access to high-performing f…"}
2026-12-04T00:21:23.241000+00:00 2026/12/04/[$LATEST]cecb52ac... REPORT ... Duration: 4837.41 ms	Billed Duration: 5210 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 372.48 ms
2026-12-04T00:21:26.169000+00:00 2026/12/04/[$LATEST]cecb52ac... Gemini response: {"finishReason": "STOP", "parts": 2, "usageMetadata": {"promptTokenCount": 13, "candidatesTokenCount": 71, ...}, ...}
2026-12-04T00:21:26.170000+00:00 2026/12/04/[$LATEST]cecb52ac... REPORT ... Duration: 986.49 ms	Billed Duration: 987 ms
2026-12-04T00:21:29.071000+00:00 2026/12/04/[$LATEST]cecb52ac... Gemini response: {"finishReason": "STOP", "parts": 1, "usageMetadata": {"promptTokenCount": 24, "candidatesTokenCount": 17, ...}, "text": "AWS Lambda is a serverless compute service that lets you run code without managi…"}
2026-12-04T00:21:29.080000+00:00 2026/12/04/[$LATEST]cecb52ac... REPORT ... Duration: 684.47 ms	Billed Duration: 685 ms
```

  1 回目の 4.8 秒は、コールドスタートに加えて Secrets Manager からのキーの読み出しを含む。2 回目以降（キーを使い回す）は 0.7〜1.0 秒で、Nova Lite（約 0.9 秒）と同じくらいだった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` と `terraform.tfvars` の `model_id` の手での書き直しのあと、plan が `Plan: 0 to add, 1 to change, 1 to destroy.`（Secrets Manager の権限の削除と、`aws_lambda_function.chat` の `source_code_hash` が元の値 `brxEaw…` に戻り、`GEMINI_SECRET_ARN` が消え、`MODEL_ID` が `us.amazon.nova-lite-v1:0` に戻る）であることを確かめて適用した。`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.` のあと、ログは `Using model: us.amazon.nova-lite-v1:0`、`terraform plan -detailed-exitcode` は 0（`No changes.`）。シークレット `simplechat/gemini-api-key` は Terraform の管理外なので残っており、片付けのときに `delete-secret` で消す。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：（Green を出す前の 2026-12-04 に決めた）
  1. Green のエラーが 0 件（呼び出しの `FunctionError` なし、ログに `Error:` の行なし）
  2. Green の応答時間（`REPORT` の Duration。コールドスタートの行は除く）の中央値が、Blue の 2 倍を超えない
  3. Green の回答が質問に沿っていて、途中で切れていない（ログの `stopReason` が `end_turn`）
  - Green の件数が 3 件未満なら判断せず、もう 30 回呼び出してから判断する。1〜3 のどれかを満たさなければ切り戻す。
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変えただけ（1 か所）。Blue はバージョン 1（Nova Lite）、Green はバージョン 2（Nova Micro）。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

| 段階 | plan の最後の行 | 変わるリソース |
|---|---|---|
| エイリアス化 | `Plan: 3 to add, 3 to change, 2 to destroy.` | `aws_lambda_alias.live` の作成、`aws_lambda_permission.api_gateway`（`qualifier = "live"` で置き換え）と `aws_api_gateway_deployment.chatbot` の置き換え、`aws_api_gateway_integration.chat_post` の `uri`・`aws_api_gateway_stage.prod`・`aws_lambda_function.chat` の `publish = false -> true` の更新 |
| カナリア（10%） | `Plan: 0 to add, 2 to change, 0 to destroy.` | `aws_lambda_function.chat`（`MODEL_ID` と新しいバージョン）、`aws_lambda_alias.live` に `routing_config` を追加 |
| 切り替え | `Plan: 0 to add, 1 to change, 0 to destroy.` | `aws_lambda_alias.live` の `function_version = "1" -> "2"`、`routing_config` の削除 |
| 切り戻し | `Plan: 0 to add, 1 to change, 0 to destroy.` | `aws_lambda_alias.live` の `function_version = "2" -> "1"` |

  エイリアス化のあと、最初のバージョンが `1` であることを `terraform output chat_lambda_latest_version` で確かめ、`live` を 3 回呼んで `ExecutedVersion` が `1`、ログインなしの API が 401 のままであることを確かめた。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：1 回目の 30 回では Green が 1 回だけだったため、基準どおり判断せずにもう 30 回呼んだ。合計 60 回の結果（ログは `aws logs tail ... --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT ?Error ?Switching'` を、ログストリーム名の `[1]`・`[2]` で集計）：

| | Blue（バージョン 1、Nova Lite） | Green（バージョン 2、Nova Micro） | 基準 | 判定 |
|---|---|---|---|---|
| 回数 | 55 回（92%） | 5 回（8%） | Green 3 件以上 | ✅ |
| エラー | 0 | 0 | 0 件 | ✅ |
| 応答時間の中央値（コールドスタートを除く） | 646 ms（420〜1,773） | 489 ms（405〜528） | Blue の 2 倍以下 | ✅（0.76 倍） |
| コールドスタート（`Init Duration` のある行） | 6,320 ms | 6,094 ms | 比較から除く | — |
| 出力トークンの中央値 | 52（31〜218） | 32（31〜52） | — | — |
| `stopReason` | `end_turn` のみ | `end_turn` のみ | 途中で切れない | ✅ |
| 回答の中身（`Hello` への応答） | あいさつと、手伝えることの案内 | ほぼ同じ内容 | 質問に沿う | ✅ |

  - `Using model:` の行で、バージョン 1 は `us.amazon.nova-lite-v1:0`、バージョン 2 は `us.amazon.nova-micro-v1:0` を使っていることを確かめた。
  - 各バージョンの最初の呼び出しが 6 秒前後かかったのは、コールドスタートに加えて、自分のアカウントの Bedrock で `ThrottlingException` を受けてから共有のロールに切り替える処理（`Switching` の行）が、実行環境ごとに 1 回入るため。
- 2-1 切り替えたか、切り戻したか、その理由：**切り替えた**。決めておいた 3 つの基準をすべて満たした（エラー 0、応答時間 0.76 倍、すべて `end_turn` で内容も沿っていた）。ただし Green は 5 件だけで、質問も `Hello` という簡単なものだったので、難しい質問での回答の質までは確かめられていない。実際の運用なら、割合を上げるか、代表的な質問のセットで追加の確認をしてから全体を切り替える。切り替えのあと `live` を 30 回呼び、30 回ともバージョン 2 が答えたことを確かめた。
- 2-1 切り戻しにかかった時間：`stable_version = "1"` に戻して plan と apply を行い、**34.6 秒**（plan 18.8 秒＋apply 15.8 秒）。古いバージョン 1 は残っているので、作り直しは不要だった。直後に 10 回呼び、10 回ともバージョン 1 が答えた。AWS CLI の `update-alias` だけなら **1.9 秒** だった（下）。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` のあとの `terraform plan` は、実物とコードのずれを次のように示した。

```text
  # aws_lambda_alias.live will be updated in-place
      ~ function_version = "2" -> "1"
Plan: 0 to add, 1 to change, 0 to destroy.
```

  **コードを実物に合わせた**（`terraform.tfvars` を `stable_version = "2"` に書き換え、`terraform plan` が `No changes.` になることを確認）。理由：緊急時に CLI で変えたのは、その時点で正しいと判断した状態なので、コードのほうを直さないと、次に誰かが別の変更で `terraform apply` したときに、緊急の対応が気づかれないまま元に戻ってしまう。CLI の変更は速い（1.9 秒）が、そのままにすると「コードが正しい状態を表している」という IaC の前提が崩れるので、変えたらすぐにコードへ反映するところまでを手順にするべきだと考えた。ただし `stable_version` を書いた `terraform.tfvars` は `.gitignore` で Git に入らないので、この「そろえた」状態は自分の PC の中にしかない。problem.md の「Codespace を作り直したとき」の手順で `terraform.tfvars.example` から作り直すと `stable_version` が消え（null＝最新のバージョン）、気づかないうちに指す先が変わりうる。チームで運用するなら、秘密でない `stable_version` や `canary_weight` は Git に入れるファイル（例：`deploy.auto.tfvars`）に分け、変更をレビューできるようにするべきだと考えた。最終的な状態はバージョン 2（Green、切り替えの判断どおり）で、`live` を 5 回呼んで 5 回ともバージョン 2 を確かめた。
- 2-2 使った AI と、指示（貼り付け）：（未実施。2-2 は、確認なしで実行する設定を使わないことが条件なので、2-1 で使った AI のセッション（コマンドの自動承認の設定）とは別に、確認を求める設定の Claude Code で行う予定）
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：発展2-2 を終えたあと、宿題の提出期限まで。`terraform destroy`、`delete-state-bucket.sh`、Secrets Manager の `simplechat/gemini-api-key` の削除の 3 つを行う）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
