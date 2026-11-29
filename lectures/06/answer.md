# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})、aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3 developer guide', 'topics': ['general']})
- 気づき・疑問：MCPを利用することで、エージェント本体のコードを変更せず、設定ファイルに数行追記するだけで外部ツールを追加できることを確認した。また、ローカルで動作するMCPサーバーとリモートで動作するMCPサーバーが、モデルからは共通の形式で利用できることが興味深かった。STEP 4では、モデルが日本語で検索した後、英語に検索条件を変更して再検索していた。モデルが検索結果を踏まえて自律的に次のツール呼び出しを行う仕組みを確認できた。一方で、複数回のツール呼び出しによるトークン消費量の増加や、外部サーバーへの情報送信に関するセキュリティ管理も重要になると感じた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
