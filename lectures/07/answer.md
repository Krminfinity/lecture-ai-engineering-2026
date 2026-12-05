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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3K1RKO7K0XL41
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T13:04:27.177000+00:00 2026/12/05/[$LATEST]54454cc7c0a44a31b25236349f1cec4a Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:04:28.344000+00:00 2026/12/05/[$LATEST]54454cc7c0a44a31b25236349f1cec4a Bedrock response: {"output": {"message": {"content": [{"text": "クラウドコンピューティングは、インターネットを通じて計算リソース（サーバー、ストレージ、ソフトウェアなど）を提供する技術です。ユーザーは、物理的なハードウェアを所有することなく、オンデマンドでこれらのリソースを利用できます。これにより、柔軟性、コスト効率、そして拡張性が向上します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 18, "outputTokens": 79, "totalTokens": 97, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:04:28.358000+00:00 2026/12/05/[$LATEST]54454cc7c0a44a31b25236349f1cec4a REPORT RequestId: 9fe30c6a-ed3c-4a1c-92cf-762b8af09fbc    Duration: 3041.95 ms     Billed Duration: 3400 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 357.81 ms
```

- 気づき・疑問：
  - Terraformを利用することで、複数のAWSサービスを個別に設定することなく、一括して構築できることを確認した。
  - planを確認することで、実際にリソースを作成する前に変更内容を把握できた。
  - 最初にチャット画面へアクセスした際、URLにターミナルの仮想環境名が混入していたため、名前解決エラーが発生した。正しいURLでアクセスすることで解決した。
  - 認証されていないAPIへのアクセスに対してHTTP 401が返ることを確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  - AWS SSOによる認証とBedrockへの接続確認
  - Terraformのstateを保存するS3バケットの作成
  - フロントエンドのビルド
  - TerraformによるAWSリソースの初回デプロイ
  - チャットアプリへのログインと回答生成の確認
  - 認証なしでのAPIアクセスの確認
  - CloudWatch Logsによる動作確認
  - 実測したトークン数に基づく月額推論費用の試算

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**

  2026年12月5日22時04分（日本時間）に、デプロイしたチャットアプリにログインし、以下の質問を送信した。

  「クラウドコンピューティングとは何ですか？3行で説明してください。」

  正常に回答が返ることを確認した。また、CloudWatch Logsから以下の情報を取得した。

  | 項目 | 結果 |
  | --- | --- |
  | モデル | Amazon Nova Lite |
  | モデルID | us.amazon.nova-lite-v1:0 |
  | 入力トークン数 | 18 |
  | 出力トークン数 | 79 |
  | 合計トークン数 | 97 |
  | Lambda実行時間 | 3041.95 ms |
  | 課金対象実行時間 | 3400 ms |
  | 初期化時間 | 357.81 ms |
  | 割当メモリ | 128 MB |
  | 最大メモリ使用量 | 90 MB |

  **公開範囲**

  CloudFrontを通じてチャットアプリの画面にはインターネットからアクセスできるが、チャット機能を利用するにはCognitoによる認証が必要である。

  Cognitoは管理者によるユーザー登録のみを許可する設定になっており、第三者が自由にアカウントを作成することはできない。

  認証情報を付与せずにAPIを直接呼び出したところ、HTTP 401と`Unauthorized`が返った。

  また、フロントエンドを保存するS3バケットはパブリックアクセスをブロックする設定になっている。

  **構成**

  Terraformのplanおよびapplyの結果から、主なAWSサービスとその役割を以下のように整理した。

  | AWSサービス | 役割 |
  | --- | --- |
  | Amazon S3 | フロントエンドの静的ファイルの保存 |
  | Amazon CloudFront | フロントエンドの配信 |
  | Amazon Cognito | ユーザー認証 |
  | Amazon API Gateway | APIの受付と認証の確認 |
  | AWS Lambda | リクエストの処理とBedrockの呼び出し |
  | Amazon Bedrock | LLMによる回答生成 |
  | Amazon CloudWatch Logs | Lambdaの実行ログの記録 |
  | AWS IAM | AWSサービス間のアクセス権限の管理 |

  Terraformのstateは、アプリケーション用とは別のS3バケットに保存されている。

  **月額試算**

  以下の利用条件を仮定する。

  - 利用者数：100人
  - 1人あたりの利用回数：1日10回
  - 月間利用日数：20日
  - 月間リクエスト数：20,000回
  - 1回あたりの入力トークン数：18
  - 1回あたりの出力トークン数：79

  Amazon Nova Liteの推論料金を以下のとおりとする。

  - 入力：100万トークンあたり0.06 USD
  - 出力：100万トークンあたり0.24 USD

  料金参照先：AWS公式 Amazon Bedrock Pricing

  入力トークンの月額費用：

  20,000 × 18 × 0.06 ÷ 1,000,000 = 0.0216 USD

  出力トークンの月額費用：

  20,000 × 79 × 0.24 ÷ 1,000,000 = 0.3792 USD

  合計月額推論費用：

  0.0216 + 0.3792 = 0.4008 USD

  1 USD = 160円と仮定すると、約64円となる。

  ただし、これは今回実測した短い質問と回答に基づく推論費用のみの試算であり、Lambda、API Gateway、S3、CloudFront、CloudWatch Logsなどの利用料金は含まれていない。

  また、会話履歴が長くなる場合には、入力トークン数が増加し、推論費用も増加すると考えられる。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIツールとしてChatGPTを使用した。
  - 演習手順の整理、コマンドの確認、エラーの原因の特定、Terraformのplanの確認、ログの分析、月額費用の試算、解答ファイルの作成に利用した。
  - AWSへのログイン、ターミナルでのコマンド実行、Terraformのplanとapplyの結果、ブラウザでのログインと回答生成、HTTP 401の応答、CloudWatch Logsの取得は自分で実施・確認した。

- 気づき・疑問：
  - 今回の試算では、短い質問と回答であればLLMの推論費用を比較的低く抑えられることが分かった。
  - 実際のサービス運用では、推論費用だけでなく、周辺サービスの料金、会話履歴の長さ、利用者数の増加なども考慮する必要がある。
  - また、クラウド上のリソースは開発環境を停止しただけでは削除されないため、利用終了後の片付けも重要である。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。