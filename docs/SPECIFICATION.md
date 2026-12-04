# GCP-base: 機能詳細仕様書 (Technical Specifications)

本ドキュメントは、GCP-base が提供する主要機能の動作メカニズム、オートメーションのシーケンス、および技術的な制約について定義したものです。

---

## 1. Project Factory

`inventory.json` を唯一の正本（Source of Truth）として、GCP プロジェクトとその周辺リソースを自動一括生成する仕組みです。

### 1.1 動作シーケンス
1.  **定義更新**: 管理者が `governance/admin/factory/inventory.json` にアプリ名、環境、GitHub リポジトリを追記。
2.  **ID 生成**: `random_id` リソースにより、ユニークなサフィックス（例: `-f3a1`）を自動付与。
3.  **プロジェクト作成**: 指定されたフォルダ配下にプロジェクトを作成。
4.  **API 有効化**: 基本 API を一括有効化。
5.  **権限・WIF 連携**: 
    - **動的 WIF バインディング**: `inventory.json` に記載された `github_repo` に完全一致するリポジトリのみが、そのプロジェクトの SA を impersonate できるように制限。
    - **環境別権限**: `stg/audit` は Editor, `prd` は Viewer を付与。
6.  **予算アラート**: プロジェクト単位の予算（しきい値は実績の 50%・90%、予測の 100%）の設定と、Pub/Sub への通知紐付け（予算を超えても課金は自動では止まりません）。

### 1.2 堅牢性のための実装
- **待機タイマー**: GCP 内部の非同期なプロビジョニングによるエラーを防ぐため、120s~180s の待機を挿入。
- **削除防止ロック (Lien)**: `is_sandbox = false` のプロジェクトには誤削除防止ロックを自動付与。

---

## 2. サンドボックス・ライフサイクル (Sandbox Lifecycle)

有効期限が来ると、`inventory.json` の定義と GCP 上のプロジェクトの両方を自動で削除し、使われないプロジェクトが残って課金され続けることを防ぐ仕組みです。

### 2.1 台帳（`inventory.json`）同期型の自動削除フロー (GitOps Cleanup)
ボットが GCP のプロジェクトを直接削除するのではなく、以下の 4 ステップで削除します。

1.  **検知**: `sandbox_lifecycle` ボットが日次で稼働（既定 朝7時 JST。`lifecycle_schedule` 変数で変更可）。ラベル `expiry_date`（日単位 `YYYY-MM-DD`）を現在日付と比較。同じ実行で「あと N 日」のカウントダウン警告も始業前に通知する。
2.  **削除依頼 (Slack & GitHub)**: 期限切れを検知すると、ボットが Slack に「自動クリーンアップ開始」を通知し、GitHub API を叩いて `platform-delete-sandbox.yml` を起動。
    - **認証**: **GitHub App** のインストールアクセストークンを使用（PAT からの移行により、特定リポジトリへの最小権限アクセスを実現）。
    - **入力の安全な取り扱い**: `platform-create-sandbox.yml` / `platform-delete-sandbox.yml` は `workflow_dispatch` の入力（`sandbox_id` / `github_repo`）を `run:` ブロックへ直接展開せず、すべて環境変数経由で受け取り、シェル内では `"$VAR"` 参照に統一します。さらに冒頭で形式検証（`sandbox_id`: `^[a-z0-9][a-z0-9-]{0,29}$`、`github_repo`: `owner/repo`）を行い、入力経由のスクリプトインジェクション（任意コマンド実行→`main` 直 push→本番 apply 到達）を遮断します。
3.  **台帳（`inventory.json`）の更新**: ワークフローが `inventory.json` から当該サンドボックスの定義を自動削除し、`main` に Push。
4.  **プロジェクトの削除**: `main` への Push をトリガーに `platform-admin.yml` で Terraform が起動。「定義が消えた」ことを検知し、GCP 上のプロジェクトを安全に削除（destroy）する。

---

## 3. アプリケーション・デプロイ戦略 (Handover Strategy)

職務分掌を維持しつつ本番環境にデプロイするための設計（本番への変更は Runner SA だけが行う）と、環境を跨ぐパイプラインの仕様です。

### 3.1 デプロイメント・アイデンティティ
- **検証/開発環境**: 各プロジェクトの `manager-sa`（Editor）を使用。
- **本番環境**: プロジェクト SA は Viewer 権限のみ。デプロイは、WIF で管理プロジェクトの Runner SA（`prd-terraform-runner-sa`）として認証して実行。
- **サンドボックス**: `dev-manager-sa` を使用し、自身のプロジェクト内のみを操作。

### 3.2 多段階パイプライン (DEV → STG → PRD)
アプリリポジトリの `app_deploy.yml` は、以下のように動作します。

1.  **環境自動スキップ (Conditional Skip)**: 
    GitHub Variables (`ID_DEV` 等) の設定有無を `if` 条件で判定。未設定の環境はジョブ自体を **Skipped (灰色 ⚪️)** とし、デプロイしていない環境が成功と表示されないようにします。
2.  **逐次実行 (Sequential Chaining)**:
    `DEVデプロイ` → `STGデプロイ` → `PRDデプロイ` の順に依存関係 (`needs`) を構築。前の環境が失敗した場合、後続環境へのデプロイは自動的にキャンセルされます。
3.  **保護環境の分離**:
    `environment` 設定により、`prd` 環境のみ GitHub 上での手動承認（Manual Approve）を必須とする制御が可能です。

---

## 4. 通知と自動セットアップ (Automation & DevX)

### 4.1 GitHub Variables 自動同期 (Secretless Config)
プロジェクトの作成・更新完了後、基盤側の Python スクリプト (`notify_inventory_changes.py`) が、対象のアプリリポジトリに以下の GitHub Variables を自動で登録します。これにより、開発者が手動でコピペする作業はなくなります。

- **同期対象リソース**: 対象リポジトリの `Settings > Secrets and variables > Actions > Variables`
- **同期される値**:
    - `APP_NAME`: アプリの識別名
    - `ADMIN_PROJECT_ID / NUMBER`: 管理基盤の情報
    - `ID_DEV / ID_STG / ID_PRD`: 各環境の GCP プロジェクト ID
- **失敗しても残りを続行**: 1 つのリポジトリの同期に失敗しても、残りのリポジトリの同期は続けます。失敗したリポジトリは Slack に通知し、最後に非ゼロ終了します。
- **トークン取得失敗時はエラー終了**: GitHub トークン（PAT / App）が取得できない場合でも、同期対象があるのに無言でスキップして正常終了することはしません。スキップした対象を失敗として記録し、Slack 通知＋非ゼロ終了（CI 赤）で表面化させます。「自動同期済み」という通知だけ届いて実際は未設定、という偽陰性を防ぎます。

### 4.2 差分に基づく通知
- `inventory.json` の Git 差分を自動解析。
- **「設定変更があったプロジェクト」** だけを特定して通知し、不要なスパムを防止します。
- **通知チャンネルの分離**: インフラ管理者向けと開発者向けの通知を、Webhook の切り替えにより適切に分離配信します。

---

## 5. 職務分掌と権限の分離 (Separation of Duties)

IPO 審査における「内部統制」の要件を満たすため、SA を役割ごとに分け、強い権限が 1 つの SA に集中しないよう物理隔離しています。

- **特権 SA (`prd-org-policy-sa`)**: 組織ポリシーのみを変更可能。実プロジェクトの作成は不可。
- **Runner SA (`prd-terraform-runner-sa`)**: プロジェクト作成やリソース操作を担当。組織ポリシーの変更は不可。
- **Manager SA**: 各アプリプロジェクト内の操作のみを担当。他プロジェクトや管理基盤へのアクセスは不可。
- **WIF 制限**: 各リポジトリ（GitHub）は、自分に関連する Manager SA しか impersonate できないように制限。

---

## 6. プロジェクト削除の統制仕様 (Governance of Project Destruction)

不注意や不正による重要プロジェクトの削除を、Terraform の `deletion_policy` と GCP の Lien の 2 段階で防ぐための仕様です。

### 6.1 削除保護メカニズム (`PREVENT`)
- **デフォルト保護**: 通常のアプリプロジェクトには `deletion_policy = PREVENT` が設定されています。`inventory.json` から定義を削除しただけでは、Terraform は削除を拒否しエラーを返します。
- **削除時の明示指定**: 通常のアプリのプロジェクトを削除するには、管理者が内容を精査した上で、明示的に `-var="deletion_policy=DELETE"` フラグを付けて `terraform apply` を手動実行する必要があります。サンドボックスは `deletion_policy` が `DELETE` に固定されているため、`inventory.json` から定義を削除すると、次の Project Factory の apply でプロジェクトも削除されます。
- **二重のロック (Lien)**: Terraform の保護に加え、GCP リソースレベルでの Lien（削除防止ロック）により、コンソールからの誤ったプロジェクト削除も拒否されます。
