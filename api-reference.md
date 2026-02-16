# x_search パラメータリファレンス

## REST API リクエスト例

### 基本検索

```bash
curl https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4-1-fast",
    "input": [
      {"role": "user", "content": "What are people saying about AI agents on X?"}
    ],
    "tools": [{"type": "x_search"}]
  }'
```

### ハンドル指定検索

```bash
curl https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4-1-fast",
    "input": [
      {"role": "user", "content": "最近の投稿をまとめて"}
    ],
    "tools": [{
      "type": "x_search",
      "allowed_x_handles": ["elonmusk", "sama"]
    }]
  }'
```

### 日付範囲指定

```bash
curl https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4-1-fast",
    "input": [
      {"role": "user", "content": "この期間のAI関連の主要な話題は？"}
    ],
    "tools": [{
      "type": "x_search",
      "from_date": "2025-06-01",
      "to_date": "2025-06-30"
    }]
  }'
```

### 画像・動画理解付き

```bash
curl https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4-1-fast",
    "input": [
      {"role": "user", "content": "xAIの最新製品画像を分析して"}
    ],
    "tools": [{
      "type": "x_search",
      "enable_image_understanding": true,
      "enable_video_understanding": true
    }]
  }'
```

### x_search + web_search 併用

```bash
curl https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4-1-fast",
    "input": [
      {"role": "user", "content": "最新のAI規制法案について、X上の議論とニュース記事の両方を調査して"}
    ],
    "tools": [
      {"type": "x_search"},
      {"type": "web_search"}
    ]
  }'
```

## x_search パラメータ一覧

| パラメータ | 型 | デフォルト | 制約 | 説明 |
|-----------|---|-----------|------|------|
| `type` | string | - | 必須: `"x_search"` | ツール種別 |
| `allowed_x_handles` | string[] | なし | 最大10件 | 指定ユーザーのみ |
| `excluded_x_handles` | string[] | なし | 最大10件 | 指定ユーザーを除外 |
| `from_date` | string | なし | ISO8601 `YYYY-MM-DD` | 検索開始日 |
| `to_date` | string | なし | ISO8601 `YYYY-MM-DD` | 検索終了日 |
| `enable_image_understanding` | boolean | false | - | 画像解析の有効化 |
| `enable_video_understanding` | boolean | false | - | 動画解析の有効化 |

## レスポンスの引用（Citations）

レスポンスにはXの投稿URLが引用として含まれる場合がある。`include: ["inline_citations"]` をリクエストに追加すると、テキスト内にマークダウン形式の引用が挿入される。

```json
{
  "model": "grok-4-1-fast",
  "input": [...],
  "tools": [{"type": "x_search"}],
  "include": ["inline_citations"]
}
```

## エラーハンドリング

| HTTP Status | 原因 | 対処 |
|------------|------|------|
| 401 | APIキー不正 | キーを再確認 |
| 429 | レート制限 | リトライ（バックオフ） |
| 500 | サーバーエラー | 時間をおいて再試行 |
| タイムアウト | 検索が長い | timeout を延長（120s+推奨） |

## 会話履歴の保持

Responses APIはデフォルトで会話をサーバーに保存する（30日間）。不要な場合は `store: false` を設定：

```json
{
  "model": "grok-4-1-fast",
  "store": false,
  "input": [...],
  "tools": [{"type": "x_search"}]
}
```
