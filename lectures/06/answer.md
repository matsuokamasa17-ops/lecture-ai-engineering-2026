# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- STEP 4 の [tool call]: aws_aws___search_documentation({'topics': ['general', 'reference_documentation'], 'search_phrase': 'What is S3 Versioning Amazon Simple Storage Service'})
- 気づき・疑問：今回は、MCPサーバーをエージェントから利用する流れを確認した。
最初は、JSON形式の設定をターミナルに直接入力してしまい、bashのコマンドとして解釈されてエラーになった。JSONはコマンドではなく、`app/mcp_servers.json` に保存する設定ファイルであることを理解した。
`glossary`、`fetch`、`aws` の3種類を試すことで、MCPサーバーには、ローカルでコマンドを実行して起動するサーバーと、URLを指定して外部で動いているサーバーに接続する方法があることが分かった。
また、サーバー名とツール名を組み合わせて、例えば
`glossary_search_glossary`、
`fetch_fetch`、
`aws_aws___search_documentation`
のような名前でエージェントから見えることが分かった。

初学者のため、各ファイルの役割やGitの操作、JSONの編集方法が最初は分からず、Quriに確認しながら一つずつ進めた。エラーが出た場合も、表示内容から不足しているファイルや設定を確認して解決できることを学んだ。

疑問としては、MCPサーバーを追加したときに、モデルが複数のツールの中からどのツールを選ぶのか、また、似た機能のツールが複数ある場合にどのような基準で選択するのかを、今後さらに確認したい。

外部MCPサーバーを利用すると、検索内容やURLなどが外部に送信される可能性があるため、機密情報や個人情報を入力しないことが重要だと感じた。



## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：
  `app/mcp_server.py` に、既存の `get_lecture_summary` 関数をMCPツールとして公開する次の行を追加した。

```python
server.tool()(tools.get_lecture_summary)
```

  その後、次のコマンドでツール一覧を確認した。

```bash
uv run python -m app.mcp_agent --list-tools
```

  さらに、次の質問を実行して、追加したツールが呼び出されることを確認した。

```bash
uv run python -m app.mcp_agent --trace \
  "第2回では何を学びますか？"
```

- 結果：
  `glossary_get_lecture_summary` がツール一覧に表示された。

  また、実行時に次のツール呼び出しを確認できた。

```text
[tool call] glossary_get_lecture_summary({'lecture': 2})
```

  第2回の講義内容として、ファインチューニング、SFT、PEFT、LoRA、QLoRAなどの説明が返された。

  最後に、次のテストを実行した。

```bash
uv run pytest -q
```

  結果は次のとおりで、すべてのテストに成功した。

```text
21 passed in 5.11s
```

- 気づき・疑問：
  MCPサーバーにツールを追加する場合、既存の関数を作り直すのではなく、`server.tool()(関数名)` を追加することで、その関数をMCPツールとして公開できることが分かった。

  最初は、どのファイルを編集すればよいか、ツールをどこに追加すればよいか分からなかったため、Quriに確認しながら作業した。確認しながらでも、ツールの公開、一覧表示、実際の呼び出し、テストという手順を順番に実行することで、動作を確かめられた。

  疑問としては、ツールの説明文や引数の型を変更した場合、モデルのツール選択や呼び出し方がどの程度変わるのかを、今後試してみたい。また、引数が範囲外の場合に、MCPサーバーからモデルへどのようなエラーメッセージが返るのかも確認したい。