# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials、glossary_search_glossary
- STEP 2 の [tool call]：
  - [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - [tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3', 'topics': ['general']})
- 気づき・疑問：
  - 設定ファイルにMCPサーバーを追加するだけで、エージェント本体を変更せずに、利用可能なツールを1個から2個、7個へと増やすことができた。
  - STEP 4では、モデルが日本語の検索語から英語の検索語に変更し、自律的に再検索していた点が興味深かった。
  - STEP 2、3、4の入力トークン数は、それぞれ715、2,230、11,152であった。質問や取得データ、呼び出し回数も異なるため単純な比較はできないが、利用するツールの選定や取得する情報量の調整が、実行コストを抑えるうえで重要だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.pyに `server.tool()(tools.get_lecture_summary)` の1行を追加し、既存の関数をMCPツールとして公開した。
  - エージェント側のコードや接続設定を変更せず、「第2回では何を学びますか？」と質問した。
  - `uv run pytest -q` を実行した。
- 結果：
  - [tool call]   glossary_get_lecture_summary({'lecture': 2})
  - 追加したツールが正常に呼び出され、第2回のファインチューニングとLoRAに関する講義内容が回答された。
  - 入力5,942 tokens / 出力179 tokens / モデル応答2回
  - テスト結果：21 passed in 4.52s
- 気づき・疑問：
  - MCPを利用することで、エージェント側を変更することなく、サーバー側の変更だけで利用可能な機能を拡張できることを確認した。
  - 複数のエージェントから共通のツールを利用する場合にも、修正箇所を集約できるため、保守性の向上につながると考えた。
  - 利用可能なツールが増えた場合に、適切なツールの選択とトークン消費の抑制を両立するには、どのようなツール設計が有効なのか疑問に感じた。