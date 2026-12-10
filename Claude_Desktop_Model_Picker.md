# APIM のモデル一覧で Claude Desktop のモデルピッカーを構成する

[Windows 版 Claude Desktop の接続手順](APIM_Entra_ID_KEY_Claude_Desktop.md) では、利用するモデルを端末ごとに手動で登録します。同じ一覧を複数の端末で使いたい場合は、Azure API Management（APIM）にある既存の Microsoft Foundry 用 API に、モデル一覧を返す操作を追加します。Claude Desktop が起動時にこの一覧を取得するため、別の API や Azure Functions は不要です。

## 1. APIM にモデル一覧の操作を追加する

Claude Desktop のゲートウェイ ベース URL は `https://<APIM_NAME>.azure-api.net/<API_URL_SUFFIX>/anthropic` です。`<APIM_NAME>` と `<API_URL_SUFFIX>` は接続手順で設定した値に置き換えます。ベース URL に `/v1` は含めません。

| 用途 | Foundry 用 API の操作 | 応答元 |
| --- | --- | --- |
| モデルの検出（追加） | `GET /anthropic/v1/models` | APIM が固定の JSON を返す。Foundry には転送しない |
| 選択したモデルでの推論（既存） | `POST /anthropic/v1/messages` | APIM が Foundry に転送する |

1. Azure portal で APIM の **［APIs］→ 既存の Foundry 用 API →［+ Add operation］** を開きます。表示名を `List models`、メソッドを `GET`、URL を `/anthropic/v1/models` にして保存します。
2. **［List models］操作**の［Inbound processing］でコード エディター（`</>`）を開き、次のポリシーを設定します。**［All operations］のポリシーは変更しません。**

```xml
<policies>
  <inbound>
    <base />
    <return-response>
      <set-status code="200" reason="OK" />
      <set-header name="Content-Type" exists-action="override">
        <value>application/json</value>
      </set-header>
      <set-body>{
  "data": [
    { "type": "model", "id": "claude-sonnet-5-5", "display_name": "Claude Sonnet 5.5",
      "created_at": "1970-01-01T00:00:00Z", "anthropic_family_tier": "sonnet" },
    { "type": "model", "id": "claude-opus-5-5", "display_name": "Claude Opus 5.5",
      "created_at": "1970-01-01T00:00:00Z", "anthropic_family_tier": "opus" },
    { "type": "model", "id": "claude-haiku-5-5", "display_name": "Claude Haiku 5.5",
      "created_at": "1970-01-01T00:00:00Z", "anthropic_family_tier": "haiku" }
  ],
  "has_more": false,
  "first_id": "claude-sonnet-5-5",
  "last_id": "claude-haiku-5-5"
}</set-body>
    </return-response>
  </inbound>
  <backend>
    <base />
  </backend>
  <outbound>
    <base />
  </outbound>
  <on-error>
    <base />
  </on-error>
</policies>
```

`<base />` を [`return-response`](https://learn.microsoft.com/azure/api-management/return-response-policy) より前に置くと、API 共通の Entra ID トークン検証を通った後にだけ一覧が返ります。API のサブスクリプション キーも引き続き必須です。

- **モデル ID**: 実際にデプロイしたモデルだけを `data` に含めます。Claude Desktop が Claude として識別できる ID を使い、Foundry のデプロイ名も同じ値にします。表示名ではなく、選択した `id` が推論要求の `model` として送られるためです。
- **順序と系統**: 先頭のモデル（この例では Sonnet）が既定です。追加・削除や並べ替えをした場合は、`first_id` と `last_id` を一覧の先頭と末尾に合わせます。`anthropic_family_tier` は、セッションが `sonnet` などの系統を指定したときに使うモデルを示します。

> [!NOTE]
> 保存時に `Some of the policy expressions may not have the correct parentheses or braces format` という警告が出ることがあります。`set-body` 内の JSON の `{ }` が[ポリシー式](https://learn.microsoft.com/azure/api-management/api-management-policy-expressions)と見なされるためです。この例の本文は式ではなく固定の JSON です。この警告だけであれば保存し、次の手順で実際の応答を確認します（[Microsoft Q&A の同様の事例](https://learn.microsoft.com/en-us/answers/questions/2081050/set-body-policy-gives-error-when-saving-when-body)）。

## 2. 認証付きで一覧を確認する

Claude Desktop を使う Windows ユーザーで Azure CLI にサインインし、PowerShell で次を実行します。接続手順で作成した[認証ヘルパー](APIM_Entra_ID_KEY_Claude_Desktop.md#2-認証ヘルパーを作成する)を使い、推論時と同じトークンとキーを送ります。`$base` は実際のゲートウェイ ベース URL に置き換えてください。

```powershell
$base = 'https://<APIM_NAME>.azure-api.net/<API_URL_SUFFIX>/anthropic'
$helper = Join-Path $env:USERPROFILE '.claude\claude-apim-helper.ps1'
$credential = powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File $helper |
    ConvertFrom-Json -ErrorAction Stop
if ($LASTEXITCODE -ne 0 -or -not $credential.token -or -not $credential.headers.'Ocp-Apim-Subscription-Key') {
    throw '認証ヘルパーでトークンとキーを取得できませんでした。'
}
$headers = @{
    Authorization = ('Bearer ' + $credential.token)
    'Ocp-Apim-Subscription-Key' = $credential.headers.'Ocp-Apim-Subscription-Key'
}
try {
    (Invoke-RestMethod -Method Get -Uri "$base/v1/models" -Headers $headers).data |
        Format-Table id, anthropic_family_tier
} finally {
    Remove-Variable credential, headers
}
```

この例では `sonnet`、`opus`、`haiku` に対応する 3 件のモデル ID が表示されます。ヘルパーの出力やヘッダーには資格情報が含まれるため、画面やログには表示しないでください。

## 3. Claude Desktop を自動検出に切り替える

1. ［サードパーティ推論の設定］→［接続］で **［モデル検出］をオン**にします。**［モデルリスト］は空**にしてください。手動で登録した項目が残っていると、検出結果よりそちらが優先されます。
2. ［モデルディスカバリーのテスト］で一覧を確認し、［変更を適用］を選んで保存・再起動します。[モデルピッカーの一覧](https://claude.com/docs/third-party/claude-desktop/models)は起動時に読み込まれます。
3. 3P モードで新しいチャットを開き、ピッカーに Sonnet 5.5（既定）、Opus 5.5、Haiku 5.5 が並ぶことを確認します。それぞれを選んで短いメッセージを送信し、一覧の取得だけでなく Foundry での推論も確認してください。

![［接続］でモデル検出をオンにした状態。検出先は /anthropic/v1/models で、右上に［モデルディスカバリーのテスト］がある](images/018.png)

### 1M コンテキストと自動圧縮

この例の [Sonnet 5.5、Opus 5.5、Haiku 5.5](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/claude-models) はいずれもコンテキスト **1M トークン**、最大出力 **128K トークン**です（2026 年 12 月時点）。Claude Desktop **2.19675.0 以降**では、これらの ID は通常のピッカー項目のまま 1M として扱われます。一覧に `supports_1m` を追加したり、［利用可能な場合は常に 1M を使用］をオンにしたりする必要はありません。以前のバージョンではゲートウェイ経由の通常の項目は 200K 扱いです。また、Haiku **4.5** のモデル自体の上限は 200K です。

Code セッションが 400K トークン付近で会話を自動圧縮するのは、モデルの上限とは別の動作です。1M まで使いたい場合だけ、各端末の Claude Code の管理設定でモデルごとの `modelSettings` に `"autoCompactWindow": 1000000` を指定します。管理設定を新規作成する場合は `"parentSettingsBehavior": "merge"` も指定します（[ゲートウェイでのコンテキストと圧縮](https://claude.com/docs/third-party/claude-desktop/gateway)、[Claude Code のモデル設定](https://code.claude.com/docs/en/model-config)）。

## トラブルシューティング

| 症状 | 確認箇所 |
| --- | --- |
| 一覧の取得が `401` / `403` になる | ヘルパーが有効なサブスクリプション キーと APIM 用のトークンを返しているか、トークンの対象・スコープ・`Claude.User` ロールが正しいかを[接続手順の切り分け](APIM_Entra_ID_KEY_Claude_Desktop.md#51-エラー別の確認箇所)に沿って確認します。 |
| `404` で一覧を取得できない | ゲートウェイ ベース URL の API URL suffix と、同じ API に `GET /anthropic/v1/models` があるかを確認します。 |
| ピッカーが空、または変更が反映されない | 手順 2 で返る `data` の ID が Claude として識別できるか確認し、［モデルリスト］を空にして再起動します。 |
| 一覧にはあるが、選んで送信すると失敗する | 固定の一覧はデプロイの存在を検証しません。選んだ `id` と Foundry のデプロイ名が一致し、既存の `POST /anthropic/v1/messages` でそのモデルを呼べるか確認します。 |
