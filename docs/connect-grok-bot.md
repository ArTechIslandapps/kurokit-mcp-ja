# KuroKit を Grok または Grok Bot に接続する

Grok と Grok Bot はどちらもカスタムのリモート MCP サーバーに対応しています。KuroKit は Grok のコネクターカタログにないため、カスタムサーバーとして追加します。

Grok Bot は Cursor のクラウドエージェントであり、grok.com の Grok とは別の製品です。セットアップ画面も異なります。

公式の常に最新の KuroKit ガイド: https://kurokit.com/docs/mcp

## grok.com の Grok

1. https://grok.com/connectors を開きます。
2. **New Connector**、次に **Custom** を選択します。
3. KuroKit の MCP URL を入力します:

   ```text
   https://mcp.kurokit.com/mcp
   ```

4. 認証の手順を完了します。Grok が KuroKit のサインインページを開く場合は OAuth を優先してください。Grok が token の入力欄だけを提供する場合は、https://kurokit.com/dashboard/mcp で token を作成し、チャットではなくその欄に貼り付けます。
5. Grok に `listMonitors` を呼び出してもらい、接続を確認します。

Grok は公開されて到達可能な HTTPS サーバーを必要とします。KuroKit のホスト型エンドポイントはこの要件を満たしています。

Grok の公式ドキュメント: https://docs.x.ai/grok/connectors

## Grok Bot

Grok Bot はカスタムのリモート MCP サーバーをプラグインとしてサポートしています。サーバーは公開 HTTPS で到達可能である必要があり、OAuth サインインにも対応しています。追加の手順は Grok Bot のバージョンによって変わる場合があります。

1. Grok Bot をインストールしてサインインします。Grok Bot を利用するには、対象となる有料の Cursor プランまたは関連付けられた SuperGrok サブスクリプションが必要です。
2. サイドバーで **Connect apps** を開きます。Grok Bot にカスタム MCP またはカスタムプラグインの項目がある場合は、それを選択します。
3. `https://mcp.kurokit.com/mcp` を入力します。
4. 求められた場合は KuroKit の OAuth サインインを完了します。アプリに別の認証情報の入力欄がある場合は、https://kurokit.com/dashboard/mcp の token を使用し、チャットには出さないでください。
5. Cursor のチームに所属している場合、管理者がチームのプラグインまたは MCP ポリシーでコネクターを許可する必要があるかもしれません。
6. Bot に `listMonitors` を呼び出してもらい、接続を確認します。

Grok Bot の一部のバージョンでは、チャットで Bot に依頼してカスタム MCP サーバーを追加します。使用中のバージョンにフォームがない場合は、KuroKit MCP サーバーを追加するよう依頼し、表示される手順に従ってください。localhost の URL は使用しないでください。Grok Bot はクラウドで動作します。

Grok Bot の公式ドキュメント:

- https://docs.x.ai/grok-bot
- https://docs.x.ai/grok-bot/team-bots
- https://cursor.com/help/grok-bot/connect-plugins

## 認証に関する注記

- OAuth が推奨される方法です。サインインページを開くのは MCP アプリである必要があります。`https://kurokit.com/oauth/authorize` を単独で開かないでください。
- OAuth が利用できず、アプリが token を求める場合は、https://kurokit.com/dashboard/mcp で作成します。アプリの設定に貼り付け、チャットには貼り付けないでください。
- Grok Bot のチーム管理者はコネクターを制限できます。KuroKit が管理者によって無効と表示される場合は、管理者に許可を依頼してください。

## 接続を確認する

新しいチャットを開いて次のように依頼します:

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

アシスタントがモニターの一覧を出せば、接続は機能しています。

## うまくいかない場合

- KuroKit のツールがない、または 401: OAuth で再接続するか、新しい token を作成してアプリの設定を更新します。
- 「Not in the catalog」: カスタムまたは手動のリモートサーバーの項目を選択します。
- Grok Bot が URL に到達できない: 公開 HTTPS であり、末尾が `/mcp` であることを確認します。
- 詳しいヘルプ: [トラブルシューティング](troubleshooting.md) と https://kurokit.com/docs/mcp。
