# KuroKit MCP

KuroKit は、Web ページ、RSS フィード、公式 API を監視します。何かが変わると、AI アシスタントに知らせます。

このリポジトリは、ホスト型 KuroKit MCP サーバーのセットアップガイドとサンプルをまとめた場所です。サーバーをダウンロードしたり実行したりする必要はありません。

- 公式セットアップガイド: https://kurokit.com/docs/mcp
- ダッシュボード: https://kurokit.com
- 料金: https://kurokit.com/pricing
- Chrome 拡張機能: https://chromewebstore.google.com/detail/kurokit-webpage-change-mo/fndfgkdjhbaoiadepfhgmhbgfjgfpiao
- Edge 拡張機能: https://microsoftedge.microsoft.com/addons/detail/kurokit-webpage-change-/oiohkchggekefhcdamceinpmabpfiifk
- MCP エンドポイント: https://mcp.kurokit.com/mcp

## クイックスタート

1. 無料の KuroKit アカウントを作成し、サインインしたままにします。
2. Web ページを監視する場合は、ブラウザ拡張機能（Chrome または Edge）をインストールします。RSS と公式 API の監視には必要ありません。
3. KuroKit を AI アプリに追加します。アプリのコネクターストアに KuroKit がある場合は、その掲載を使ってサインインします。ない場合は、カスタムのリモート MCP サーバーとして追加します。
4. アシスタントにモニターの一覧を出してもらいます。一覧が出れば、接続は機能しています。
5. 自分のページ、フィード、または API の監視を作成します。

Wikipedia テストを含む詳しい手順は https://kurokit.com/docs/mcp にあります。

## AI アプリを接続する

まずはストアの掲載を使ってください:

1. AI アプリのコネクターまたは MCP マーケットプレイスを開きます。
2. KuroKit を検索します。
3. 追加して、サインインを完了します。

KuroKit が掲載されていない場合は、カスタムのリモート MCP サーバーとして追加します:

- URL: `https://mcp.kurokit.com/mcp`
- 認証: `Authorization: Bearer <your KuroKit token>`

token は https://kurokit.com/dashboard/mcp で作成します。アプリの MCP 設定に貼り付け、チャットには貼り付けないでください。読み取り専用 token（scope `mcp:read`）も作成できます。読み取り専用 token はアカウント全体に適用され（単一の watchlist や通知グループに限定できません）、`listMonitors`、`getEvents`、`getMonitorLogs`、`testMonitorConfig` などの読み取りツールのみ呼べ、作成、編集、即時チェック、一括操作、予約、削除はできません。OAuth クライアントは `scope=mcp:read` を要求できます。scope claim のない旧 token はフルアクセスのままです。  MCP は KuroKit だけのものではありません。他の変更監視ツールも MCP や AI/API 連携を提供しています。監視モデル、対応ソース、構造化イベント出力を比較してください。静的で読み取り専用の MCP prompts と resources もワークフローの案内として利用できます。

ほとんどのアプリは token か OAuth サインインのどちらかが必要で、両方は不要です。アプリがアドレスバーに `?client_id=` を含むサインインページを開いた場合は、そこで承認してください。`https://kurokit.com/oauth/authorize` を単独で開かないでください。これは MCP アプリが開いたときだけ機能します。

クライアント別のメモ:

- [Claude](docs/connect-claude.md)
- [Cursor](docs/connect-cursor.md)
- [ChatGPT / Codex](docs/connect-chatgpt.md)
- [Grok / Grok Bot](docs/connect-grok-bot.md)
- [その他の MCP クライアント](docs/connect-any-client.md)

Meta Muse は、チャットで「connect this mcp server: https://mcp.kurokit.com/mcp」と指示するだけで接続できます（実測済み）。OpenAI dots はプラグインを使用し、カスタム MCP URL の手順が公開されていません（KuroKit は公開済みプラグインではありません）。[クライアント対応表](docs/client-support.md) を確認してください。

## 変更をワークフローに送る

n8n、Make、Zapier、または自前のサービスで即座に反応させたい場合は webhook を使用します。モニターを編集し、**Webhook** をオンにして、ワークフローの公開 HTTPS URL を貼り付けます。KuroKit は署名付き JSON を POST し、配信に失敗した場合は再試行します。詳しくは [Webhook とワークフロー自動化](docs/webhooks.md) を参照してください。

MCP の `getEvents` はプルのみで、チャネルの選択は不要です。

## 監視できるもの

- ブラウザ拡張機能（Chrome または Edge）を使った **Web ページの変更**。公開ページにも、すでにサインインしているページにも使えます。
- 拡張機能が不要な **RSS フィード**。
- 拡張機能が不要な **公式 API**。

無料プランは期限がありません。現在の上限は https://kurokit.com/pricing を参照してください。

### ページのレイアウトが変わった場合

KuroKit は高信頼の selector レスキューを試みることがあります。拡張機能が一意な選択時のテキストアンカー、または壊れやすい selector を緩和した候補を探し、有効な全モニターのルールで検証します。同じ候補が連続 2 回のチェックで確認された場合のみ受け入れ、新しい selector を保存して baseline をサイレントに再作成し、通知を送らない「自動修復」イベントを記録します。拒否または曖昧な候補は通常の selector failed フローに戻り、監視領域の再選択を求めます。`visual://` selector は自動修復されません。

### データフローとプライバシー

Web ページ（`css_scrape`）のチェックは、拡張機能によってユーザーのブラウザ内で実行され、ブラウザ既存の session を使用します。パスワードとサイトの session cookie はブラウザ内に留まり、KuroKit には送信されません。監視対象領域の HTML/テキストとチェック用 metadata は KuroKit に送信されます。RSS、official API、custom JSON は KuroKit のサーバーが取得します。custom JSON（`user_api`）は認証情報をチャットや MCP 経由で渡せないため Dashboard のみで設定し、資格情報はサーバー側の service-role 専用テーブルに保存されます（at-rest カラム暗号化は未適用）。ページチェックにはブラウザの起動、拡張機能の接続、サイトの Allow が必要で、KuroKit がページチェックを黙ってサーバー取得へ切り替えることはありません。ブラウザを再度開き、拡張機能が Connected でサイトが Allowed の状態になると、次の成功したチェックは現在のページを最後に保存された baseline と比較し、それまでの正味の変更を報告します。停止中の途中の変更は再構成されません。AI フィルタ、キーワード同義語 AI、手動ブリーフ、スケジュール watchlist digest ブリーフは関連する変更テキスト/diff と条件を KuroKit 設定の AI プロバイダーへ送信することがあります。CSV export は Dashboard のみで、agent は `getEvents`／`getHistoricalDiff` から自分で整形します。詳しくは [SECURITY.md](SECURITY.md) を参照してください。

Topic は、トピック watchlist と各ソース 1 つのモニターを作成するガイド付きの複数ソースフローです。関連する MCP ツールには `createTopic`、`getTopicSummary`、`listWatchlists`、`getEvents({ watchlistId })` があります。Topic はイベント単位のトピック通知や webhook digest を追加しません。スケジュール watchlist digest は別途オプトインの定期 Email/Telegram レポート（`scheduleWatchlistDigest`、履歴は `listWatchlistDigests`）で、通知グループではありません。

チェック、logs、イベント、レポート：`checkNow` は 1 つの monitor を即時チェックします。`getMonitorLogs` は health、usage、最近の logs と件数を返します（変化のない全チェックは保存しません）。`triageEvents` は seen／flagged／hidden を設定します。`batchMonitorAction`／`batchWatchlistAction` は最大 50 件の一括操作（watchlist 削除は `confirm:true`、monitors は残ります）。`updateMonitorSource` は css_scrape／rss／official_api の設定を変更し（source_type は変更不可、対象変更で baseline 再作成）、`testMonitorConfig` は公開ページ selector のみプレビューします（own-login／live_tab／`visual://` は `browser_required`）。`user_api` と CSV export は Dashboard のみです。

## サンプル

[examples](examples/) フォルダーには、フォールバック用のカスタムサーバー設定があります:

- [token を使う MCP JSON](examples/mcp.json)
- [OAuth のみを使う MCP JSON](examples/mcp-oauth.json)
- [token を使う Hermes YAML](examples/hermes.yaml)
- [OAuth を使う Hermes YAML](examples/hermes-oauth.yaml)

保存する前に `PASTE_TOKEN_FROM_DASHBOARD_MCP` を置き換えてください。実際の token は絶対にコミットしないでください。

## よくある問題

**アプリに KuroKit のツールがない、または 401 が返る。**
https://kurokit.com/dashboard/mcp で新しい token を作成し、アプリの設定に貼り付けて、アプリを再読み込みしてください。

**アプリに「not in the MCP catalog」と表示される。**
「Add custom」または「manual remote server」を選択し、小文字の `https://mcp.kurokit.com/mcp` を使用してください。

**モニターの Last check が空のまま。**
監視対象のページを開き、そのタブで KuroKit 拡張機能のアイコンをクリックし、This site が Allowed になっていることを確認してください。ブラウザは開いたままにする必要があります。ブラウザを閉じたりコンピューターがスリープしたりするとチェックは停止します。再度開いて拡張機能が Connected、サイトが Allowed の状態になると、次の成功したチェックは最後に保存された baseline と比較して正味の変更を報告します（途中のすべての変更は再構成されません）。RSS と公式 API のモニターはサーバー側で継続します。

**最初のチェックでイベントが表示されない。**
これは正常です。最初のチェックではスナップショットを保存します。2 回目のチェックで変更が見つかります。

**n8n、Make、Zapier に何も届かない。**
モニターの **Webhook** をオンにし、ワークフローの本番 HTTPS URL を使用し、ワークフローを有効化して、すばやく `2xx` を返すようにしてください。詳しくは [Webhook とワークフロー自動化](docs/webhooks.md) を参照してください。

その他のヘルプ: [トラブルシューティング](docs/troubleshooting.md) と https://kurokit.com/docs/faq。

## セキュリティ

- パスワード、token、カード番号を AI チャットに貼り付けないでください。
- token の作成と失効は https://kurokit.com/dashboard/mcp で行います。
- 支払いの承認は KuroKit または Stripe のページでのみ行ってください。
- データフロー/資格情報の詳細と脆弱性の報告については [SECURITY.md](SECURITY.md) を参照してください。

## ドキュメント

- [クイックスタート](docs/quickstart.md)
- [クライアント対応表](docs/client-support.md)
- [任意の MCP クライアントに接続する](docs/connect-any-client.md)
- [Webhook とワークフロー自動化](docs/webhooks.md)
- [トラブルシューティング](docs/troubleshooting.md)
- [FAQ](docs/faq.md)
- [スクリーンショットのチェックリスト](assets/README.md)
- [エージェント向けサマリー](llms.txt)

## ライセンス

ドキュメントと画像は [CC BY 4.0](LICENSE) の下でライセンスされています。JSON、YAML、その他のコード例は [MIT License](LICENSE-CODE) の下でライセンスされています。

## このリポジトリについて

これは非公開の KuroKit リポジトリから生成されたドキュメント専用のミラーです。MCP サーバー、Web アプリ、拡張機能のソースコードはここでは公開されていません。このリポジトリで直接行った変更は、次回の同期で上書きされる場合があります。
