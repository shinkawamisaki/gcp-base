# GCP-base: Google Cloud 基盤構築キット

ベンチャー企業向けに設計した GCP の基盤構築キットです。開発スピードを落とさずに、IPO 審査や顧客の個人情報の取り扱いで求められるセキュリティとガバナンス（職務分掌・監査証跡・削除保護など）を最初から組み込んでいます。

## 主な機能 (Core Features)

1.  **GitOps によるProject Factory**
    - `inventory.json` を更新することで、プロジェクト作成から WIF・予算設定まで自動実行します。
2.  **期限付きサンドボックスの自動削除**
    - 期限が来たサンドボックスは `inventory.json` から定義を自動で削除し、Terraform が GCP 上のプロジェクトも削除するため、使われないプロジェクトが残って課金され続けることを防ぎます。
3.  **職務分掌による安全なデプロイ**
    - 本番環境への変更は管理プロジェクトの Runner SA（`prd-terraform-runner-sa`）だけが行い、各アプリの本番プロジェクトの SA には Viewer 権限しか付けません。
4.  **AI による週次セキュリティ監査**
    - Gemini 2.5 Flash が「今すぐ対応すべき Top 5」を抽出して Slack に通知します。
5.  **開発者向け自動セットアップ**
    - プロジェクトの作成が完了すると、開発者は `apps/sample-app` を自分のアプリリポジトリにコピーするだけで、WIF による apply・デプロイができます。
6.  **AI による PR 自動レビュー (Cloud Build CI)**
    - AI検閲官（`scripts/pr_reviewer.py`。Status 名は `AI-Verifier`）が Gemini 2.5 Flash を使い、Pull Request 作成時に設計思想 (`AGENTS.md`) および判例（`logs/active_rules.md`。過去の人間の判断）との整合性を自動レビュー。PASS した変更は「誰が・何のために・どのような変更をしたか」をまとめた変更記録（`pr_reviewer.py` のログでは「逆引き仕様書」と表示）を自動生成して GCS バケットにアップロードし、検証結果を GitHub PR コメントとしてフィードバック（Suggested Changes 含む）します。
7.  **CIS GCP ベースライン Checkov (governance / modules)**
    - Google Cloud CIS Benchmark に基づく Checkov が `governance/` と `modules/` を対象に MEDIUM 以上の脆弱性をハードフェイルでブロック。客観的なIAM・ネットワーク・削除保護チェックはツールに委譲し、AIは設計判断に集中します。
8.  **Datadog メトリクス監視（ON/OFF 切り替え可）**
    - AI検閲官の判定結果（pass/fail）を `result` / `category` / `author` 等のタグ付きで Datadog へ送信。`cloudbuild-pr.yaml` の `DATADOG_ENABLED` を `false` にすると送信しません。
9.  **AI検閲官の回帰テスト（promptfoo evals）**
    - 「AIにレビューさせているが、そのAI自身の精度は誰が保証するのか？」への答え。AI検閲官の判定精度をゴールデンセット（合格/不合格にすべき diff・**プロンプトインジェクション耐性ケース含む**）への回帰テストで機械検証します。本番と同一のプロンプトをテストし、検閲基準を変更する PR では CI が自動実行（全ケース合格しないとマージ不可）。判定は決定的文字列マッチのみで LLM-as-a-judge を使わないため判定側の AI 課金はゼロです（実行コストはテスト対象の Gemini 呼び出し分の Vertex AI 従量課金のみ）。promptfoo はサインアップ不要の OSS です（`evals/` 参照）。

## AI オーケストレーション全体像 (Architecture Overview)

上記の機能群は、コミット時にローカルで動く Layer 1（pre-commit）と、PR 作成時に動く Layer 2（GitHub Actions と Cloud Build の必須チェック）の 2 段階で連携します。

```mermaid
graph TD
    subgraph "1. Layer 1: ローカル環境 (pre-commit)"
        A[開発者] -->|git commit| B(Pre-commit: gitleaks/Checkov)
        B -->|git push| C(Pull Request 作成)
    end

    subgraph "2. Layer 2: Cloud Build 非同期検証 (PR 時)"
        C --> D[Cloud Build 起動 / コンテナ実行]
        D --> E{AI検閲官: Gemini 2.5 Flash}
        E -->|AGENTS.md 違反| F[PRに修正案を自動コメント ❌]
        E -->|ルール準拠| G[PRマージ許可 ✅]
    end

    subgraph "3. 証跡の自動生成 (AI Documentation)"
        G --> H[Gemini: 変更記録の生成]
        H --> I[(GCS: changelog-store)]
    end

    subgraph "4. 継続的インフラ監査 (weekly_check)"
        J[Cloud Scheduler] --> K(Cloud Functions)
        K --> L[GCP リソース/権限スキャン]
        L --> M[Gemini: スキャン結果からTop5の脅威を抽出]
        M --> N[Slack 通知]
    end

    subgraph "5. AI オブザーバビリティ"
        E -.-> O((Datadog メトリクス))
        H -.-> O
    end
```

> レビュー層（Layer 0/1/2）の責任分界・判定基準の詳細は [`docs/QUALITY_FEEDBACK_LOOP.md`](docs/QUALITY_FEEDBACK_LOOP.md) を参照。

## 前提条件 (Prerequisites)

本プロジェクトのデプロイと運用には以下の環境が必要です。

- **Terraform:** `>= 1.5.0` (推奨: 最新の 1.x 系)
- **Google Cloud SDK (gcloud):** 最新版を推奨
- **Python:** `3.11` (通知用 Cloud Functions のランタイム)
- **GCP 権限:** 組織管理者 (Organization Administrator) またはそれに準ずる権限

## ディレクトリ構成 (Directory Structure)

```text
gcp-base/
├── AGENTS.md               # AIへのプロジェクト憲法（設計原則・禁止事項、全モデル共通）
├── .checkov.yaml           # Checkov CIS GCP 設定（意図的除外の管理）
├── .github/                # GitHub Actions ワークフロー定義
├── apps/                   # 各アプリ用スターターキット（テンプレート）
├── docs/                   # 思想、技術仕様、運用ガイド
│   ├── ARCHITECTURE.md     # 思想・権限設計・ネットワーク
│   ├── SPECIFICATION.md    # 【詳細】各機能の技術仕様
│   └── PROJECT_GUIDE.md    # 開発者向け利用ガイド
├── governance/             # ガバナンス・基盤構築レイヤー
│   ├── org-policies/       # 【組織】組織ポリシー（ガードレール）
│   └── admin/              # 【基盤】管理用リソース
│       ├── foundation/     # 基盤共通（WIF, 予算通知, 監視, セキュリティ）
│       └── factory/        # Project Factory（各アプリ環境の払い出し）
├── infra/                  # 基盤オートメーション機能
│   └── modules/            # 監査ボット, ライフサイクル管理
├── logs/                   # ※このリポジトリには含めない（.gitignore 対象）。使い方は「AIとのフィードバックループ」を参照
│   ├── judgments.md        # 人間による判断の監査証跡（append-only）
│   └── active_rules.md     # AIが読む判例集（upsert運用・行数一定）
├── modules/                # 再利用可能な Terraform モジュール群
│   ├── project_factory/    # プロジェクト払い出しエンジン
│   ├── billing_base/       # 予算アラート通知
│   └── vpc_base/           # VPC・サブネット・ファイアウォールの構築
├── scripts/                # bootstrap.sh 等の自動化スクリプト
└── README.md               # 本ファイル
```

## 構築手順 (初回セットアップ)

### Step 1: 初期リソースの作成 (Bootstrap)
ルートディレクトリで `scripts/bootstrap.sh` を実行し、フォルダ階層・管理用プロジェクト・Runner SA・WIF プール・tfstate 用バケットを作成します。

1. `governance/admin/terraform.tfvars.example` をコピーして `governance/admin/terraform.tfvars` を作成し、`project_id`・`org_id`・`billing_account_id`・`gh_org_name` などを自分の環境の値に書き換えます。
2. 同様に `governance/org-policies/terraform.tfvars.example` をコピーして `governance/org-policies/terraform.tfvars` を作成し、`org_id`・`billing_account_id`・`billing_project_id` を書き換えます。
3. ターミナル（ルートディレクトリ）で以下を実行:
   ```bash
   chmod +x scripts/*.sh
   ./scripts/bootstrap.sh
   ./scripts/setup_secrets.sh
   ```
   ※ `setup_secrets.sh` を実行すると、Slack Webhook URL 等の入力を求められます。**入力値は端末に表示されません**（単一行の値は非表示入力、複数行の秘密鍵はファイルパス指定で、シークレットを画面・スクロールバックに残しません）。AI 機能は Vertex AI の ADC 認証を使うため、Gemini API キーは不要です。
   > **💰 AI 機能のコスト・リージョンについて**
   > 監査Bot の脅威 Top5 要約と PR 検閲は **Vertex AI (Gemini)** を利用するため、実行に応じた**課金が発生します**（キーレスの ADC 認証・`roles/aiplatform.user`）。導入前に以下を確認してください（いずれも `weekly_check` モジュールの terraform 変数で調整します）。
   > - **モデル / リージョンは変更可能**: 既定はモデル `gemini-2.5-flash`（低コスト帯）・リージョン `asia-northeast1`。データレジデンシーや課金要件に応じて変数 `gemini_model` / `vertex_location` で上書きできます（Cloud Function の `GEMINI_MODEL` / `VERTEX_LOCATION` 環境変数に反映されます）。
   > - **コストを抑えたい / AI 不要な場合**: 変数 `enable_ai_summary = false` で AI 要約を無効化できます（Firewall・Storage・IAM など 9 項目のスキャンと Slack 通知は動作し、AI 要約だけ省略）。
   > - **呼び出し頻度は低め**: 監査Bot は既定で**週次**実行のため、標準的な利用なら `gemini-2.5-flash` で少額に収まります（実コストは利用リージョンの Vertex AI 料金に従います）。
4. **Git フックの有効化**: gitleaks（シークレット検知）と Checkov（Terraform 静的解析）をコミット前にローカルで実行するため、以下のコマンドを実行します。
   ```bash
   git config core.hooksPath .githooks
   ```
   > **役割分担**: Layer 1（pre-commit）は開発者セーフティネットです。`--no-verify` で回避可能ですが、Layer 2（PR 時の GitHub Actions）が最終ゲートとして機能します。gitleaks と Checkov は両方に置くことで「早く気づく」と「確実に止める」を両立しています。
   > **必要なツール**: `brew install gitleaks` / `pip install checkov`（未インストールの場合はスキップして続行します）
### Step 2: ガードレールの展開 (Governance)
組織ポリシー（ドメイン制限のマネージド制約 `iam.managed.allowedPolicyMembers` への移行、SA キーの作成・アップロード禁止など）を適用します。

1. **ディレクトリ移動**: `cd governance/org-policies/`
2. **初期化と適用**:
   ```bash
   terraform init -backend-config=backend.hcl
   terraform apply -var-file=terraform.tfvars
   ```

### Step 3: 基盤共通リソースの展開 (Foundation)
WIF（GitHub連携）、予算通知、死活監視（Uptime Check）などを構築します。

1. **ディレクトリ移動**: `cd governance/admin/foundation/`
2. **初期化と適用**:
   ```bash
   terraform init -backend-config=backend.hcl
   terraform apply -var-file=../terraform.tfvars
   ```

### Step 4: Project Factory の展開 (Factory)
各アプリケーション環境やサンドボックスを自動払い出しします。

1.  **`inventory.json` の編集**: `governance/admin/factory/inventory.json` を開き、作成したいアプリ名や GitHub リポジトリ名を設定します。
    *   💡 **重要**: `is_audit_host: true` は組織内で **必ず 1つのプロジェクトのみ** に設定してください。このアプリの `audit` 環境のプロジェクトに、週次セキュリティ監査（`weekly_check`）とサンドボックスの期限管理（`sandbox_lifecycle`）がデプロイされます。

#### 📝 inventory.json の設定サンプル
```json
{
  "apps": {
    "infra-audit": {
      "is_audit_host": true,
      "environments": ["audit"],
      "github_repo": "your-org/infra-repo"
    },
    "my-app": {
      "is_audit_host": false,
      "environments": ["stg", "prd"],
      "budget_amount": 50000,
      "github_repo": "your-org/my-app-repo"
    }
  },
  "sandboxes": {}
}
```
- `is_audit_host`: 組織に 1 つだけ `true` にします（管理チームが運用するプロジェクト）。通常のアプリは `false` です。
- `environments`: 必要な環境だけを指定します。

2.  **ディレクトリ移動**: `cd governance/admin/factory/`
3.  **初期化と適用**:
    ```bash
    terraform init -backend-config=backend.hcl
    terraform apply -var-file=../terraform.tfvars
    ```



## 運用フェーズの手順

運用に入った後は、変更したいファイルを修正して PR を作成し、必須チェックを通過して `main` にマージされると、`.github/workflows/platform-admin.yml` が自動で `terraform apply` します。

- **プロジェクトを追加したい**: `governance/admin/factory/inventory.json` を更新して PR を作成。
- **インフラ構成を変えたい**: コードを修正して PR を作成。`platform-admin.yml` が apply するのは、Foundation（`governance/admin/foundation`）と Project Factory（`governance/admin/factory`）の 2 つの構成だけです。
  - マージ時に自動で apply されるのは、変更検知の対象のパスが変わったときだけです。対象は、Foundation が `governance/admin/foundation/`・`modules/api_base`・`modules/billing_base`・`modules/monitoring_base`・`modules/security_base`、Project Factory が `governance/admin/factory/`・`modules/project_factory`・`modules/vpc_base` です（`.github/workflows/platform-admin.yml` 自体を変えたときは両方）。
  - `infra/modules/weekly_check`・`infra/modules/sandbox_lifecycle` は Project Factory から使われていますが、変更検知の対象ではありません。これらだけを変えたときは、マージ後に `platform-admin.yml` を、ブランチに `main` を選んで手動実行（workflow_dispatch）してください。ほかのブランチを選ぶと、apply のジョブはスキップされます。
  - 2 つの構成のどちらからも使われていないファイル（`governance/admin/` 直下のファイル、`modules/app_base`・`modules/function_base`・`modules/vpc_base`、`infra/` のほかのディレクトリなど）は、手動実行しても apply されません。

### ⚠️ プロジェクトを削除・変更したい場合
誤削除防止のため、通常のアプリプロジェクトには削除保護 (`PREVENT`) がデフォルトでかかっています。プロジェクトを削除する（またはアプリ名を変更する）には、以下の **2ステップ** が必要です。

1.  **保護の解除 (Unlock)**:
    `inventory.json` は **変更せず**、以下のコマンドを実行して全プロジェクトの保護状態を `DELETE` に更新します。
    ```bash
    terraform apply -var-file=../terraform.tfvars -var="deletion_policy=DELETE"
    ```
2.  **削除の実行 (Destroy)**:
    `inventory.json` から対象プロジェクトを削除し、再度コマンドを実行します。
    ```bash
    terraform apply -var-file=../terraform.tfvars -var="deletion_policy=DELETE"
    ```
    ※ ステップ1をスキップして JSON から削除すると、`deletion_policy` が `PREVENT` のままなので Terraform が削除を拒否し、エラーとなります。

## セキュリティ設計 (Security by Design)

- **IPO対応のガバナンス**: `owner` は誰にも付けません。`editor` は、管理プロジェクトの Runner SA と、stg/audit 環境・sandbox（dev 環境）の Manager SA にだけ付けます（`prd` の SA は Viewer のみ。付ける箇所では、Checkov の skip に理由を書いています）。Runner SA に付けるプロジェクト単位のシークレット参照権限は、`prd-`/`infra-` プレフィックスの IAM 条件（Conditions）で絞ります（GitHub App や Slack 通知用など一部のシークレットは、シークレット単位で個別に付与しています）。
- **SA キーの禁止**: WIF によるキーレス認証に加え、組織ポリシー `iam.disableServiceAccountKeyCreation` / `iam.disableServiceAccountKeyUpload` で SA キーの作成・アップロードを組織レベルで禁止しているため、長期間有効な SA キーを発行できません。
- **AI による自動レビュー**: コード変更はマージ前に AI検閲官（Gemini）が `AGENTS.md`・判例集に基づいて自動レビュー。判定は `RESULT: PASS` の明示一致を合格条件とします。審査基準（`AGENTS.md`・判例集）は PR の変更後ではなく base コミット時点のものを読み込むため、審査基準を緩める PR も、緩める前の基準で検閲されます。Vertex 障害時はリトライ＋モデル/リージョンのフォールバックで可用性を確保（別ベンダーは使用しません）。
    - **検閲不能時の挙動 (`STRICT_AI_VERIFY`)**: AIが検閲を実行**できない**場合（SDK欠落・Vertex APIエラー・想定外応答等）の扱いは環境変数 `STRICT_AI_VERIFY` で切り替えます。**OSS 既定は `false`（fail-open: 警告を出して続行）**で、導入のハードルを下げるための意図的な設定です。**本番運用では `true`（fail-closed: 検閲不能ならマージをブロック）を推奨**します。なお、AIが違反を**検知した**場合（`RESULT: FAIL`）は `STRICT_AI_VERIFY` の値に関わらず常にブロックされます（Draft PR を除く）。
- **WIF の厳格化**: 各リポジトリのブランチに対して最小権限の Service Account を紐づけ、ワイルドカード（*）による認証を禁止。
- **組織監査ログの一元管理**: 組織レベルのデータアクセス監査ログ（`ADMIN_READ`/`DATA_READ`/`DATA_WRITE`）の設定は、必要な権限を持つ Runner SA が apply する `governance/admin/foundation` だけで管理し、複数の Terraform 構成から同じ設定を書き換えて State が競合しないようにしています。

## AIとのフィードバックループ（判例を 2 つのファイルで管理）

AI検閲官の判定が厳しすぎる場合や、プロジェクト特有の例外を許可する場合は、コードを書く AI と AI検閲官のやり取りだけで基準を緩めず、人間が判断します。人間の判断は、監査証跡として全件残す用途と AI に読ませる用途で必要な形が違うため、以下の 2 つのファイルに分けて記録します。

1. **`logs/judgments.md`（IPO監査用の証跡）**
   - いつ誰がなぜ例外を許可したかという証跡を **Append-only** で全て残します。AIはこのファイルは読みません（コンテキストウィンドウの枯渇を防ぐため）。
2. **`logs/active_rules.md`（AIに読ませる判例集）**
   - トピック（例: Draft PRの例外処理など）ごとに最新の判断のみを **Upsert（上書き）** して書き込みます。行数が無限に増えないため、AIへのコンテキスト供給を軽量かつコンパクトに保ちながら、過去の「判例」を憲法より優先して適用させることができます。

> **このテンプレートでの使い方**: このリポジトリは `logs/` を同梱していません（`.gitignore` 対象）。AI検閲官（`scripts/pr_reviewer.py`）は、`logs/active_rules.md` を PR の base コミットから読みます。そのため、手元にあるだけのファイルは読まれません（例外として、GitHub API が一時的なエラー（429・5xx・通信例外）を返したときだけ、警告を出して PR 側の版を読みます）。判例を効かせるには、`git add -f logs/active_rules.md` で追跡し、PR でマージしてください（監査証跡の `logs/judgments.md` も一緒に追跡するのがおすすめです。公開リポジトリでは判断の内容も公開されます）。base にファイルが無いとき（404 など）は判例なしで審査し、Cloud Build のログに警告が出ます。

## 初期セットアップのヒント (Tips)

- **GitHub App (推奨):** サンドボックスの自動削除機能（`inventory.json` の更新）および GitHub Variables の自動同期に使用します。ガバナンスの観点から、特定のリポジトリにのみ権限を絞った GitHub App の利用を強く推奨します。

    - **必要な 3 要素**:
        - `App ID`: App の基本情報ページに記載されている数字。
        - `Private Key`: 生成・ダウンロードした `.pem` ファイルの中身（全文）。
        - `Installation ID`: App を Organization/Repository にインストールした際の URL 末尾にある数字。
    - **推奨される権限 (Repository permissions)**:
        - `Contents`: **Read & write** (`inventory.json` の自動更新用)
        - `Actions`: **Read & write** (削除ワークフローのトリガー用)
        - `Variables`: **Read & write** (プロジェクト作成時の変数自動同期用)
    - **設定方法**: `scripts/setup_secrets.sh` を実行し、上記 3 つの値を入力してください。

- **GitHub Fine-grained PAT (非推奨):** 以前のバージョンとの互換性のために残されていますが、近日中に廃止予定です。新規構築時は上記 GitHub App を使用してください。

### 💡 組織ポリシー設定で 409 エラー (Already Exists) が出た場合
既に Google Cloud 組織レベルで何らかのポリシーが設定されている場合、`governance/org-policies` の実行時に「リソースが既に存在する」というエラーが発生することがあります。その場合は、以下のコマンドで既存の設定を Terraform の管理下にインポートしてください。

```bash
# 例: ドメイン制限ポリシーのインポート
terraform import google_org_policy_policy.legacy_allowed_domains organizations/YOUR_ORG_ID/policies/iam.allowedPolicyMemberDomains
```
## Changelog

バージョンごとの変更履歴は [GitHub Releases](../../releases) を参照してください。

## 作者 (Author)

**shinkawa.misaki**

- **GitHub**: [shinkawamisaki](https://github.com/shinkawamisaki)
- **Email**: [shinkawa.misaki@gmail.com](mailto:shinkawa.misaki@gmail.com)

## ライセンス
Apache License 2.0
 
