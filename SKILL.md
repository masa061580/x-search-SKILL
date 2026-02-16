---
name: x-search
description: xAI API の x_search ツールを使って X (旧Twitter) の投稿を検索する。トレンド調査、特定ユーザーの投稿分析、リアルタイムの反応収集などに使用。「Xで検索」「ツイート検索」「SNSの反応」などのリクエストで発動。
---

# X Search Skill

xAI の Responses API (`x_search` ツール) を使い、X の投稿をリアルタイム検索する。

## 前提条件

- 環境変数 `XAI_API_KEY` にxAIのAPIキーがセットされていること
- APIキーは https://console.x.ai で取得可能

## APIエンドポイント

```
POST https://api.x.ai/v1/responses
```

## 基本リクエスト構造

```bash
curl https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4-1-fast",
    "input": [
      {"role": "user", "content": "検索クエリ"}
    ],
    "tools": [
      {"type": "x_search"}
    ]
  }'
```

## x_search パラメータ

| パラメータ | 型 | 説明 |
|-----------|---|------|
| `allowed_x_handles` | string[] (max 10) | 指定ハンドルの投稿のみ検索 |
| `excluded_x_handles` | string[] (max 10) | 指定ハンドルの投稿を除外 |
| `from_date` | string (ISO8601) | 検索期間の開始日 `YYYY-MM-DD` |
| `to_date` | string (ISO8601) | 検索期間の終了日 `YYYY-MM-DD` |
| `enable_image_understanding` | boolean | 投稿内の画像を解析 |
| `enable_video_understanding` | boolean | 投稿内の動画を解析 |

**注意:** `allowed_x_handles` と `excluded_x_handles` は同時に使用不可。

## Python での実装パターン

```python
import os
import json
import requests

def search_x_posts(query, **kwargs):
    """X の投稿を検索する。

    Args:
        query: 検索クエリ（自然言語）
        allowed_handles: list[str] - 特定ハンドルのみ検索
        excluded_handles: list[str] - 特定ハンドルを除外
        from_date: str - 開始日 (YYYY-MM-DD)
        to_date: str - 終了日 (YYYY-MM-DD)
        enable_image: bool - 画像解析を有効化
        enable_video: bool - 動画解析を有効化

    Returns:
        dict: APIレスポンス（output にGrokの分析結果）
    """
    url = "https://api.x.ai/v1/responses"
    headers = {
        "Content-Type": "application/json",
        "Authorization": f"Bearer {os.environ['XAI_API_KEY']}"
    }

    tool = {"type": "x_search"}
    if kwargs.get("allowed_handles"):
        tool["allowed_x_handles"] = kwargs["allowed_handles"]
    if kwargs.get("excluded_handles"):
        tool["excluded_x_handles"] = kwargs["excluded_handles"]
    if kwargs.get("from_date"):
        tool["from_date"] = kwargs["from_date"]
    if kwargs.get("to_date"):
        tool["to_date"] = kwargs["to_date"]
    if kwargs.get("enable_image"):
        tool["enable_image_understanding"] = True
    if kwargs.get("enable_video"):
        tool["enable_video_understanding"] = True

    payload = {
        "model": "grok-4-1-fast",
        "input": [{"role": "user", "content": query}],
        "tools": [tool]
    }

    response = requests.post(url, headers=headers, json=payload, timeout=120)
    response.raise_for_status()
    return response.json()


def extract_text(response_json):
    """APIレスポンスからテキスト部分を抽出する。"""
    output = response_json.get("output", [])
    texts = []
    for item in output:
        if item.get("type") == "message":
            for content in item.get("content", []):
                if content.get("type") == "output_text":
                    texts.append(content.get("text", ""))
    return "\n".join(texts)
```

## ワークフロー

### 1. 基本検索

```python
result = search_x_posts("AIエージェントについて最新の議論は？")
print(extract_text(result))
```

### 2. 特定ユーザーの投稿検索

```python
result = search_x_posts(
    "最近の発言をまとめて",
    allowed_handles=["elonmusk", "sama"]
)
```

### 3. 期間指定検索

```python
result = search_x_posts(
    "Claude 4について何が話題になっている？",
    from_date="2025-06-01",
    to_date="2025-06-30"
)
```

### 4. 画像付き投稿の分析

```python
result = search_x_posts(
    "xAIの最新プロダクトのスクリーンショットを分析して",
    enable_image=True
)
```

### 5. web_search との併用

`x_search` と `web_search` を同時に使うことで、X上の議論とWeb記事を横断的に調査できる。

```python
payload = {
    "model": "grok-4-1-fast",
    "input": [{"role": "user", "content": query}],
    "tools": [
        {"type": "x_search"},
        {"type": "web_search"}
    ]
}
```

## レスポンス構造

```json
{
  "id": "resp_...",
  "model": "grok-4-1-fast",
  "output": [
    {
      "type": "message",
      "content": [
        {
          "type": "output_text",
          "text": "検索結果のサマリーテキスト..."
        }
      ]
    }
  ],
  "usage": {
    "input_tokens": 100,
    "output_tokens": 500
  }
}
```

## モデル選択

| モデル | 用途 |
|-------|------|
| `grok-4-1-fast` | 高速検索（推奨デフォルト） |
| `grok-4-1-fast-reasoning` | 深い分析が必要な場合 |
| `grok-4` | 最高精度（遅い・高コスト） |

## 注意事項

- APIキーが未設定の場合は、ユーザーに https://console.x.ai での取得を案内する
- レート制限あり（詳細は https://docs.x.ai/developers/rate-limits 参照）
- `x_search` はサーバーサイドツールのため、Grokが自律的に複数回の検索・分析を行う（Agentic Search）
- レスポンスのテキストにはマークダウン形式の引用 `[[1]](url)` が含まれる場合がある
- `store` パラメータを `false` にすることで会話履歴をサーバーに保存しないことも可能

## クエリ設計のコツ

検索クエリは自然言語で記述する。Grokが内部でキーワード検索・セマンティック検索を自動的に使い分ける。

- **良い例:** 「AIエージェントの最新トレンドについてXではどう議論されている？」
- **良い例:** 「@elonmuskの宇宙開発に関する最近の発言は？」
- **良い例:** 「2025年6月のApple WWDCに対するXユーザーの反応」
- **避ける:** 単語の羅列（`AI agent trend`）→ 自然な文で書く

## 参照

- [x_search 公式ドキュメント](https://docs.x.ai/developers/tools/x-search)
- [Search Tools ガイド](https://docs.x.ai/docs/guides/live-search)
- [モデル一覧・料金](https://docs.x.ai/developers/models)
