# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：一つ目のコマンドは「search_materials」、二つ目のコマンドは「glossary_search_glossary」
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：こんなに簡単に外部のツールを利用できることに驚いた。便利な反面、セキュリティリスクが非常に高いと思われるため、利用には細心の注意が必要だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyでget_lecture_summaryを公開
- 結果：tool callでglossary_get_lecture_summaryを呼び出せた。
- 気づき・疑問：MCPサーバーでツールを管理するのは再利用可能となるメリットがあるからだと理解したが、その分、セキュリティリスクが全体に波及するため、よく理解して利用する必要があると感じた。
