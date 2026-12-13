# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：E1CU72JMRHQV56
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T14:28:34.970000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-13T14:28:35.644000+00:00 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 8, "totalTokens": 22, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T14:28:35.650000+00:00 REPORT Duration: 2585.53 ms Billed Duration: 2945 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 358.62 ms
```

- 気づき・疑問：Terraformを利用することで、複数のAWSサービスを一括して構築できることを確認した。planで事前に変更内容を確認することが重要だと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWSへのチャットアプリのデプロイ、ログイン、AI応答、未認証アクセスの拒否、CloudWatchログの確認、月額費用の試算を行った。
- 基礎の記録：

  - 動作：2026年12月13日23時28分頃に動作確認を実施。
  - 質問：日本の首都はどこですか？一文で答えてください。
  - 回答：日本の首都は東京です。
  - モデル：us.amazon.nova-lite-v1:0
  - 入力トークン：14
  - 出力トークン：8
  - 合計トークン：22
  - Lambda実行時間：2585.53 ms
  - 課金対象時間：2945 ms

  **公開範囲**

  CloudFront経由でログイン画面にアクセスできるが、
  チャットAPIの利用にはCognito認証が必要である。
  未認証アクセスではHTTP 401が返ることを確認した。
  ユーザーの自己登録は禁止され、管理者が登録した
  ユーザーのみが利用できる構成である。
  S3への直接の一般公開も禁止されている。

  **構成**

  - CloudFront：フロントエンドの配信
  - S3：静的ファイルの保存
  - Cognito：ユーザー認証
  - API Gateway：APIの受付と認証
  - Lambda：チャット処理
  - Bedrock：LLMによる回答生成
  - CloudWatch：ログの記録
  - IAM：サービス間の権限管理
  - Terraform：インフラ構成の管理

  **月額費用の試算**

  利用者100人、1人1日10回、月20日と仮定する。

  - 月間リクエスト数：100 × 10 × 20 = 20,000回
  - 月間入力トークン：280,000
  - 月間出力トークン：160,000
  - 入力単価：100万トークン当たり0.06 USD
  - 出力単価：100万トークン当たり0.24 USD
  - 入力費用：0.0168 USD
  - 出力費用：0.0384 USD
  - Bedrock合計：0.0552 USD/月
  - 1 USD = 150円と仮定すると約8.3円/月

  今回の短い質問の実測値に基づく試算である。
  長い会話ではトークン数と費用が増加する。
  Lambda、API Gateway、S3、CloudFront等の費用は
  この試算に含めていない。

  料金参照先：https://aws.amazon.com/bedrock/pricing/
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用して実行手順の整理、コマンドの確認、planのレビュー、費用試算、解答の下書き作成を行った。AWS認証、コマンド実行、ブラウザでのログイン、チャット応答、HTTP 401、CloudWatchログは自分で実行・確認した。
- 気づき・疑問：LLMを利用したアプリケーションでは、モデルの呼び出しだけでなく、認証、権限管理、ログ監視、コスト管理も重要であると感じた。会話が長くなった場合のトークン消費量についても確認したい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
