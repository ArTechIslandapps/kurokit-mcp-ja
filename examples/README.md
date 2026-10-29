# サンプル

これらは **カスタムのリモート MCP サーバー** 用のフォールバック設定です。AI アプリのコネクターストアに KuroKit が表示される場合は、そちらの掲載を使用してください。

| ファイル | 使用する場面 |
| --- | --- |
| [mcp.json](mcp.json) | アプリが JSON を使用し、token を求める場合 |
| [mcp-oauth.json](mcp-oauth.json) | アプリが JSON を使用し、独自の OAuth サインインを開ける場合 |
| [hermes.yaml](hermes.yaml) | Hermes が YAML を使用し、token を求める場合 |
| [hermes-oauth.yaml](hermes-oauth.yaml) | Hermes が YAML を使用し、独自の OAuth サインインを開ける場合 |

## 保存する前に

1. https://kurokit.com/dashboard/mcp で token を作成します。
2. `PASTE_TOKEN_FROM_DASHBOARD_MCP` をその token に置き換えます。
3. ファイルにすでに他のサーバーがある場合は、`kurokit` のブロックだけを追加してください。ファイル全体を置き換えないでください。
4. MCP を再読み込みするか、アプリを再起動します。

実際の token は絶対にコミットしないでください。

## 接続を確認する

新しいチャットを開いて次のように依頼します:

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

アシスタントがモニターの一覧を出せば、接続は機能しています。

詳しいヘルプ: [クイックスタート](../docs/quickstart.md) と [トラブルシューティング](../docs/troubleshooting.md)。
