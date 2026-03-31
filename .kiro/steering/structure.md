# Project Structure

## Organization Philosophy

Feature-first（機能ドメインベース）のディレクトリ構成を採用。型別（components/, utils/, services/）ではなく、機能単位でコードをグループ化し、高凝集・低結合を実現する。

> **Note:** 具体的なディレクトリ構成は `/ecc-configure` およびフレームワーク決定後に更新予定。以下は設計方針とパターンのみ記載。

## Directory Patterns

### Feature Modules
**Location**: `src/features/<domain>/`
**Purpose**: ビジネスドメインごとに関連するコードを集約
**Example**: `src/features/news/`, `src/features/knowledge/`, `src/features/learning/`

### Shared Utilities
**Location**: `src/shared/` or `src/lib/`
**Purpose**: 複数featureから参照される汎用ロジック
**Example**: API クライアント、バリデーション、型定義

### Configuration
**Location**: プロジェクトルート
**Purpose**: ビルドツール・リンター・フレームワークの設定ファイル
**Example**: `package.json`, `tsconfig.json`, etc.

### Specifications
**Location**: `.kiro/specs/<feature>/`
**Purpose**: 機能要件・設計・タスク分解（cc-sdd ワークフロー用）
**Example**: `requirements.md`, `design.md`, `tasks.md`

## Naming Conventions

- **Files**: kebab-case (`news-fetcher.ts`, `knowledge-store.ts`)
- **Components**: PascalCase (`NewsCard.tsx`, `KnowledgePanel.tsx`)
- **Functions / Variables**: camelCase (`fetchLatestNews`, `articleCount`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_ARTICLES_PER_PAGE`, `API_TIMEOUT_MS`)
- **Types / Interfaces**: PascalCase (`Article`, `KnowledgeEntry`)

## Import Organization

```typescript
// 1. 外部ライブラリ
import { something } from 'external-lib'

// 2. 内部パスエイリアス（絶対パス）
import { util } from '@/shared/utils'

// 3. 同一feature内（相対パス）
import { helper } from './helper'
```

**Path Aliases**:
- `@/`: `src/` にマッピング（予定）

## Code Organization Principles

1. **Feature Isolation** — 各featureは独立して開発・テスト可能。feature間の直接参照は `shared/` 経由
2. **Colocation** — テスト・型定義・ユーティリティは関連するfeatureディレクトリ内に配置
3. **Single Responsibility** — 1ファイル1責務。200-400行を目安に分割
4. **Dependency Direction** — `features/` → `shared/` の一方向依存。逆方向の参照禁止

---
_Document patterns, not file trees. New files following patterns shouldn't require updates_
_Updated: 2026-03-31 (Bootstrap — directory structure TBD)_
