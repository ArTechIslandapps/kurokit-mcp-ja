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

はい。ブラウザ拡張機能（Chrome または Edge）がインストールされ、サイトが許可され、すでにサインインしていれば可能です。KuroKit はユーザーのブラウザセッションを使用します。AI アプリがパスワードや cookie を受け取ることはありません。KuroKit はログイン、MFA、CAPTCHA、ペイウォール、bot 対策を回避しません。session が切れた場合や CAPTCHA／チャレンジが表示された場合は、ページを開いて再ログインまたはチャレンジを完了し、Check now を実行してください。

## JavaScript を多用するページを監視できますか？

はい。そのページがブラウザで開かれている場合に可能です。ブラウザは起動したままにしてください。

## ブラウザを閉じた場合やコンピューターがスリープした場合はどうなりますか？

ブラウザが閉じている／スリープ中、またはサイト権限が取り消されると、Web ページ（`css_scrape`）のチェックは停止します。KuroKit が黙ってサーバー取得に切り替えることはありません。ブラウザを再度開き、拡張機能が Connected、サイトが Allowed の状態になると、次の成功したチェックは現在のページを最後に保存された baseline と比較し、それまでの正味の変更を報告します。停止中の途中の変更は再構成されないため、変更後に元へ戻ったページでは通知されません。RSS と公式 API の監視はサーバー取得で、ブラウザなしでも継続します。再開後すぐ確認するには Check now を実行してください。

## token はどこで取得しますか？

https://kurokit.com/dashboard/mcp を開き、**Create token** または **Create read-only token** をクリックします。読み取り専用 token（scope `mcp:read`）はアカウント全体に適用され、`listMonitors`、`getEvents`、`getMonitorLogs`、`testMonitorConfig` などの読み取りツールをアカウント内の monitors、events、watchlist digests に対して呼べますが、作成、編集、即時チェック、一括操作、予約、削除はできません。単一の watchlist や通知グループに限定できず、書き込みツールはクォータ消費前に `read_only_token` を返します。token は AI アプリの MCP 設定に貼り付け、チャットには貼り付けないでください。scope claim のない旧 token はフルアクセスのままです。

## MCP は KuroKit だけのものですか？

いいえ。Visualping、Distill.io、ChangeTower、PageCrawl.io、Wachete、changedetection.io も MCP または AI/API 連携を公開しています。各社の現在のプランと範囲を確認してください。KuroKit の重点はカスタム変更モニターの作成・管理と構造化イベントの取得であり、MCP の独占ではありません。

## MCP には prompts と resources がありますか？

はい。サーバーは標準の MCP prompts/resources メソッドで静的な読み取り専用 prompts（company_watchlist、sec_filings、industry_announcements、watchlist_digest_schedule、on_demand_watchlist_summary、monitor_health_triage、rank_list_position、color_state_watch）と resources（kurokit://docs/overview、kurokit://docs/quickstart、kurokit://docs/agent-playbook、kurokit://docs/tool-reference、kurokit://docs/security）を公開しています。ワークフローと安全のガイダンスのみを提供し、アカウントデータを含まず、監視や設定を変更しません。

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

Web ページのチェックでは送信しません。拡張機能はブラウザ既存の session を使用し、サイトのパスワードや session cookie を KuroKit へ送りません。監視対象領域の HTML/テキストとチェック用 metadata は KuroKit へ送信します。RSS、official API、custom JSON（`user_api`）は KuroKit サーバーが取得します。`user_api` は Dashboard のみで設定し、リクエスト資格情報はサーバー側の service-role 専用テーブルに保存されます（at-rest のカラム暗号化は未適用）。AI フィルタ／同義語 AI を有効にするか、手動ブリーフまたはスケジュール watchlist digest ブリーフを生成すると、関連する変更テキスト/diff と条件が KuroKit 設定の AI プロバイダーへ送信されます。数値チェックと同義語 AI をオフにしたキーワードチェックは LLM を呼びません。

## アシスタントは monitor を即時チェックしたり logs を読めますか？

はい。`checkNow` は Dashboard の Check now と同じ即時チェック経路を使います（Web ページは拡張機能キュー、サーバー取得ソースは即時取得）。`getMonitorLogs` は monitor の health、期間 usage、最近の monitor_logs と件数を返します。KuroKit は変化のない全チェックを保存しません。`triageEvents` は seen／flagged／hidden を設定し、既定のイベント取得では hidden を除外します（`includeHidden=true` で含む）。

## watchlist レポートを予約できますか？

はい、オプトインです。`scheduleWatchlistDigest` が 1 つの watchlist に日次／週次 UTC の Email/Telegram ダイジェストを設定し、cron が前回送信（または前回レビュー／7 日）以降のイベントからブリーフを生成します。履歴は `listWatchlistDigests` が返します。イベント単位のトピック通知、通知グループ、webhook 配信ではなく、Dashboard の手動ブリーフは別操作です。

## MCP でカラーモニターや custom JSON を使えますか？

カラー／状態モードは Web ページ（`css_scrape`）の monitor で selector と `pickMode: "color"` または `visual://` box を使う形で MCP から利用できます（`visual://` 座標は Dashboard picker が最も簡単）。Custom JSON（`user_api`）は認証情報をチャットや MCP 経由で渡せないため Dashboard のみです。CSV export も Dashboard のみで、agent は `getEvents`／`getHistoricalDiff` から自分で整形します。

## KuroKit は変更履歴を保存しますか？

はい、イベント履歴として保存します。`getHistoricalDiff` は 1 つの monitor について最大約 180 日分の構造化履歴を返します（既定は 180 日前以降）。KuroKit は変更イベント、diff、hash、サニタイズ済み baseline／状態サマリー、metadata を保存しますが、変化のないすべてのチェック行は保存しません。そのため履歴はイベントベースで、完全なチェックごとの時系列ではありません。すべてのチェック値、ページ全体のスナップショット、長期の法的保持が必要な場合は、専用のログ、視覚 diff、アーカイブツールを使用してください。

## KuroKit には AI 要約や重要度スコアがありますか？

イベント単位の内蔵 AI 要約や 0–100 の重要度スコアはありません。`topic_ai` は変更がトピック説明に一致するかどうか、信頼度、1 行の一致理由を返します。Dashboard の手動 watchlist ブリーフとオプトインのスケジュール watchlist digest レポートは、設定済みの AI プロバイダーで 1 つの watchlist のイベントを要約します（AI が利用不可またはクォータ超過の場合は決定論的フォールバック）。接続した AI agent は `getEvents` や `getHistoricalDiff` から独自モデルでイベントを要約・分類できます。KuroKit はその結果を書き戻しません。

## KuroKit をセルフホストできますか？

いいえ。KuroKit はホスト型サービスです。Web アプリと MCP サーバーは KuroKit が運用し、ブラウザ拡張機能がそれらに接続します。セルフホスト版の KuroKit 配布や地域別データレジデンシーオプションは現在ありません。セルフホストやデータレジデンシーが必須要件なら、changedetection.io などのセルフホスト型監視ツールや独自スタックを選んでください。MCP と構造化イベントを備えたホスト型監視が必要なら KuroKit が適しています。

## サポートはどこで受けられますか？

- セットアップガイド: https://kurokit.com/docs/mcp
- トラブルシューティング: [トラブルシューティング](troubleshooting.md)
- FAQ: https://kurokit.com/docs/faq
- Email: support@kurokit.com
