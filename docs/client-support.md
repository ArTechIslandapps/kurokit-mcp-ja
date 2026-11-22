# クライアント対応

最終確認日: 2026-10-21。

KuroKit は 1 つのホスト型リモート MCP エンドポイントを公開しています。いくつかの AI アプリはこれを直接追加できます。アプリによっては、独自のレビュー済みコネクターまたはプラグインディレクトリを通じてのみ MCP を公開しています。

| クライアント | MCP の利用方法 | KuroKit の状況 | ガイド |
| --- | --- | --- | --- |
| Claude | コネクターディレクトリまたはカスタムのリモート MCP | 直接セットアップを使用 | [Claude](connect-claude.md) |
| Cursor | MCP マーケットプレイスまたはカスタムのリモート MCP | 直接セットアップを使用 | [Cursor](connect-cursor.md) |
| ChatGPT / Codex | 利用可能な場合はコネクターまたはカスタムのリモート MCP | 直接セットアップを使用 | [ChatGPT / Codex](connect-chatgpt.md) |
| Grok / Grok Bot | カスタムのリモート MCP コネクター | Grok と Grok Bot でサポート。KuroKit は Grok のカタログにないため、カスタムサーバーとして追加 | [Grok / Grok Bot](connect-grok-bot.md) |
| Meta Muse | Muse Connector Platform 経由の MCP コネクター、またはチャットで「connect this mcp server: <URL>」と直接指示 | 直接 MCP URL で接続可能（実測済み） | 下記の Muse に関する注記を参照 |
| OpenAI dots | ChatGPT アカウントにインストールされるプラグイン。プラグインは MCP サーバーを含められる | KuroKit は公開済みのプラグインではなく、dots にはカスタム MCP URL の手順が公開されていない | 下記の dots に関する注記を参照 |
| その他の MCP クライアント | カスタムのリモート MCP | エンドポイントと OAuth または token を使用 | [任意の MCP クライアント](connect-any-client.md) |

## Meta Muse

Meta Muse は、チャットで「connect this mcp server: https://mcp.kurokit.com/mcp」と指示するだけで接続できます（実測済み）。追加のセットアップは不要です。

Muse Connector Platform のディレクトリは、**Settings > Connectors** で KuroKit を発見できるようにするための別経路であり、直接接続には不要です。KuroKit の token を Muse のチャットに貼り付けないでください。

出典:

- https://platform.muse.ai/docs
- https://www.meta.com/help/artificial-intelligence/1687253048996149/

## OpenAI dots

OpenAI dots は、ChatGPT アカウントにインストールして有効化した対応プラグインを使用します。OpenAI のプラグインのドキュメントでは、プラグインに MCP サーバーを含められますが、dots のドキュメントにはカスタム MCP URL を直接設定する項目は公開されていません。

現時点で KuroKit は公開済みの ChatGPT プラグインではないため、dots 向けの直接セットアップとして案内できる方法はありません。カスタム MCP コネクターで ChatGPT/Codex を使用するか、上記の表にある別のクライアントを使用してください。KuroKit がプラグインとして利用可能になった場合は、使用するアカウントに対して有効化し、その dot で使うようにしてください。

出典:

- https://learn.chatgpt.com/docs/dots
- https://developers.openai.com/plugins/concepts/mcp-server

## 確認に関する注記

「MCP に対応」は、KuroKit がそのアプリのディレクトリに掲載されていることを意味しません。ディレクトリへの掲載には、別途申請とレビューが必要です。上記の状況は文書化されたサポートを示すものであり、KuroKit の掲載がテスト済みであることを示すものではありません。
