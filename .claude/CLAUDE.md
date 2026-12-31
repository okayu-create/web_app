# CLAUDE.md

## プロジェクト概要
Go (Gin) と Next.js を使用したフルスタックECサイト開発プロジェクト。
商品管理（一覧・検索・並び替え・詳細・登録・編集・削除）、ユーザー管理（会員登録・JWT認証・権限管理）、および Stripe API を利用したオンライン決済・在庫管理機能で構成。

## 技術スタック
- **バックエンド**: Go 1.22+ (1.26) / Gin Web Framework
- **データベース**: MySQL / golang-migrate (マイグレーション) / `go-sql-driver/mysql`
- **認証・セキュリティ**: JWT (`golang-jwt/jwt/v5`), bcrypt (`golang.org/x/crypto`), HttpOnly Cookie, CORS (`gin-contrib/cors`)
- **決済サービス**: Stripe API (`github.com/stripe/stripe-go/v83`), Stripe CLI (Webhook中継)
- **フロントエンド**: TypeScript / React / Next.js (App Router)
- **インフラ・開発環境**: Docker / Docker Compose, Air (Goホットリロード), Turbopack

## ディレクトリ構造
web_app/
├── backend/                      # Go/Gin バックエンド
│   ├── cmd/
│   │   └── server/
│   │       └── main.go           # エントリーポイント & APIルーティング定義
│   ├── internal/
│   │   ├── database/             # DB接続初期化 (database.go)
│   │   ├── handler/              # ハンドラ関数 (product.go, order.go, user.go, auth.go)
│   │   └── middleware/           # ミドルウェア (auth.go, admin.go)
│   ├── db/
│   │   └── migrations/           # マイグレーションSQL (*.up.sql / *.down.sql)
│   ├── uploads/                  # アップロード画像保存場所
│   ├── go.mod                    # モジュール定義 (module github.com/okayu-create/web_app/backend)
│   └── Dockerfile.dev
├── frontend/                     # Next.js フロントエンド
│   ├── src/ (または app/)
│   └── next.config.js            # リライトプロキシ設定
├── docker-compose.yml            # 全体コンテナ設定 (db:3306, backend:8080, frontend:3000)
└── .env                          # 環境変数設定ファイル

## 開発・実行コマンド
- **コンテナ起動**: `docker compose up`
- **コンテナ再ビルド起動**: `docker compose up --build`
- **コンテナ停止**: `docker compose down`
- **バックエンドログ確認**: `docker compose logs backend`
- **Stripe CLI ログイン**: `stripe login`
- **Stripe Webhook 中継**: `stripe listen --all-snapshot --forward-to localhost:8080/api/orders/webhook`
- **Go 依存ライブラリ追加**: `go get <package_path>` （`backend/` ディレクトリ配下で実行）

## コードスタイル & 設計ルール (Go / Gin)
- **モジュールパス一致**: `github.com/okayu-create/web_app/backend` を厳格に使用（`/tree/main/` などの不要なリポジトリURLパスを含めない）。
- **構造体の使い分け**: 用途に応じてスリムな構造体（`ProductListItem`等）と完全な構造体（`Product`等）を分離して定義。
- **JSONタグ**: 構造体フィールドには小文字アッパー/キャメルの `json:"fieldName"` タグを記述。
- **リクエストバインド**: JSONデータは `c.ShouldBindJSON()`, 画像ファイル添付時は `multipart/form-data` を使用。
- **リソース解放**: SQLクエリ結果（`rows`）、プリペアードステートメント（`stmt`）、トランザクション（`tx`）は必ず `defer` で Close / Rollback を呼び出す。

## データベース & SQLルール
- **1件取得**: `db.QueryRow()` を使用（`rows.Next()` や `rows.Close()` の省略でコードを簡潔化）。
- **複数件取得**: `db.Query()` を使用し、処理終了後に `defer rows.Close()` と `rows.Err()` をチェック。
- **トランザクション**: 注文作成（`orders` + `order_items`）や決済処理（ステータス更新 + 在庫減算）など、複数書き込み処理は必ず `db.Begin()` でまとめる。
- **SQLインジェクション対策**:
  - 値の埋め込みは原則 `?` プレースホルダを使用。
  - ORDER BY 等の動的SQL構文は **ホワイトリスト方式** で入力値を検証した上で `fmt.Sprintf` を使用。
- **冪等性 (Idempotency)**: Webhook等で同一リクエストが重複しても安全なよう `UPDATE ... WHERE payment_status != '決済成功'` の条件を付与。

## セキュリティ & 認証
- **パスワード保護**: 平文保存を禁止し、`bcrypt.GenerateFromPassword()` でハッシュ化して保存・検証。
- **JWTトークン管理**: ログイン成功時にトークンを発行し、XSS攻撃を防ぐため **HttpOnly Cookie** に格納。
- **認証・認可ミドルウェア**:
  - 一般ユーザー保護ルート: `authorized := api.Group("/")` + `AuthMiddleware()`
  - 管理者専用保護ルート: `admin := api.Group("/")` + `AdminAuthMiddleware()`
- **Stripe Webhook 検証**: `webhook.ConstructEventWithOptions()` を通じて署名（`Stripe-Signature`）とシークレットを検証。

## エラーハンドリング
- **404 Not Found**: `db.QueryRow().Scan()` で `sql.ErrNoRows` が検知された場合は `http.StatusNotFound` を返却。
- **ロールバック・ファイル削除**: 画像追加やDB登録の処理途中でエラーが発生した場合、保存済みの画像ファイル削除 (`os.Remove`) や DBロールバックを行う。
- **ステータスコードの明確化**: 入力不正は `400 Bad Request`、未認証は `401 Unauthorized`、権限不足は `403 Forbidden` を適切に返す。

## やらないこと・注意点
- **`go.mod` のモジュール名と import パスの不一致禁止**: ルーティング未反映やビルドエラーの最大原因となるため絶対避ける。
- **機密情報のハードコード禁止**: `STRIPE_SECRET_KEY` や `JWT_SECRET` 等はコードに直接書かず、`.env` と `docker-compose.yml` で管理。
- **トランザクション無しの複数テーブル更新禁止**: 注文データと明細データの不整合を防ぐため一括制御する。
- **画面上のポート直打ち・CORS未設定禁止**: フロントエンド (3000) と バックエンド (8080) 間は CORS ミドルウェア設定およびプロキシ設定（`rewrites`）を通す。
```
