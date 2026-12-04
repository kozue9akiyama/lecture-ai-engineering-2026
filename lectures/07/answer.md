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
          + "Project"     = "simplechat"-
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
- STEP 4 の `cloudfront_distribution_id`： "E2Z568VBOCXZ8K"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
2026-12-02T11:09:18.213000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae Using model: us.amazon.nova-lite-v1:0
2026-12-02T11:09:19.762000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae Bedrock response: {"output": {"message": {"content": [{"text": "「にほん」という言葉は日本語で「日本」と書きます。日本はアジアに位置する島国で、首都は東京です。日本は独特の文化、美食、技術、そして歴史で知られています。観光スポットとしては、東京タワー、富士山、京都の寺院、沖縄のリゾートなどが有名です。また、日本のアニメや漫画、サブカルチャーも世界中で人気があります。\n\nもし「にほん」に関連する具体的な質問やトピックがあれば、ぜひ教えて下さい。例えば、日本の観光、食べ物、文化などについて詳しく知りたい場合などです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 143, "totalTokens": 149, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T11:09:19.774000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae REPORT RequestId: 499e049a-1e9f-4dce-9e5b-a3ba900b3e00        Duration: 3356.22 ms    Billed Duration: 3702 ms        Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 345.18 ms
2026-12-02T11:09:24.985000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae Using model: us.amazon.nova-lite-v1:0
2026-12-02T11:09:28.841000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae Bedrock response: {"output": {"message": {"content": [{"text": "理解しました。「にほん」は日本語で「日本」と書きます。日本は世界的に知られた国で、様々な面で独自の文化を持っています。\n\n以下に日本に関するいくつかの興味深い事実を紹介します：\n\n1. **地理**: 日本は東アジアに位置し、東シナ海、日本海、太平洋に囲まれた島国です。4つの主要な島（北海道、本州、四国、九州）と数多くの小さな島々で構成されています。\n\n2. **文化**: 日本は伝統的な文化と現代文化の融合で知られています。茶道、華道、書道、そして着物など、日本の伝統的な文化は美しく洗練されています。また、アニメ、アイドル、ファッションなど現代文化も世界的に影響力があります。\n\n3. **食文化**: 日本料理（和食）は世界的に有名で、寿司、刺身、ラーメン、天ぷら、お寿司など様々な料理があります。食材の新鮮さと調理法が特徴です。\n\n4. **テクノロジー**: 日本は多くの分野で先進的な技術を開発しています。自動車、エレクトロニクス、ロボット工学、特にアニメや漫画の分野で世界的に影響力があります。\n\n5. **観光スポット**: 日本には多くの観光スポットがあります。東京のスカイツリー、京都の金閣寺、奈良の東大寺、北海道の富士山、沖縄のリゾートなど、見どころがたくさんあります。\n\n6. **行事**: 桜の季節、秋の紅葉、祭りなど、日本には四季折々の行事がたくさんあります。例えば、花見、盆踊り、節分、そしてお正月などがあります。\n\nもし、日本に関する特定のトピックについて詳しく知りたいことがあれば、ぜひ教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 162, "outputTokens": 414, "totalTokens": 576, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T11:09:28.854000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae REPORT RequestId: 7b28aafe-6f18-4ea1-a90b-dfedbcb8bde3        Duration: 3869.30 ms    Billed Duration: 3870 ms        Memory Size: 128 MB Max Memory Used: 90 MB
2026-12-02T11:09:37.944000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae Using model: us.amazon.nova-lite-v1:0
2026-12-02T11:09:41.259000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae Bedrock response: {"output": {"message": {"content": [{"text": "「日本の」という言葉は「日本」に関連する、または日本に属するものを意味します。例えば、次のような文章で使われます：\n\n- **日本の文化**：日本の伝統的な文化や習慣を指します。\n- **日本の食べ物**：日本の料理や食文化を指します。例えば、寿司、ラーメン、天ぷらなど。\n- **日本の技術**：日本の先進的な技術や発明を指します。例えば、自動車、電子機器、ロボット工学など。\n- **日本の観光地**：日本の有名な観光スポットや名所を指します。例えば、東京タワー、富士山、京都の寺院など。\n\n以下に、日本に関するいくつかのトピックとそれぞれの簡単な説明を紹介します：\n\n1. **日本の文化**\n   - **和食**：伝統的な日本料理で、新鮮な食材と調理法が特徴です。\n   - **茶道**：日本の伝統的な儀式で、お茶を点てる方法や道具が美しいです。\n\n2. **日本の食べ物**\n   - **寿司**：酢飯に魚や海藻をのせた料理です。\n   - **ラーメン**：麺料理で、様々な種類のスープと具材があります。\n\n3. **日本の技術**\n   - **アニメ**：日本のアニメーションは世界的に人気があります。\n   - **自動車**：トヨタやホンダなどの日本車は品質と技術で知られています。\n\n4. **日本の観光地**\n   - **東京スカイツリー**：東京のシンボルの一つで、展望台があります。\n   - **京都の金閣寺**：有名な黄金の寺院で、美しい景観が特徴です。\n\n5. **日本の行事**\n   - **桜の季節**：春に咲く桜は日本の国花で、花見が人気です。\n   - **お正月**：日本の新年の祝い方で、家族が集まってお祝いします。\n\nこれらのトピックは、日本について知ることで得られる興味深い事実の一部に過ぎません。日本に関する特定のトピックや質問があれば、ぜひ教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 581, "outputTokens": 490, "totalTokens": 1071, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T11:09:41.274000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae REPORT RequestId: 812eb9bc-cf73-44f1-937d-cca02021d7f3        Duration: 3329.75 ms    Billed Duration: 3330 ms        Memory Size: 128 MB Max Memory Used: 90 MB
2026-12-02T11:10:03.284000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae Using model: us.amazon.nova-lite-v1:0
2026-12-02T11:10:05.806000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は「東京（とうきょう）」です。東京は日本で最も人口の多い都市であり、政治、経済、文化の中心地です。以下に、東京に関するいくつかの情報を提供します：\n\n1. **政治の中心**：東京は日本の政治の中心地であり、内閣総理大臣の官邸や国会議事堂があります。\n\n2. **経済の中心**：東京は日本の経済の中心地で、多くの大企業や金融機関の本社が集まっています。東京証券取引所は世界で最も大きな証券取引所のひとつです。\n\n3. **文化の中心**：東京は日本で最も多様な文化活動が行われる都市の一つです。多くの美術館、博物館、劇場、そして音楽ホールがあります。\n\n4. **観光の中心**：東京には多くの観光スポットがあります。例えば、東京スカイツリー、浅草寺、原宿、渋谷、新宿などです。\n\n5. **交通の中心**：東京は国際空港（羽田空港、成田空港）があり、日本の鉄道網の中心地でもあります。地下鉄やJR線など、交通機関が発達しています。\n\n東京は、その多様な文化、美食、そして活気に満ちた都市生活で、世界中の観光客を魅了しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1082, "outputTokens": 286, "totalTokens": 1368, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T11:10:05.814000+00:00 2026/12/02/[$LATEST]4a7f5d2f509249fd80362fcff4f88fae REPORT RequestId: 6b634da4-e388-4dfa-827d-b321ec33de52        Duration: 2529.92 ms    Billed Duration: 2530 ms        Memory Size: 128 MB Max Memory Used: 90 MB
(aie2026-exercises) @kozue9akiyama ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform 

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：AWSにチャットアプリをデプロイし、動作・認証・ログ・構成を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：12/2 Nova Liteで回答を確認。入力6、出力143トークン、実行時間3356.22ms
公開範囲：画面URLは公開。登録された利用者のみログイン可能。自由なサインアップは不可。認証なしのAPIアクセスは４０１となる。
構成：画面配信CloudDFront、画面保存S3、利用者認証Cognito、APIの入口 API Gateway、アプリの処理Lambda、回答生成　Bedrock(Nova Lite)、 ログ管理CloudWatch Logs
月額試算：100 人　✖️10回✖️20 日　＝　20000回
20000 ✖️(6✖️0.06+143 ✖️0.24)/1000000 = 0.6936$/月、無料枠控除前、推論費用のみ
aws_cognito_user_pool.chatbot
aws_lambda_function.chat
aws_s3_bucket.website
aws_api_gateway_rest_api.chatbot
aws_cloudfront_distribution.website
aws_cloudwatch_log_group.chat_lambda
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTでや費用計算を確認した
- 気づき・疑問：AIモデルの公開には、AIモデルだけでなく、認証や管理権限などの複数のサービスが必要だとわかった。Safariでも動作を確認したが、日本語で質問したのに中国語で回答が返ってきた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：index.pyのmaxTokensを 512から128に変更し回答の長さにどのような影響があるか確認
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.
aws_lambda_function.chat
source_code_hash
- 変更の前後の結果（同じ質問での違い）：「」」」日本の四季について詳しく説明してください」と質問した。は春夏秋冬について説明したが、変更後は春の説明の途中で終了した。トークンををようやくして回答するわけではないことがわかった。
- 戻し方と、戻した結果：maxTokensを 512から128に戻し、再度planとapplyを実行した。をしたところ、回答が長くなり、冬まで説明されたことを確認した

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
