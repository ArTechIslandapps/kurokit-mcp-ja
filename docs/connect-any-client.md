# 任意の MCP クライアントに接続する

使用しているアプリが Claude、Cursor、ChatGPT/Codex、Grok/Grok Bot、Meta Muse ではない場合、または KuroKit がアプリのコネクターストアにない場合は、このページを使用してください。Meta Muse は、チャットで「connect this mcp server: https://mcp.kurokit.com/mcp」と指示するだけで接続できます。OpenAI dots については、まず [クライアント対応表](client-support.md) を確認してください。dots はインストール済みのプラグインを使用し、カスタム MCP URL がありません。

## 1. まずアプリのストアを確認する

アプリのコネクターまたは MCP マーケットプレイスを開き、KuroKit を検索します。見つかった場合は、そこで追加してサインインを完了してください。通常はこれが最も簡単な方法です。

## 2. カスタムのリモートサーバーを追加する

KuroKit が掲載されていない場合は、リモート MCP サーバーを追加します:

| 項目 | 値 |
| --- | --- |
| 名前 | KuroKit |
| URL | `https://mcp.kurokit.com/mcp` |
| ヘッダー | `Authorization: Bearer <your token>` |

token は https://kurokit.com/dashboard/mcp で作成します。

アプリによっては、フォームではなく JSON または YAML の設定ファイルを使用します。[examples](../examples/) を参照してください。

## 3. テストする

アプリの MCP 接続を再読み込みするか、アプリを再起動します。新しいチャットを開いて次のように依頼します:

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

アシスタントがモニターの一覧を出せば、接続は機能しています。

## 認証に関する注記

- アプリが OAuth に対応し、アドレスバーに `?client_id=` を含むサインインページを開いた場合は、そこで承認します。token が不要なこともあります。
- アプリが token を求める場合は、アプリの MCP 設定に貼り付けます。チャットには貼り付けないでください。
- `https://kurokit.com/oauth/authorize` を単独で開かないでください。MCP アプリが付加する `?client_id=` の値がないと何も機能しません。
- アプリに「not in the MCP catalog」と表示された場合は、「Add custom」または「manual remote server」を選択します。

## 次のステップ

- [クイックスタート](quickstart.md)
- [クライアント対応表](client-support.md)
- [Grok / Grok Bot](connect-grok-bot.md)
- [トラブルシューティング](troubleshooting.md)
- [設定例](../examples/)
