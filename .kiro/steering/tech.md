# Technology Stack

## Architecture

フルスタック Web アプリケーション。ニュース収集パイプライン（バックエンド）とインタラクティブな閲覧・学習UI（フロントエンド）で構成。

> **Note:** 具体的なフレームワーク・ランタイムは `/ecc-configure` 実行時に決定予定。以下は確定済みの技術要素のみ記載。

## Core Technologies

- **Language**: 未定（`/ecc-configure` で決定）
- **Framework**: 未定（`/ecc-configure` で決定）
- **Runtime**: 未定（`/ecc-configure` で決定）
- **Project Type**: Fullstack

## External APIs (確定済み)

- **FireCrawl** — Webスクレイピング・クローリング（ニュース記事の構造化取得）
- **Tavily** — AI検索API（関連コンテンツの検索・取得）
- **Jina** — コンテンツ読取・埋め込み（記事のクリーンテキスト抽出）

## Key Libraries

> `/ecc-configure` 実行後に更新

## Development Standards

### Language Rules

| 対象 | 言語 |
|------|------|
| コード識別子（変数・関数・クラス） | English |
| コードコメント | Japanese |
| コミットメッセージ・PR | Japanese |
| UI・ドキュメント | Japanese |
| ログ出力 | English |

### Code Quality

- イミュータビリティ必須（オブジェクトの直接変更禁止）
- ファイルサイズ: 200-400行推奨、800行上限
- 関数サイズ: 50行以下
- ネスト深度: 4レベル以下
- Repository Pattern によるデータアクセス抽象化

### Testing

- TDD必須（RED → GREEN → REFACTOR）
- カバレッジ 80%以上
- Unit / Integration / E2E の3層テスト

## Development Environment

### Required Tools

- MCP Servers: Playwright, DevFleet, GitHub, INSA-ITS
- Git: Conventional Commits (`feat:`, `fix:`, `refactor:`, etc.)

### Common Commands

```bash
# Dev: TBD (after /ecc-configure)
# Build: TBD (after /ecc-configure)
# Test: TBD (after /ecc-configure)
```

## Key Technical Decisions

1. **ニュース収集は複数API併用** — FireCrawl, Tavily, Jinaを組み合わせ、単一ソースへの依存を回避
2. **ナレッジは内部蓄積** — 外部APIへの問い合わせではなく、サービス構築時に蓄積した内部データベースから解説を提供
3. **ノイズフィルタリング** — 収集段階で広告・不要リンクを除去し、クリーンなコンテンツのみを保持

---
_Document standards and patterns, not every dependency_
_Updated: 2026-03-31 (Bootstrap — tech stack TBD)_
