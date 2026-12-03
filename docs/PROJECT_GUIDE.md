# プロジェクトおよびサンドボックス払い出しガイド

本ドキュメントは、Google Cloud プロジェクトの新規作成、サンドボックスの払い出し、およびデプロイの手順について記述したものです。

---

## 1. プロジェクトの申請と作成

### 1.1 通常プロジェクト (App Projects)
1.  `governance/admin/factory/inventory.json` を更新します。
2.  **直接のプッシュは禁止**されているため、必ず Pull Request (PR) を作成してください。
3.  PR作成後、自動で実行される AI検閲官（`scripts/pr_reviewer.py`。Status 名は `AI-Verifier`）および「Checkov (セキュリティ解析)」を通過すること（Status Check が Success になること）がマージの必須条件です。
    - **AI検閲の合否**: `RESULT: PASS` の明示一致で合格、`RESULT: FAIL` は Failure でブロックされます。PASS/FAIL のどちらでもない想定外の応答は `STRICT_AI_VERIFY` に従い、`true` なら error でブロック、`false`（未指定時の既定）なら警告を出して続行します。`false` のときは、検閲されないまま Status が success になる（説明は `AI verification skipped (...)`）ため、マージ前に Status の説明が `AI verification passed` であることを確認し、`skipped` ならマージを保留してください。指摘は PR コメントに出ます。
    - **Draft PR の扱い**: Draft の間は FAIL でも Status Check を Failure にせず **Pending** にします（Draft はそもそもマージ不可）。Ready for Review にした時点で再検閲が走り、Success になるまでマージできません（`logs/active_rules.md` の判例 DX-001）。
    - **Vertex 障害時**: リトライ＋モデル/リージョンのフォールバックで自動回復を試みます。長時間障害でどうしてもマージが必要な場合のみ、管理者バイパス（break-glass）を PR コメントへの記録付きで行います（判例 OPS-008・詳細は `docs/SPEC_AI_VERIFIER_CLOUDBUILD.md`）。
4.  （※初期設定ではレビュー承認を必須にしていないため、必須チェックを通過すれば PR 作成者が**自分でマージできます**。複数人で運用する場合は、必須の承認数を 1 以上に変更してください）
5.  マージされると、GitHub Actions が発火し自動的にプロジェクトが作成されます。

### 1.2 サンドボックス (Sandboxes)
1.  GitHub Actions の **「GCP: Create Sandbox」** ワークフローを実行します。
2.  `sandbox_id` と `github_repo` を入力して実行すると、自動的に `inventory.json` が更新され、プロジェクトが払い出されます。

---

## 2. セットアップ手順 (重要)

プロジェクト作成が完了すると、基盤リポジトリの GitHub Actions（`platform-admin.yml`）が `scripts/notify_inventory_changes.py` を実行し、**あなたのアプリリポジトリにデプロイ用の GitHub Variables を自動で登録します。**

### 2.0 セキュリティ・ガードレール (Checkov) について
本基盤から払い出されたアプリ・サンドボックスのリポジトリは、**「Security: Checkov (Project Strict)」** というセキュリティ監査ワークフローの監視対象になります。
- `infra/main.tf` などに変更を加え、公開設定などの意図しないセキュリティホール（脆弱性）が混入した場合、GitHub Actionsのチェックで自動的にブロック（FAIL）されます。
- これは基盤管理者が全プロジェクトに適用しているセキュリティチェックです。エラーになった際はログの指摘事項（例: `Ensure public access prevention is enforced`）を修正して再コミットしてください。

### 2.1 GitHub Variables の自動同期
1.  基盤側の処理が完了すると、あなたのアプリリポジトリの **「Settings」>「Secrets and variables」>「Actions」** に、デプロイに必要な ID 群（`ID_STG`, `ID_PRD`, `APP_NAME` 等）が自動的に書き込まれます。
2.  開発者は Slack 通知、または GitHub の設定画面で、変数が登録されていることを確認するだけです。**YAML への手動コピペは不要です。**

### 2.2 本番環境 (prd) の承認ルール設定
本番環境への誤デプロイを防ぐため、GitHub リポジトリの Environment 保護設定を行います（※`scripts/setup_required_checks.sh` によって自動構成されます）。

- **少人数で運用する場合（初期設定）**
  - デプロイ時の「自己承認」が許可されています（`prevent_self_review: false`）。これにより、他者の承認を待たずにデプロイを進めることができます。
- **複数人で運用する場合**
  - スクリプトの設定を変更（`prevent_self_review: true` 等）することで、本番デプロイ時に、デプロイを実行した本人以外の承認を必須にできます。

---

## 3. デプロイの実行

`apps/sample-app` のワークフローは、GitHub Variables を自動的に読み込み、**インフラ（Terraform）**をデプロイします。**アプリプログラムのデプロイ処理は、テンプレートには入っていません**（`_deploy_template.yml` の `Deploy Application` ステップはメッセージを出力するだけです）。アプリのデプロイ（gcloud など）は、このステップに各自で追加してください。

### 3.1 通常デプロイ (`app_deploy.yml`)
このワークフローは、`main` への push では DEV → STG の順にデプロイし、未設定の環境はスキップします。PRD は、`workflow_dispatch` で `target_env=prd` を指定して手動実行したときだけデプロイされます。この実行では DEV と STG はスキップされるので、前段の環境での確認は、それまでの push のデプロイで済ませておきます。

push で実行したときに Terraform のステップ（`Setup Terraform`・`Terraform Deploy`）が動くのは、`infra/` 配下が変わったときだけです。アプリのステップ（`Setup gcloud SDK`・`Deploy Application`）が動くのは、`app_deploy.yml` の `app` フィルター（`*.py`・`requirements.txt`）に一致するファイルか、`infra/` 配下が変わったときだけです。どちらも変わっていない push では、ジョブは成功しても何もデプロイされません。`Deploy Application` ステップに追加したデプロイ処理も同じ条件で動くので、ファイルを変えずにデプロイしたいときは、`workflow_dispatch` で `target_env` を指定して実行してください（手動実行では、指定した環境でどちらのステップも動きます）。

#### デプロイの流れ
1.  **DEV環境 (自動)**: `main` ブランチへのプッシュで自動実行されます。
    - ※ Variables に `ID_DEV` が設定されていない場合は、自動的に **Skipped (灰色 ⚪️)** となり、次のステップへ進みます。
2.  **STG環境 (自動)**: DEVデプロイが成功（またはスキップ）した後に自動実行されます。
3.  **PRD環境 (手動)**: 本番事故防止のため、自動実行はされません。GitHub Actions の画面から手動で実行（workflow_dispatch）する必要があります。

#### 特徴
- **スキップの区別**: デプロイが実行されたのか、環境未設定でスキップされたのかが GitHub 上で明確に区別されます。
- **連鎖の停止**: 前の環境でエラーが発生した場合、後続の環境へのデプロイは安全のために自動的にキャンセルされます。

### 3.2 サンドボックスデプロイ (`sandbox-deploy.yml`)
- `sandbox/**` ブランチへのプッシュ、または手動実行。
- 自分のサンドボックスプロジェクト内だけで、自由に実験が可能です。

---

## 4. ライフサイクルと自動削除

- **サンドボックスの期限**: 作成時に指定した期限（デフォルト 7日）が過ぎると自動削除されます。
- **削除フロー**: ボットが `inventory.json` から定義を削除し、Terraform が GCP 上のプロジェクトを削除します。
- **削除漏れの防止**: `inventory.json` から定義が消えたプロジェクトは Terraform が GCP 上からも削除するため、削除後の不要な課金は発生しません。
