# クイックスタート

このガイドでは、KuroKit を Claude、Cursor、ChatGPT/Codex、Grok/Grok Bot、またはその他の MCP 対応アプリに接続します。所要時間は約 10 分です。

MCP サーバーをダウンロードする必要はありません。KuroKit が `https://mcp.kurokit.com/mcp` でホストしています。

## 必要なもの

- KuroKit アカウント: https://kurokit.com/login
- MCP に対応した AI アプリ
- KuroKit ブラウザ拡張機能（Chrome または Edge）。Web ページを監視する場合のみ必要です。

RSS と公式 API の監視には拡張機能は必要ありません。

## 1. アカウントを作成する

https://kurokit.com/login でサインアップし、サインインしたままにしてください。

無料プランは期限がありません。現在のプラン上限は https://kurokit.com/pricing を参照してください。

## 2. 拡張機能と token を用意する

### ブラウザ拡張機能（Chrome または Edge）

RSS または公式 API の監視だけを行う場合は、この手順を飛ばしてください。

1. KuroKit ブラウザ拡張機能をインストールします:
   - Chrome: https://chromewebstore.google.com/detail/kurokit-webpage-change-mo/fndfgkdjhbaoiadepfhgmhbgfjgfpiao
   - Edge: https://microsoftedge.microsoft.com/addons/detail/kurokit-webpage-change-/oiohkchggekefhcdamceinpmabpfiifk
2. 拡張機能を開き、Connect をクリックします。
3. KuroKit にサインインし、拡張機能を承認します。
4. 拡張機能のポップアップに Connected と表示されます。

拡張機能が KuroKit のために Web ページを開きます。MCP 自体はユーザーのブラウザセッションを使用できません。

### token

1. https://kurokit.com/dashboard/mcp を開きます。
2. **Create token** をクリックします。
3. token をコピーします。

token は AI アプリの MCP 設定に貼り付け、チャットには貼り付けないでください。アプリが OAuth を使用してサインインページを開く場合、token は不要なことがあります。

## 3. KuroKit を AI アプリに追加する

### アプリのコネクターストアに KuroKit がある場合

1. アプリのコネクターまたは MCP マーケットプレイスを開きます。
2. KuroKit を検索します。
3. 追加して、サインインを完了します。

利用できる場合は、この方法を優先してください。

### KuroKit が掲載されていない場合

カスタムのリモート MCP サーバーを追加します:

- URL: `https://mcp.kurokit.com/mcp`
- ヘッダー: `Authorization: Bearer <your token>`

アプリによっては、これを「Add custom」「Add remote server」「Manual configuration」と呼びます。アプリが設定ファイルを要求する場合は、[examples](../examples/) の JSON または YAML のサンプルを使用してください。

Grok と Grok Bot はカスタムのリモート MCP サーバーを受け付けます。詳しくは [Grok / Grok Bot](connect-grok-bot.md) を参照してください。Meta Muse は、チャットで「connect this mcp server: https://mcp.kurokit.com/mcp」と指示するだけで接続できます。OpenAI dots はプラグインを使用し、KuroKit はまだ掲載されていません。[クライアント対応表](client-support.md) を確認してください。

`https://kurokit.com/oauth/authorize` を単独で開かないでください。これは MCP アプリがアドレスバーに `?client_id=` を付けて開いたときだけ機能します。

## 4. 接続を確認する

アプリの MCP 接続を再読み込みするか、アプリを再起動します。新しいチャットを開いて次を貼り付けます:

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

アシスタントがモニターの一覧を出せば、接続は機能しています。一覧が空でも問題ありません。

認証エラーが表示される場合は、新しい token を作成してアプリの設定に貼り付けてください。チャットには貼り付けないでください。

## 5. Wikipedia テストを実行する

これにより、AI アプリ → KuroKit → ブラウザ拡張機能 → Web ページという経路全体を確認できます。

1. アシスタントに `https://en.wikipedia.org/wiki/Special:RecentChanges` のモニターを作成してもらいます。
2. 返された `targetUrl` をブラウザで開きます。
3. その Wikipedia のタブで KuroKit のアイコンをクリックします。
4. パネルに **Allow en.wikipedia.org** と表示されたら、クリックします。This site が **Allowed** になっている必要があります。
5. ブラウザを開いたまま 5～10 分待ちます。
6. アシスタントに変更を再度確認してもらいます。

最初のチェックではスナップショットを保存します。2 回目のチェックで変更が見つかります。

## 6. 自分のページを監視する

アシスタントに、自分のページ、フィード、または API のモニターを作成してもらいます。何を変更とみなすかを明確に伝えてください。

例:

```text
Watch this page: https://example.com/pricing
Tell me when the monthly price changes.
Create a KuroKit webpage monitor.
I will allow this site in the browser extension and keep the browser open.
```

アシスタントがページの適切な部分を特定できない場合は、`requestSelectorPick` を呼び出してもらい、KuroKit 拡張機能がインストールされ Connected の状態のブラウザで返された選択リンクを開き、サイトを許可して監視領域をクリックします。その後、アシスタントに `getSelectorPickResult` を呼び出してもらってください。KuroKit ダッシュボードのクリック選択ツールもフォールバックとして利用できます。

## 7. 変更をワークフローに送る（任意）

n8n、Make、Zapier、または自前のサービスを使用している場合は、モニターを編集し、**Webhook** をオンにして、ワークフローの公開 HTTPS URL を貼り付けます。KuroKit は署名付き JSON を POST し、配信に失敗した場合は再試行します。詳しくは [Webhook とワークフロー自動化](webhooks.md) を参照してください。

MCP の `getEvents` はプルのみで、チャネルの選択は不要です。

## 次のステップ

- [任意の MCP クライアントに接続する](connect-any-client.md)
- [Webhook とワークフロー自動化](webhooks.md)
- [クライアント対応表](client-support.md)
- [トラブルシューティング](troubleshooting.md)
- [FAQ](faq.md)
- 公式ガイド: https://kurokit.com/docs/mcp
