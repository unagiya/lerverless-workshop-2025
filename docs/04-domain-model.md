# 4. ドメインモデル / データ構造

本ドキュメントは設計書の第4章を切り出したものです。API/DB 共有の Task モデル、フロント設定、SQLite スキーマを定義します。

## 4.1 Task モデル（API/DB 共通）
- id: string（uuid）
- title: string（必須、1〜200 字）
- notes: string（任意、0〜10,000 字）
- dueDate: string | null（ISO 8601 日付）
- priority: 'low' | 'medium' | 'high'
- tags: string[]（小文字スラグ、最大 20 個、各 1〜30 文字）
- completed: boolean
- createdAt: string（ISO）
- updatedAt: string（ISO）

## 4.2 設定（フロントのみ）
- sortBy: 'createdAtDesc' | 'dueDateAsc' | 'priorityDesc'
- filter: { status: 'all' | 'active' | 'completed', tag?: string | null, overdueOnly?: boolean }
- theme: 'system' | 'light' | 'dark'

## 4.3 SQLite スキーマ（migrations/で管理）

スキーマはリポジトリの `migrations/001_init.sql` に切り出しました。

- 参照: ../migrations/001_init.sql
- 構成: tasks / tags / task_tags と主要インデックス

備考:
- 検索は MVP では LIKE 検索、必要に応じて FTS5 を後続導入
- DB 制約で最低限の整合性を担保
