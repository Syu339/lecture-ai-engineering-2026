# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック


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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E4XT3AGIS0D7A
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T10:27:30.525000+00:00 2026/12/13/[$LATEST]6531d2fcc64e42718b157a165fd8b00b Using model: us.amazon.nova-lite-v1:0
2026-12-13T10:27:32.578000+00:00 2026/12/13/[$LATEST]6531d2fcc64e42718b157a165fd8b00b Bedrock response: {"output": {"message": {"content": [{"text": "私はオープンアシスタントという名前のAIアシスタントです。具体的には、私のような人工知能は、自然言語処理や機械学習などの技術を使用して、人間の言語を理解し、回答を提供したり、タスクを支援したりするように設計されています。私が回答を提供したり、質問に答えたりするのは、その一環です。私はオープンソースのプロジェクトとして開発されており、誰でもアクセスして、自分のニーズに合わせてカスタマイズすることができます。私が持つ知識は、私が最後に学習したデータセットに基づいており、常に更新されています。しかし、私は個人的な意見や感情を持たず、人間の感情や意見を完全に理解することには限界があります。私が提供する情報は、私が学習したデータセットに基づいており、常に正確で最新のものであるとは限りません。したがって、重要な決定を下す前には、専門家や信頼できる情報源に相談することをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 223, "totalTokens": 227, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T10:27:32.586000+00:00 2026/12/13/[$LATEST]6531d2fcc64e42718b157a165fd8b00b REPORT RequestId: ffcb0a02-0b30-4c07-bff0-1d6aa9b2aac9        Duration: 3849.42 msBilled Duration: 4188 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 337.94 ms
```

- 気づき・疑問：Terraformを利用することで、AWS上に作成するリソースや付与する権限を事前に確認した上で、複数のサービスを一括で構築できることが分かった。また、認証情報を付与せずにAPIを呼び出すと401エラーが返ることから、認証が機能していることを確認できた。CloudWatch Logsを利用することで、使用モデル、入出力トークン数、処理時間、メモリ使用量を把握できる点も理解できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  Terraformを利用してAWS上にチャットアプリをデプロイした。
  36個のリソースが正常に作成され、チャットアプリでの回答生成、
  APIの認証制御、CloudWatch Logsによるログの取得を確認した。
  また、アプリの構成と公開範囲を整理し、月額費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  ### 動作
  - 実行日時：2026年12月13日 19:27:30（日本時間）
  - 使用モデル：Amazon Nova Lite
  - モデルID：us.amazon.nova-lite-v1:0
  - 入力トークン数：4
  - 出力トークン数：223
  - 合計トークン数：227
  - Lambdaの実行時間：3,849.42ms
  - Lambdaの課金対象時間：4,188ms
  - Lambdaの設定メモリ：128MB
  - 最大メモリ使用量：90MB
  - Bedrockから正常に回答が返ることをログで確認した。
  - 認証情報を付与せずにAPIを呼び出した結果、
    HTTP/2 401が返ることを確認した。

  ### 公開範囲
  - 画面のURL：インターネット上からアクセス可能であるが、ログインしなければチャット機能は利用できない。
  - API：インターネット上からアクセス可能であるが、Cognitoによる認証が必要である。認証情報がない場合は401エラーが返る。
  - サインアップ：一般ユーザーによる新規登録はできない。Terraformのallowed_emailsに設定されたユーザーのみログインできる構成となっている。
  - S3：パブリックアクセスが禁止されており、CloudFront経由で画面ファイルを配信する構成となっている。

  ### 構成

  | 役割 | AWSサービス | Terraformリソース |
  |---|---|---|
  | 画面の配信 | CloudFront | aws_cloudfront_distribution.website |
  | 画面ファイルの保存 | S3 | aws_s3_bucket.website |
  | 利用者の認証 | Cognito | aws_cognito_user_pool.chatbot |
  | APIの入口 | API Gateway | aws_api_gateway_rest_api.chatbot |
  | アプリの処理 | Lambda | aws_lambda_function.chat |
  | 回答の生成 | Bedrock | LambdaからAmazon Nova Liteを呼び出す |
  | Bedrockの利用権限 | IAM | aws_iam_role_policy.chat_lambda_bedrock |
  | ログの保存 | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda |

  ### 月額試算

  以下の利用条件を仮定した。

  - 利用者数：100人
  - 1人あたりの質問数：10回/日
  - 月間利用日数：20日
  - 月間質問数：20,000回
  - 1回あたりの入力トークン数：4
  - 1回あたりの出力トークン数：223

  Amazon Nova Liteのオンデマンド料金は以下のとおり。

  - 入力：100万トークンあたり0.06 USD
  - 出力：100万トークンあたり0.24 USD

  月額費用の計算：

  入力費用：
  20,000 × 4 ÷ 1,000,000 × 0.06
  = 0.0048 USD

  出力費用：
  20,000 × 223 ÷ 1,000,000 × 0.24
  = 1.0704 USD

  合計：
  0.0048 + 1.0704 = 1.0752 USD/月

  1 USD = 150円と仮定した場合、推論費用は月額約161円となる。

  なお、無料利用枠やクレジットは考慮していない。無料利用枠の適用条件はアカウントの契約形態等によって異なる。また、Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatch Logs等の利用料金は別途発生する。

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを利用してTerraformのplanの読み取り、AWSの各リソースの役割の整理、ログの分析、月額費用の試算及び提出内容の整理を行った。Terraformのplan及びapplyの実行、APIの認証制御、Bedrockの回答生成に関するログの取得は自分で実施した。

- 気づき・疑問：
  Terraformを利用することで、複数のAWSサービスを組み合わせたアプリケーションの構築をコードで管理し、実行前に変更内容を確認できる点が有用だと感じた。また、生成AIアプリケーションの運用においては、LLMの回答精度だけでなく、認証・アクセス制御・ログ管理・コスト管理も重要であることを理解した。今回の試算では推論費用は非常に安価であったが、会話履歴の蓄積に伴う入力トークン数の増加や、利用者数の増加が費用に与える影響も考慮する必要がある。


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
- `terraform destroy` の最後の行：36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
