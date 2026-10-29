# Webhook とワークフロー自動化

KuroKit から n8n、Make、Zapier、または自前のサービスへ変更をプッシュしたい場合は webhook を使用します。

これは MCP とは異なります。`getEvents` はプルです。AI アプリが KuroKit にイベントを問い合わせます。webhook はプッシュです。モニターがマッチしたときに、KuroKit が HTTP の `POST` を指定した URL へ送信します。

同じモニターで両方を使用できます。

## プルとプッシュのどちらを使うか

| 方法 | 方向 | 向いている用途 |
| --- | --- | --- |
| MCP の `getEvents` | プル | 依頼されたときやスケジュールに従って変更を確認する AI アシスタント。モニターごとのチャネルは不要です。 |
| webhook | プッシュ | 即座に反応すべき n8n、Make、Zapier、または自前のバックエンド。 |
| Email / Telegram | プッシュ | 受信トレイやチャットで通知を受け取りたい人。 |

MCP にはモニターのマッチをリアルタイムに流すストリームはなく、`registerTrigger` ツールもありません。増分で読み取るには、`since=` を付けて `getEvents` をポーリングしてください。

## 始める前に

必要なもの:

- KuroKit アカウントとモニター。
- 公開された `https://` の受信 URL。
- 5 秒以内に `2xx` を返す受信側。

localhost とプライベートネットワークの URL は拒否されます。受信側はパブリックインターネットから到達できる必要があります。

## ダッシュボードで webhook を有効にする

1. モニターを開いて編集します。
2. **Notify me via** で **Webhook** をオンにします。
3. ワークフローの webhook ノードの URL を貼り付けます。
4. モニターを保存します。
5. 表示された署名シークレットをコピーします。表示されるのは 1 回だけです。
6. モニターからテスト通知を送信し、受信側に届くことを確認します。

テスト配信の JSON ボディには `"test": true` が含まれます。このフィールドを使って、テストを実際の変更として扱わないようにしてください。

後から URL を変更しても、署名シークレットは同じままです。webhook チャネルを削除すると配信は停止します。

## MCP で webhook モニターを作成する

AI エージェントがモニターを作成または更新する場合は、`notifyChannels` に `webhook` を追加し、`webhookUrl` を指定します:

```json
{
  "notifyChannels": ["webhook"],
  "webhookUrl": "https://your-receiver.example.com/kurokit"
}
```

書き込みのレスポンスには 1 回だけ有効な `webhookSecret` が含まれます。受信側の環境変数に保存してください。`listMonitors` は最後の webhook エラーを表示しますが、シークレットは決して表示しません。

## リクエストの形式

KuroKit は次を送信します:

```text
POST /your-path HTTP/1.1
Content-Type: application/json
X-KuroKit-Event: monitor.change
X-KuroKit-Signature: t=1760000000,v1=<hex hmac>
```

ボディの例:

```json
{
  "schema_version": 2,
  "monitor_id": "11111111-1111-1111-1111-111111111111",
  "event_id": "22222222-2222-2222-2222-222222222222",
  "monitor_name": "Competitor pricing",
  "subject": "KuroKit: Competitor pricing",
  "body": "The watched text changed.",
  "target_url": "https://example.com/pricing",
  "diff_summary": "The watched text changed.",
  "judged_by": "rule",
  "added": ["Pro plan: $49"],
  "removed": ["Pro plan: $39"],
  "sent_at": "2026-10-21T12:00:00.000Z"
}
```

`event_id`、`monitor_name`、`target_url`、`diff_summary`、`added`、`removed` などのフィールドは、利用できない場合は省略されます。`test: true` はテスト配信にのみ含まれます。

ワークフローで重複を受信する可能性がある場合は、`event_id` を冪等キーとして使用してください。

## 署名を検証する

署名は、タイムスタンプ、リテラルのドット、生のリクエストボディに対する HMAC-SHA256 です:

```text
signature = HMAC-SHA256(secret, "<t>.<raw body>")
```

`X-KuroKit-Signature` ヘッダーには `t=<unix seconds>` と `v1=<hex digest>` が含まれます。JSON をパースする前に生のボディで検証し、リプレイを制限するために古いタイムスタンプを拒否してください。

Node.js の例:

```js
import crypto from "node:crypto";

function verifyKuroKitSignature(rawBody, header, secret, maxAgeSeconds = 300) {
  const parts = Object.fromEntries(
    header.split(",").map((part) => {
      const index = part.indexOf("=");
      return [part.slice(0, index), part.slice(index + 1)];
    })
  );

  const timestamp = Number(parts.t);
  const received = parts.v1;
  if (!Number.isFinite(timestamp) || !received) return false;
  if (Math.abs(Date.now() / 1000 - timestamp) > maxAgeSeconds) return false;

  const expected = crypto
    .createHmac("sha256", secret)
    .update(`${timestamp}.${rawBody}`)
    .digest("hex");

  const expectedBuffer = Buffer.from(expected, "hex");
  const receivedBuffer = Buffer.from(received, "hex");
  return (
    expectedBuffer.length === receivedBuffer.length &&
    crypto.timingSafeEqual(expectedBuffer, receivedBuffer)
  );
}
```

シークレットはサーバー側で保持してください。ブラウザ、公開されたワークフロー、AI チャットには入れないでください。

## n8n

1. **Webhook** ノードを追加します。
2. **HTTP Method** を `POST` に設定します。
3. **Respond** を `Immediately`、レスポンスコードを `200` に設定します。
4. **Production URL** をコピーします。テスト URL は、ワークフローがテストイベントを待ち受けている間だけ機能します。
5. 本番 URL を KuroKit モニターの **Webhook URL** 欄に貼り付けて保存します。
6. 署名シークレットを n8n の認証情報または環境変数にコピーします。
7. ワークフローを有効化します。
8. KuroKit のテスト通知を送信します。テストイベントで実際の処理を実行したくない場合は、`test: true` でフィルタリングまたは分岐してください。

使用中の n8n のバージョンに raw body のオプションがある場合は、署名を検証するときに有効にしてください。ない場合は、小さなプロキシで署名を検証するか、署名の検証を省略して webhook URL をシークレットとして保護してください。

`2xx` はすばやく返してください。ワークフローの処理に時間がかかる場合は、まず応答を返してから非同期で続行します。KuroKit は 5 秒でタイムアウトします。

## Make と Zapier

- **Make:** **Custom webhook** を追加し、そのアドレスをコピーして KuroKit に貼り付けます。
- **Zapier:** **Webhooks by Zapier -> Catch Hook** を使用し、URL をコピーして KuroKit に貼り付けます。

どちらも成功レスポンスをすぐに返す必要があります。ワークフローが再試行を受け取る可能性がある場合は、`event_id` で重複を排除してください。

## 再試行とエラー

- タイムアウト: 試行ごとに 5 秒。
- 再試行: 約 1 分後、5 分後、30 分後、さらに 30 分後。
- 上限: 最初の試行を含めて 5 回。
- それ以降、KuroKit はその配信の再試行を停止します。

モニターの編集ページには最後の webhook エラーが表示されます。MCP の `listMonitors` も `webhook.lastError` を返します。配信に失敗しても変更が失われたわけではありません。イベントログに残っており、`getEvents` で読み取れます。

## トラブルシューティング

**ワークフローに何も届かない**

- **Webhook** がオンになっていて、URL が保存されていることを確認します。
- n8n のテスト URL ではなく、本番 URL を使用します。
- n8n のワークフローを有効化します。
- 受信側が 5 秒以内に `2xx` を返すことを確認します。
- モニターが変更にマッチしていることを確認します。最初のチェックではスナップショットを作成するだけです。

**KuroKit が URL を拒否する**

URL は公開された `https://` である必要があります。localhost、プライベート IP、HTTPS 以外の URL は拒否されます。

**テストは届くが実際の変更が届かない**

- ワークフローが有効になっていることを確認します。
- モニターが実際にマッチしていることを確認します。
- `test: true` を必須にして、実際のイベントをすべて除外していないことを確認します。

**受信側で重複が発生する**

再試行と少なくとも 1 回の配信によって重複が発生する場合があります。`event_id` で重複を排除してください。

**AI エージェントに変更を読ませるだけでよい**

webhook は使用しないでください。モニターをプルのみのままにし、MCP の `getEvents` を `since=` 付きで呼び出します。

## 関連リンク

- [クイックスタート](quickstart.md)
- [トラブルシューティング](troubleshooting.md)
- [FAQ](faq.md)
- [エージェント向けサマリー](../llms.txt)
