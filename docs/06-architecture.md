# 6. アーキテクチャ

本ドキュメントは設計書の第6章を切り出したものです。フロント/バックエンドの構成、API設計、将来拡張を記載します。

## 6.1 フロントエンド
- フレームワーク: TypeScript +（バニラまたは軽量 UI ライブラリ例: Preact）
- 状態管理: 単純な store（単一ソース、immutable 更新、UNDO バッファ）
- データ取得: HTTP API クライアント（抽象化した TaskRepository を経由）
- ビルド: Vite（開発サーバ、バンドル、型チェック）
- テスト: Vitest + @testing-library/dom
- Lint/Format: ESLint + Prettier

## 6.2 バックエンド（Go）
- ランタイム: Go 1.22+
- ルーター: net/http + chi（候補）
- DB: SQLite（ドライバ: modernc.org/sqlite を想定。CGO なしでビルド可能）
- マイグレーション: 起動時に embedded SQL を適用（migrations/*.sql）
- 設定: 環境変数 `TODO_DB_PATH`（既定: ./data/app.db）、`PORT`（既定: 8080）、`CORS_ALLOWED_ORIGINS`
- ロギング: 構造化ログ（レベル: info/debug）
- エラーハンドリング: 統一 JSON 形式 { error: { code, message } }
- CORS: 開発は `*`、本番は allowlist

## 6.3 REST API（v1、JSON）
- GET    /api/v1/healthz → { status: "ok" }
- GET    /api/v1/tasks?status=all|active|completed&tag=work&overdueOnly=false&q=keyword&sort=createdAtDesc|dueDateAsc|priorityDesc&limit=50&offset=0
- POST   /api/v1/tasks  body: { title, notes?, dueDate?, priority?, tags?, completed? }
- GET    /api/v1/tasks/{id}
- PATCH  /api/v1/tasks/{id} body: 部分更新（title/notes/dueDate/priority/tags/completed）
- DELETE /api/v1/tasks/{id}
- GET    /api/v1/tags → [{ name, count }]

### レスポンス例（Task）
```json
{
  "id": "uuid",
  "title": "Buy milk",
  "notes": "...",
  "dueDate": "2025-09-22",
  "priority": "medium",
  "tags": ["home"],
  "completed": false,
  "createdAt": "2025-09-21T09:00:00Z",
  "updatedAt": "2025-09-21T09:00:00Z"
}
```

検索/フィルタ/ソートはサーバー実装を基本とし、クライアントはクエリパラメータで制御します。

## 6.4 将来拡張
- 認証（JWT 等）
- FTS5 による全文検索
- PWA（Service Worker、Manifest）
- Docker コンテナ化
