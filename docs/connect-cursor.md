# KuroKit を Cursor に接続する

設定画面の正確な構成は、Cursor のバージョンによって変わる場合があります。公式の常に最新のガイドは https://kurokit.com/docs/mcp です。

## Cursor の MCP マーケットプレイスに KuroKit がある場合

1. Cursor の MCP 設定またはマーケットプレイスを開きます。
2. KuroKit を検索します。
3. 追加して、サインインを完了します。

利用できる場合はこの方法を使用してください。token を貼り付ける必要はありません。

## KuroKit が掲載されていない場合

Cursor の MCP 設定で、カスタムのリモート MCP サーバーを追加します:

- URL: `https://mcp.kurokit.com/mcp`
- ヘッダー: `Authorization: Bearer <your token>`

または、以下を MCP 設定ファイルに貼り付けます:

```json
{
  "mcpServers": {
    "kurokit": {
      "url": "https://mcp.kurokit.com/mcp",
      "headers": {
        "Authorization": "Bearer PASTE_TOKEN_FROM_DASHBOARD_MCP"
      }
    }
  }
}
```

token は https://kurokit.com/dashboard/mcp で作成します。保存する前に `PASTE_TOKEN_FROM_DASHBOARD_MCP` を置き換えてください。token はチャットに貼り付けないでください。

同じサンプルは [examples/mcp.json](../examples/mcp.json) にあります。

## 接続を確認する

新しいチャットを開いて次のように依頼します:

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

Cursor がモニターの一覧を出せば、接続は機能しています。

## トラブルシューティング

- KuroKit のツールがない、または 401: 新しい token を作成し、MCP 設定に貼り付けます。
- 設定にすでに他のサーバーがある場合は、`kurokit` のブロックだけを追加してください。ファイル全体を置き換えないでください。
- `https://kurokit.com/oauth/authorize` を単独で開かないでください。Cursor がアドレスバーに `?client_id=` を付けて開いたときだけ機能します。
- 詳しいヘルプ: [トラブルシューティング](troubleshooting.md)。
