# スクリーンショットのチェックリスト

ファイルはこのフォルダーに配置してください。PNG を使用し、関係するウィンドウだけに切り抜き、token、email アドレス、モニター名、その他の個人データを削除してください。スクリーンショットに写る UI は英語のままです。

## 必須

| ファイル名 | 表示する内容 | 表示しない内容 |
| --- | --- | --- |
| `extension-connected-allowed.png` | 監視対象のタブでのブラウザ拡張機能のポップアップ。Account が Connected と表示されていること。This site がそのサイトについて Allowed と表示されていること。 | email、token、無関係なタブ |
| `dashboard-create-token.png` | https://kurokit.com/dashboard/mcp で、Create token ボタンが見えている状態。 | token そのもの |
| `connector-store-kurokit.png` | いずれかの AI アプリのコネクターまたは MCP マーケットプレイスにある KuroKit の掲載。 | アカウントの email、請求情報 |
| `connection-success.png` | 接続の追加後の AI チャットで、ユーザーのモニターが一覧表示されている様子。 | 機密性の高いモニター名や URL |

`connector-store-kurokit.png` は、KuroKit が現在公開ストアに掲載されていない場合は任意です。ストアの掲載を偽装したり編集したりしないでください。

## 任意

| ファイル名 | 表示する内容 |
| --- | --- |
| `wikipedia-target-url.png` | 返された `targetUrl` から開いた Wikipedia の Recent Changes。KuroKit 拡張機能のアイコンが見えている状態。 |
| `dashboard-monitor.png` | 最近の Last check 時刻があるダッシュボードのモニター。機密性の高いモニター名と URL は隠してください。 |
| `troubleshooting-allow-site.png` | `en.wikipedia.org` について Allow ボタンが表示されている拡張機能のパネル。 |

## 画像のルール

- 形式: PNG。
- 幅: 1200～1600 px で十分です。
- サイズ: 可能であれば各ファイルを約 500 KB 未満に抑えてください。
- クリック位置の説明に役立つ場合を除き、ブラウザの UI 部分は切り取ってください。
- ファイル名は小文字とハイフンを使用してください。
- 実際の Bearer token、email アドレス、パスワード、カード番号を絶対に含めないでください。

## 画像のコミット

通常の PNG に Git LFS は必要ありません。各ファイルは上記のサイズ目安に収めてください。

シークレットを含む画像をプッシュして、後から修正しないでください。ファイルを置き換えても、Git の履歴には残ります。

ドキュメントからは相対パスで画像を参照してください。`docs/` 内のページでは `../assets/extension-connected-allowed.png` を使用します。
