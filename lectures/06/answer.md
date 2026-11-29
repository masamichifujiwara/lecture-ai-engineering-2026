# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
  - ツール名が `search_glossary` から `glossary_search_glossary` のように「サーバー名_」のプレフィックス付きに変わった（複数サーバー間で同名のツールが衝突・混同しないように区別するため）。
  - 引数スキーマに `"title": "Query"` が付与されるなどMCP経由のJSON Schema形式で取得されているが、説明文（docstring）や基本的な入出力構造は同じで、モデル側からは同じ形のツールとして扱える。
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
  - ツール呼び出し：`glossary_search_glossary({'query': 'LoRA'})`
  - `requests`（モデル応答）の回数：2回（1回目でツール呼び出しを判断・要求し、2回目でツール実行結果を受け取って最終回答を生成した）
- MCP サーバーに公開したツールと、その説明文：
  - ツール名：`glossary_get_lecture_summary`（元の関数名：`get_lecture_summary`）
  - 説明文：指定した回（1始まりの整数）の講義の要点を返す。「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：
  - ツール呼び出し：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
  - 外部MCPサーバー（`mcp-server-fetch`）を設定ファイルに追加しただけで、`fetch_` プレフィックス付きのツールとして認識・実行され、指定URLの内容を取得して要約できた。

## 宿題

- 取り組んだレベル：基礎
- やったこと：
　1. `app/mcp_server.py --http` でHTTPサーバーを起動し、`app/mcp_servers.json` を `url` 指定（`http://127.0.0.1:8000/mcp`）に切り替えて、`stdio` と Streamable HTTP の通信方式を比較した。
  2. `app/tools.py` の `search_glossary` の docstring を一時的に書き換え、`--list-tools` の表示と `--trace` でのツール選択挙動の変化を確認した。
- 結果：
1. `stdio` ではエージェント実行ごとにローカルでサブプロセスが起動されるのに対し、Streamable HTTP では事前に立ち上げた常駐サーバーの8000番ポートに対してHTTPリクエストが送られ、サーバー側にもアクセスログが記録された。
  2. docstring を書き換えると `--list-tools` に表示される説明文が即座に変わり、モデルのツール呼び出し判断（トリガー条件や頻度）も説明文の指示に強く影響を受けて変化した。
- 気づき・疑問：
  - MCPサーバー側の実装（`tools.py` や `mcp_server.py`）を変えなくても、`mcp_servers.json` の設定だけでローカル実行（`stdio`）とリモート/常駐実行（Streamable HTTP）を切り替えられるため、開発環境から本番環境への移行がしやすいと感じた。
  - LLMにとって docstring は単なる人間用のコメントではなく「プロンプトの一部（ツール選択の仕様書）」として機能するため、曖昧な表現や過剰な指示を書くと意図しないツール呼び出しにつながる点に注意が必要だと分かった。
