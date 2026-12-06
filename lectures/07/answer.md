# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E364B0B1E235Z6
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T15:04:41.663000+00:00 2026/12/06/[$LATEST]f1d8e4e0f3404e2885a79f8a49405503 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがありましたら、どうぞお知らせください。元気に過ごしていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 34, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T15:04:41.680000+00:00 2026/12/06/[$LATEST]f1d8e4e0f3404e2885a79f8a49405503 REPORT RequestId: 07c31c36-47b9-4b65-97f8-949e005e4acd       Duration: 2707.10 ms    Billed Duration: 3063 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 355.74 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：simplechat を AWS にデプロイし、CloudWatch Logs による動作・トークン数・実行時間の確認、公開範囲と Terraform リソース構成の整理、Amazon Bedrock の推論月額試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- **動作：** ログイン後に「こんにちは」を送信し、CloudWatch Logs で実行時刻（`2026-12-06T15:04:40Z`）、使用モデル（`us.amazon.nova-lite-v1:0`）、トークン数（`inputTokens: 2`、`outputTokens: 34`、`totalTokens: 36`）、Lambda 実行時間（`Duration: 2707.10 ms`、`Billed Duration: 3063 ms`、`Init Duration: 355.74 ms`）を確認した。
  - **公開範囲：** フロントエンドの URL（CloudFront）はインターネットから誰でもアクセスできログイン画面までは表示される（S3 バケットへの直接アクセスは不可）。画面からの新規サインアップは無効化されており、`allowed_emails` に事前登録したユーザーのみ利用可能。API は Cognito 認証が必須で、未ログイン状態では `401 Unauthorized` となりチャット機能は利用できない。
  - **構成：** `terraform state list` で確認したリソースと役割の対応は以下の通り。
    - 画面配信：`aws_s3_bucket.frontend`、`aws_cloudfront_distribution.frontend`、`aws_cloudfront_origin_access_control.frontend`
    - 認証：`aws_cognito_user_pool.main`、`aws_cognito_user_pool_client.main`、`aws_cognito_user.allowed_users`
    - API 受付・認可：`aws_apigatewayv2_api.main`、`aws_apigatewayv2_authorizer.cognito`、`aws_apigatewayv2_route.chat`、`aws_apigatewayv2_stage.default`
    - チャット処理・権限：`aws_lambda_function.chat`、`aws_iam_role.lambda_exec`、`aws_iam_role_policy.lambda_bedrock`
    - AI 推論：Amazon Bedrock（`us.amazon.nova-lite-v1:0`）
    - ログ：`aws_cloudwatch_log_group.lambda`、`aws_cloudwatch_log_group.api_gateway`
  - **月額試算：** 利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月、1 回あたり入力 2 トークン・出力 34 トークン（STEP 5 の `usage` 実測値）、`us.amazon.nova-lite-v1:0` の単価（入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン）で試算した結果、推論の月額は **$0.1656 / 月（約 25 円）** となった。実際の運用では質問文が長くなるほか会話履歴も毎回入力トークンに加算されるため、これより増加する。
- AI ツールを使った箇所と、自分で確かめた範囲：ログ確認コマンドの意味や単価・計算式の整理に AI を利用し、実際の画面でのログイン・チャット応答、`curl` の 401 応答、CloudWatch Logs の `usage` と実行時間、`terraform state list` の出力は自分で実行して確認した。
- 気づき・疑問：短い挨拶だけでも出力トークンが入力トークンの 17 倍になり、さらに会話を続けると過去の履歴も毎回入力トークンに含まれるため、トークン設計がコストに直結すると分かった。また、待機時の固定費がほぼかからないサーバーレス構成は学習・検証用途に非常に適していると感じた。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケットsimplechat-tfstate-************-us-east-1を削除しました。