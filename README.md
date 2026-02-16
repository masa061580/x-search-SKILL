# X Search Skill

xAI の Responses API を使って X (旧Twitter) の投稿をリアルタイム検索するスキル。

## 概要

xAI が提供する `x_search` サーバーサイドツールを活用し、Grok モデルによるエージェント型検索（Agentic Search）でXの投稿を検索・分析する。キーワード検索、セマンティック検索、ユーザー検索、スレッド取得に対応。

## セットアップ

1. [xAI Console](https://console.x.ai) でアカウントを作成
2. APIキーを取得
3. 環境変数に設定: `export XAI_API_KEY="xai-xxxxxxxx"`

## ファイル構成

```
x-search/
├── SKILL.md                      # メインスキルファイル
├── README.md                     # このファイル
└── references/
    └── api-reference.md          # APIパラメータ詳細リファレンス
```

## 主な機能

- X投稿のリアルタイム検索
- 特定ユーザーの投稿に絞った検索
- 日付範囲指定検索
- 投稿内の画像・動画の解析
- Web検索との併用による横断調査
- インライン引用付きレスポンス

## 料金

xAI APIは従量課金制。詳細は https://docs.x.ai/developers/models を参照。
