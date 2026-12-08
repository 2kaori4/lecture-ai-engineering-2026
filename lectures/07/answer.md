# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

``` # aws_lambda_function.chat will be created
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
      　+ source_code_hash               = 97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
- STEP 4 の `cloudfront_distribution_id`： E3NAFGGESQTROB
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

Using model: us.amazon.nova-lite-v1:0
2026-12-08T16:06:43.008000+00:00 2026/12/08/[$LATEST]5f87dd16e34d48d7a8040180d3046955 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda は、Amazon Web Services (AWS) が提供するサーバーレスコンピューティングサービスです。ユーザーは、バックグラウンドで実行される実行可能コード（関数）を提供し、実行のトリガー、実行時間、スケーリングなどを AWS Lambda に委ねることができます。\n\n以下に AWS Lambda の主要な特徴をいくつか挙げます：\n\n1. **サーバーレス**: サーバーの管理やインフラのセットアップに関連する複雑さを排除します。ユーザーはコードのみに集中できます。\n\n2. **イベント駆動**: 他の AWS サービス（Amazon S3、Amazon DynamoDB、Amazon Kinesis など）から発生するイベントに基づいて関数をトリガーできます。\n\n3. **自動スケーリング**: トラフィックやイベントの量に基づいて、自動的に関数インスタンスの数をスケーリングします。\n\n4. **課金**: コンピューティング時間（1ミリ秒単位で）とリソース使用量（メモリ、GPU など）に基づいて課金されます。コードが実行されていない時間は課金されません。\n\n5. **統合**: AWS の他のサービスとシームレスに統合できます。例えば、Amazon API Gateway を使用して HTTP エンドポイントを作成したり、Amazon SNS を使用して通知を受け取ったりできます。\n\n6. **セキュリティ**: IAM ロールを使用して、関数が AWS リソースにアクセスする際の認証と認可を制御できます。\n\nAWS Lambda は、動的ワークロードやバッチ処理など、さまざまな用途に適しています。例えば、画像の変換、データ処理、リアルタイムのファイル処理などです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 372, "totalTokens": 379, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
- 気づき・疑問：Terraformのplanで作成・変更・削除されるリソースを事前に確認し、applyで計画どおりに36件のリソースが作成されることを確認した。AWSマネジメントコンソールでもLambdaのコードやメモリ容量、タイムアウトを確認し、Terraformの設定が実際のAWS環境に反映されていることを理解した。
また、チャットアプリから質問するとAmazon Bedrockを通じて回答が返り、認証情報を付けずにAPIを呼び出すと401が返ることを確認した。画面を公開することと、APIの利用を許可することは別であると理解した。
CloudWatch Logsから使用モデル、入出力トークン数、実行時間、メモリ使用量を確認でき、運用時の監視や費用の試算に活用できることを学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：Amazon Bedrockを利用したチャットアプリをTerraformでAWSにデプロイし、動作、公開範囲、AWSリソースの構成を確認した。また、CloudWatch Logsから取得した入出力トークン数をもとに、月額推論費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

動作
チャットアプリから「AWS Lambdaとは何ですか？」と質問し、正常に回答が返ることを確認した。CloudWatch Logsから以下の実行結果を取得した。
項目　　　　　　　　　　実行結果

実行日時（UTC）　　　　 2026年12月8日 16:06:43

実行日時（日本時間）    2026年12月9日 01:06:43

使用モデル             us.amazon.nova-lite-v1:0

入力トークン数         7

出力トークン数         372

合計トークン数         379

実行時間（Duration）   6,327.63 ms

課金対象時間（Billed Duration）  6,686 ms

メモリ容量             128 MB

最大メモリ使用量        90 MB

公開範囲

画面のURL：URLを知っていればログイン画面を表示できる。ログアウト後はEmail、Passwordの入力欄とSign inが表示された。
質問用API：ログインした利用者はAIへの質問が可能である。認証情報を付けずにcurlでAPIを呼び出したところ、HTTP/2 401が返り、アクセスが拒否されることを確認した。
サインアップ：教材ではCognitoの allow_admin_create_user_only = true により、新規ユーザーの登録は管理者に限定されている。
以上から画面の公開とAPIの利用権限が分離されていることを理解した。

構成
terraform state list を実行し、Terraformで管理されているリソースを確認した。

役割　　　　　　　   AWSサービス　　　　　　　 リソース・モデル

画面の配信　　　　   Amazon CloudFront　　　  aws_cloudfront_distribution.website

画面ファイルの保存   Amazon S3               aws_s3_bucket.website

利用者の認証        Amazon Cognito          aws_cognito_user_pool.chatbot

APIの入口          Amazon API Gateway      aws_api_gateway_rest_api.chatbot

アプリの処理        AWS Lambda              aws_lambda_function.chat

回答の生成          Amazon Bedrock          us.amazon.nova-lite-v1:0

ログ               Amazon CloudWatch Logs  aws_cloudwatch_log_group.chat_lambda

36件の管理対象リソースと8件のデータソースが表示された。Bedrockは既存のモデルをAPIで呼び出すため、モデル自体は作成したリソースの一覧には表示されない。使用モデルは terraform output model_id で確認した。

月額試算
Amazon Nova Liteのオンデマンド推論料金をもとに、以下の条件で月額推論費用を試算した。

項目                                                        計算条件

利用者数（仮定）　　　　　　　　　　　　　　　　　　　　　　　　　10人
1人あたりの質問回数（仮定）　　　　　　　　　　　　　　　　　　　 1日5回
月間利用日数（仮定）                                          20日
月間質問数                                                   1,000回
1回あたりの入力トークン数（実測）                              7
1回あたりの出力トークン数（実測）                              372
入力単価（100万トークンあたり）                                0.06 USD
出力単価（100万トークンあたり）                                0.24 USD
月間質問数：10人 × 5回 × 20日 ＝ 1,000回
入力費用：
7 × 1,000 ÷ 1,000,000 × 0.06 ＝ 0.00042 USD
出力費用：
372 × 1,000 ÷ 1,000,000 × 0.24 ＝ 0.08928 USD
月額推論費用：
0.00042 ＋ 0.08928 ＝ 0.0897 USD

したがって、月額推論費用は約0.09 USDとなった。
今回の試算は無料枠適用前の推論費用であり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含めていない。また、1回の実測値をもとにした試算であり、質問内容や会話履歴によってトークン数と費用は変動する。
- AI ツールを使った箇所と、自分で確かめた範囲：
ChatGPTを利用して、教材の手順やコマンドの意味の理解、AWS認証エラーや作業ディレクトリの違いによるエラーへの対応、Terraformの変更計画の読み解き、ログの分析、月額費用の試算、回答の整理を行った。
コマンドの実行、AWSアカウントとStudent権限の確認、planとapplyの結果、AWSマネジメントコンソール上のLambdaのコード・設定、チャットアプリの動作、認証なしのAPI呼び出し、ログ及びリソース一覧については自分で確認した。
- 気づき・疑問：
今回の演習と宿題を通じて、AIアプリケーションを公開するには、プログラムの実装だけでなく、認証、権限管理、インフラ構築、ログ監視、費用管理などが必要であることを理解した。特に、Terraformのplanとapplyによって、変更内容を事前に確認してから実際の環境に反映できる仕組みが重要だと感じた。また、AWSマネジメントコンソールで実際に構築されたリソースを確認することで、コードとクラウド上の構成との関係を理解できた。月額費用の試算では、今回の質問では出力トークンにかかる費用が大部分を占めており、回答の長さを制御することもコスト管理につながるとわかった。
AIに作業を任せる場合でも、実行先、権限、変更内容、実行結果を人間が確認することが、安全な開発と運用において重要であると感じた。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-582224450610-us-east-1 を削除しました。　　

AWSマネジメントコンソールでS3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logsの6つのサービスを確認し、今回作成したリソースが残っていないことを確認した。
