# FAQ

## KuroKit とは何ですか？

KuroKit は Web ページ、RSS フィード、公式 API を監視し、設定したルールに合う変更があったときに AI アシスタントへ知らせます。ダッシュボードから email 通知や Telegram 通知を受け取ることもできます。

## コードを書く必要はありますか？

いいえ。監視したい内容を自然な言葉で説明するだけです。アシスタントがモニターを作成できますし、ダッシュボードを使うこともできます。

## MCP サーバーをダウンロードする必要はありますか？

いいえ。KuroKit が `https://mcp.kurokit.com/mcp` でホストしています。

## どの AI アプリを接続できますか？

Claude、Cursor、ChatGPT/Codex、Grok/Grok Bot、Meta Muse は直接 MCP で設定できます（Meta Muse はチャットで「connect this mcp server: https://mcp.kurokit.com/mcp」と指示）。OpenAI dots はプラグインを使用し、KuroKit はまだ掲載されていません。[クライアント対応表](client-support.md) を参照してください。

## ブラウザ拡張機能は必要ですか？

Web ページの監視にのみ必要です。RSS と公式 API の監視には必要ありません。

KuroKit のために Web ページを開くのが拡張機能です。すでにサインインしているブラウザセッションを KuroKit が利用できるようにもします。

## 無料プランに期限はありますか？

いいえ。無料プランの上限はライブ値です。https://kurokit.com/pricing または listPlans/getAccount で確認してください。

## ログインが必要なページを監視できますか？

はい。ブラウザ拡張機能（Chrome または Edge）がインストールされ、サイトが許可され、すでにサインインしていれば可能です。KuroKit はユーザーのブラウザセッションを使用します。AI アプリがパスワードや cookie を受け取ることはありません。

## JavaScript を多用するページを監視できますか？

はい。そのページがブラウザで開かれている場合に可能です。ブラウザは起動したままにしてください。

## token はどこで取得しますか？

https://kurokit.com/dashboard/mcp を開き、**Create token** をクリックします。token は AI アプリの MCP 設定に貼り付け、チャットには貼り付けないでください。

## `https://kurokit.com/oauth/authorize` が単独で機能しないのはなぜですか？

そのページには、MCP アプリが付加する `?client_id=` の値が必要です。手動で開いても接続できません。代わりにアプリのコネクターストアを使うか、カスタムのリモートサーバーを追加してください。

## 変更を n8n、Make、Zapier に送れますか？

はい。モニターを編集し、**Webhook** をオンにして、ワークフローの公開 HTTPS URL を貼り付けます。モニターを保存したら、署名シークレットをワークフローにコピーしてください。KuroKit は署名付き JSON を POST し、配信に失敗した場合は再試行します。詳しくは [Webhook とワークフロー自動化](webhooks.md) を参照してください。

MCP の `getEvents` はプルのみで、チャネルの選択は不要です。

## モニターはどこで確認できますか？

https://kurokit.com/dashboard を開いてください。アシスタントに `listMonitors` を呼び出してもらうこともできます。

## ページのレイアウトが変わった場合はどうなりますか？

KuroKit はモニターのルールで検証したうえで、一意に一致した監視領域を再定位しようと試みることがあります。同じ候補が連続 2 回のチェックで確認された場合のみ新しい selector を採用し、採用時は baseline をサイレントに再作成し、コンテンツ通知を送らない「自動修復」イベントを記録します。検証に失敗するか候補が曖昧な場合は通常の selector failed フローに戻り、監視領域の再選択を求めます。`visual://` selector は自動修復されません。

## KuroKit はパスワードや cookie をサーバーへ送信しますか？

Web ページのチェックでは送信しません。拡張機能はブラウザ既存の session を使用し、サイトのパスワードや session cookie を KuroKit へ送りません。監視対象領域の HTML/テキストとチェック用 metadata は KuroKit へ送信します。RSS、official API、custom JSON（`user_api`）は KuroKit サーバーが取得します。`user_api` のリクエスト資格情報はサーバー側の service-role 専用テーブルに保存されます（at-rest のカラム暗号化は未適用）。AI フィルタを有効にするか手動ブリーフを生成すると、関連する変更テキスト/diff と条件が KuroKit 設定の AI プロバイダーへ送信されます。数値チェックと同義語 AI をオフにしたキーワードチェックは LLM を呼びません。

## サポートはどこで受けられますか？

- セットアップガイド: https://kurokit.com/docs/mcp
- トラブルシューティング: [トラブルシューティング](troubleshooting.md)
- FAQ: https://kurokit.com/docs/faq
- Email: support@kurokit.com
