# セキュリティ

## 脆弱性の報告

セキュリティ問題について公開の issue を作成しないでください。support@kurokit.com まで次の内容をメールでお送りください:

- 簡単な説明
- 再現手順
- 影響を受ける URL またはクライアント
- token と個人データを削除した関連ログ

できるだけ早く返信します。

## token とシークレット

KuroKit MCP は Bearer token を使用します。パスワードと同じように扱ってください。

- 実際の token をこのリポジトリにコミットしないでください。
- token を AI チャットに貼り付けないでください。
- token の作成と失効は https://kurokit.com/dashboard/mcp で行います。
- サンプルではプレースホルダー `PASTE_TOKEN_FROM_DASHBOARD_MCP` を使用してください。

## データフローと資格情報

- Web ページ（`css_scrape`）のチェックは、拡張機能によってユーザーのブラウザ内で実行され、ブラウザ既存の session を使用します。パスワードとサイトの session cookie はブラウザ内に留まり、KuroKit には送信されません。拡張機能は監視対象領域の HTML/テキストとチェック用 metadata（ソース URL、hash、signature、診断情報、デバイス情報）を KuroKit に送信します。
- ページチェックにはブラウザの起動、拡張機能の接続、サイトの Allow が必要です。ブラウザが閉じている/スリープ中、または権限が取り消された場合、ページチェックは停止します。KuroKit がページソースを黙ってサーバー取得へ切り替えることはありません。再度開いて拡張機能が Connected、サイトが Allowed の状態になると、次の成功したチェックは現在のページを最後に保存された baseline と比較し、それまでの正味の変更を報告します。停止中の途中の変更は再構成されません。RSS、official API、`user_api` はサーバー取得で影響を受けません。
- RSS、official API、custom JSON（`user_api`）は KuroKit のサーバーが取得します。`user_api` は認証情報をチャットや MCP 経由で渡せないため Dashboard のみで設定します。リクエスト資格情報はサーバー側の `watched_source_api_keys` に保存されます（service-role 専用で authenticated RLS/PostgREST からはアクセス不可、at-rest カラム暗号化は未適用）。
- AI の意味/トピックフィルタ、キーワード同義語 AI（リテラル一致がない場合のみ使用）、手動 watchlist ブリーフ、スケジュール watchlist digest ブリーフは、関連する変更テキスト/diff と条件を KuroKit が設定した AI プロバイダーへ送信します。数値チェックと同義語 AI をオフにしたキーワードチェックは LLM を呼びません。MCP token はフルアクセス（`mcp`／`mcp:write`）または読み取り専用（`mcp:read`）です。読み取り専用 token はアカウント全体に適用され、書き込みツールを構造化エラー `read_only_token` で拒否し、単一の watchlist や通知グループに限定できません。scope claim のない旧 token はフルアクセスのままです。MCP token は bearer 資格情報でありパスワード同様に扱ってください。
- KuroKit はイベント、diff、hash、サニタイズ済み baseline/状態サマリー、ソース設定（選択時の textAnchor を含む）、metadata を保存し、ページ全体の HTML アーカイブやスクリーンショット画像は保存しません。変更履歴はイベントベースで、`getHistoricalDiff` は 1 つの monitor について最大約 180 日分を返します。変化のないすべてのチェック行や、イベント単位の AI 要約・0–100 の重要度スコアは保存しません。

## 支払い

支払いの承認は KuroKit または Stripe のページでのみ行ってください。AI チャットでカード番号を送らないでください。
