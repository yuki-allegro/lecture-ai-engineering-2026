# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})`
- 気づき・疑問：設定ファイルに書き足すだけで、見えるツールが増えた。STEP 3 では fetch のあとに glossary も呼ばれ、複数のサーバーのツールが1つの質問で使われた。fetch のツール説明文にはモデルへの指示のような文があり、外部のサーバーを足す前に説明文を確認する必要があると感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行追加した。エージェント側のコードと設定は変えていない。
- 結果：
  - `--list-tools` のツールが2個になり、`glossary_get_lecture_summary` が表示された。
  - 「第2回では何を学びますか？」と質問すると、次のように呼ばれ、第2回（ファインチューニングとLoRA）の要点をもとに回答した。
    - `[tool call]   glossary_get_lecture_summary({'lecture': 2})`
  - モデル応答は2回だった。
  - `uv run pytest -q`：21 passed
- 気づき・疑問：エージェントは起動のたびにサーバーからツール一覧を受け取るので、サーバー側に1行足すだけで使えるようになった。関数の docstring が説明文、型ヒント（int）が引数の型としてモデルに渡っていることも一覧で確認できた。
