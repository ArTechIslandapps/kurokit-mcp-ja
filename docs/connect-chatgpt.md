# KuroKit を ChatGPT または Codex に接続する

ChatGPT と Codex のリモート MCP サポートは、プラン、地域、アプリのバージョンによって異なります。アプリにカスタムコネクターの項目がない場合は、別の MCP 対応クライアントまたは KuroKit ダッシュボードを使用してください。

公式の常に最新のガイド: https://kurokit.com/docs/mcp

## アプリのコネクターストアに KuroKit がある場合

1. アプリのコネクターまたは MCP マーケットプレイスを開きます。
2. KuroKit を検索します。
3. 追加して、サインインを完了します。

利用できる場合はこの方法を使用してください。token を貼り付ける必要はありません。

## アプリがカスタムコネクターに対応している場合

リモート MCP サーバーを追加します:

- URL: `https://mcp.kurokit.com/mcp`
- ヘッダー: `Authorization: Bearer <your token>`

token は https://kurokit.com/dashboard/mcp で作成します。アプリの MCP 設定に貼り付け、チャットには貼り付けないでください。

アプリが JSON 設定を求める場合は、[examples/mcp.json](../examples/mcp.json) を使用してプレースホルダーを置き換えてください。

## 接続を確認する

新しいチャットを開いて次のように依頼します:

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

アシスタントがモニターの一覧を出せば、接続は機能しています。

## カスタムコネクターが利用できない場合

https://kurokit.com のダッシュボードから KuroKit を使うこともできますし、Claude、Cursor、Grok/Grok Bot など別の MCP クライアントを接続することもできます。

OpenAI dots は ChatGPT のカスタム MCP 設定とは別のものです。dots はインストール済みのプラグインを使用し、KuroKit はまだ公開済みのプラグインではありません。[クライアント対応表](client-support.md) を参照してください。

## トラブルシューティング

- KuroKit のツールがない、または 401: 新しい token を作成し、MCP 設定に貼り付けます。
- 「Not in the MCP catalog」: カスタムまたは手動のリモートサーバーの項目を選択します。
- `https://kurokit.com/oauth/authorize` を単独で開かないでください。アプリがアドレスバーに `?client_id=` を付けて開いたときだけ機能します。
- 詳しいヘルプ: [トラブルシューティング](troubleshooting.md)。
