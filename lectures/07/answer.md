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

- どこまで進んだか：実装（発展へ進行中）
- やったこと：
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

推論以外（無料利用枠を引く前。単価は各サービスの us-east-1 の料金ページの標準単価）：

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
- 気づき・疑問：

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
| 1 回あたりの推論費用（入力 Lite $0.06・Micro $0.035／100 万） | 約 $0.000014 | 約 $0.000012 |

  - 変更前（Lite）の回答の例：「AWS Bedrock is a managed service that offers a foundation for building, deploying, and scaling generative AI applications. It provides pre-trained foundation mo…」
  - 変更後（Micro）の回答の例：「AWS Bedrock is a service offered by Amazon Web Services (AWS) that provides a foundation for building, deploying, and scaling generative AI applications. It off…」
  - どちらも 3 文で、内容も正しかった。Micro のほうが 1 文が長く、出力トークンが約 1.4 倍になったため、単価は約 4 割安いのに、1 回あたりの費用の差は小さかった。温まった状態（2 回目）の応答は Micro のほうが速かった（729 ms 対 約 925 ms）。
  - 変更後の 1 回目は、Lambda の設定変更で実行環境が作り直され（`Init Duration` 347 ms）、さらに自分のアカウントの Bedrock で `ThrottlingException` を受けてから共有のロールに切り替える処理（ログの `Switching` の行）が入ったため、6 秒かかった。設定を変えた直後の 1 回目は遅くなるので、比べるときはコールドスタートの行を除く必要がある。
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので、`git restore` ではなく、`model_id` の行を手で `us.amazon.nova-lite-v1:0` に書き直した。`terraform plan -out=day7.tfplan` が逆向きの差分（`"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"`、`Plan: 0 to add, 1 to change, 0 to destroy.`）だけであることを確かめてから適用し、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` となった。同じ質問を送ってログが `Using model: us.amazon.nova-lite-v1:0` に戻ったこと、`terraform plan -detailed-exitcode` が 0（`No changes.`）であることを確かめた。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
