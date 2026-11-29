# LifeSim（ライフシム）

## アプリ概要

**今の家計をもとに、転職や引っ越しで収入・支出が変わったとき、手元に残るお金や貯金がどう変わるかを試せるWebアプリです。**

今月の手取りや生活費を入力すると、ダッシュボードで収支や支出の内訳を確認できます。たとえば、引っ越しで家賃が上がった場合に、毎月使えるお金や5年後の資産の見込みがどう変わるかを試せます。結果は名前をつけて保存し、あとから見返せます。

### 機能概要

1. **アカウント登録・ログイン**：メールアドレスとパスワードで登録し、自分の家計データやシミュレーションを管理できます。
2. **家計データの入力・保存**：手取り月収、家賃、食費、貯金額などを月ごとに登録・更新できます。
3. **ダッシュボード**：今月の手取り月収、支出合計、手元に残る金額を確認し、支出の内訳をグラフで見られます。
4. **家計シミュレーション**：今月の家計をもとに金額をスライダーで変え、毎月使える金額、年間の貯金額、5年後までの資産の推移をその場で確認できます。
5. **シミュレーションの保存・閲覧**：試算を名前つきで保存し、ダッシュボードの一覧から詳細を開けます。

---

<!-- デモ画像を追加する場合は、ダッシュボード、家計入力、シミュレーション、保存済みシミュレーションの詳細を掲載します。 -->

## 技術スタック

| 技術 | 用途 |
| --- | --- |
| TypeScript / Next.js / React | 画面の実装、画面遷移、APIとの通信 |
| Tailwind CSS | 画面のスタイル |
| Recharts | 支出の内訳や資産の推移をグラフで表示 |
| Go / Echo | 認証・家計・シミュレーションのAPI |
| JWT | ログイン後のAPIリクエストを認証 |
| GORM / PostgreSQL | ユーザー、家計データ、シミュレーションの保存 |
| Docker / Docker Compose | 開発用DBの起動と、本番用コンテナの管理 |
| Nginx / Certbot / Let’s Encrypt | 本番のリクエスト振り分けとHTTPS証明書の管理 |
| Vitest / Testing Library / Go testing / Testify | フロントエンドとAPIのテスト |
| GitHub Actions | ビルド、静的チェック、テストの自動実行 |

### アーキテクチャ概要

Next.jsが画面表示とシミュレーションの即時再計算を担当します。Go APIは認証、家計の集計、データの読み書きを担当し、家計データとシミュレーションをユーザーごとにPostgreSQLに保存します。

```text
ブラウザ
  ↓ HTTPS
Nginx（VPS上）
  ├─ life-sim-app.com     → Next.js（frontend）
  └─ api.life-sim-app.com → Go / Echo（backend）
                              ↓
                           PostgreSQL（postgres）
```

---

## 公開先

本番用のNginx設定では、以下のドメインを使用します。

- [LifeSim](https://life-sim-app.com)
- [API](https://api.life-sim-app.com)（認証・家計・シミュレーションの各エンドポイントのベースURL）

---

## 開発環境のセットアップ手順

### 前提環境

- Git
- DockerとDocker Compose
- Go 1.25系以降
- Node.js 22.13以降とnpm

### 1. リポジトリをクローンする

```bash
git clone https://github.com/RintaroNasu/life-sim.git
cd life-sim
```

### 2. データベースとAPIを起動する

`api/.env` にローカル開発用の設定を記入します。

```dotenv
POSTGRES_USER=lifesim
POSTGRES_PASSWORD=lifesim_dev_password
POSTGRES_DB=lifesim
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5433
JWT_SECRET=lifesim_dev_secret
```

リポジトリのルートからPostgreSQLとAPIを起動します。

```bash
cd api
docker compose up -d db
go run ./cmd/server
```

APIは起動時にテーブルを作成し、`http://localhost:8080` で待ち受けます。初回起動でDBへの接続に失敗した場合は、PostgreSQLの初期化を少し待ってから `go run ./cmd/server` を再実行してください。

### 3. フロントエンドを起動する

リポジトリのルートを開いた別のターミナルで実行します。

```bash
cd web
npm ci
npm run dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) を開き、新規登録して今月の家計を保存すると、ダッシュボードとシミュレーションを使えます。別のAPIに接続する場合は、`web/.env.local` に `NEXT_PUBLIC_API_BASE_URL` を設定します。

---
