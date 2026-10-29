# KuroKit を Claude に接続する

メニュー名の正確な表記は、Claude のアプリやプランによって変わる場合があります。公式の常に最新のガイドは https://kurokit.com/docs/mcp です。

## Claude のコネクターディレクトリに KuroKit がある場合

1. Claude のコネクターまたは MCP 設定を開きます。
2. KuroKit を検索します。
3. 追加して、サインインを完了します。

利用できる場合はこの方法を使用してください。token を貼り付ける必要はありません。

## KuroKit が掲載されていない場合

KuroKit をカスタムのリモート MCP サーバーとして追加します:

- URL: `https://mcp.kurokit.com/mcp`
- ヘッダー: `Authorization: Bearer <your token>`

token は https://kurokit.com/dashboard/mcp で作成します。Claude の MCP 設定に貼り付け、チャットには貼り付けないでください。

Claude が JSON 設定ファイルを求める場合は、[examples/mcp.json](../examples/mcp.json) を使用してプレースホルダーを置き換えてください。

## 接続を確認する

新しいチャットを開いて次のように依頼します:

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

Claude がモニターの一覧を出せば、接続は機能しています。

## トラブルシューティング

- KuroKit のツールがない、または 401: 新しい token を作成し、MCP 設定に貼り付けます。
- 「Not in the MCP catalog」: カスタムまたは手動のリモートサーバーの項目を選択します。
- `https://kurokit.com/oauth/authorize` を単独で開かないでください。Claude がアドレスバーに `?client_id=` を付けて開いたときだけ機能します。
- 詳しいヘルプ: [トラブルシューティング](troubleshooting.md)。
