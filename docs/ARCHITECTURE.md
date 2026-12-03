# GCP-base: 詳細アーキテクチャ設計ガイド

## 1. 職務分掌に基づく物理・論理隔離
本基盤はIPOを見据えた内部統制を支えるため、権限とデータをディレクトリ・Stateレベルで完全に分離しています。

- **Governance領域 (`governance/org-policies`)**: 
    - 組織全体のガードレール（憲法）を定義。
    - **特権 SA (`prd-org-policy-sa`)** が管理。
    - 台帳 (State) は `terraform/org-policies/` に隔離。
- **Admin領域 (`governance/admin`)**: 
    - 基盤プロジェクト、WIF、予算通知等の実務リソースを構築。
    - **通常 SA (`prd-terraform-runner-sa`)** が管理。
    - 台帳 (State) は `terraform/admin/state` で管理。

## 2. 最小権限マトリクス 

### 2.1 特権 SA
組織全体のセキュリティ設定を管理する、最も高い権限を持つ自動化主体です。
| 対象範囲 | ロール | 理由・目的 |
| :--- | :--- | :--- |
| 組織レベル | `roles/orgpolicy.policyAdmin` | マネージド制約を含む組織ポリシーの管理 |
| 組織レベル | `roles/resourcemanager.organizationViewer` | 組織構造の参照 |
| Adminバケット | `roles/storage.objectAdmin` (条件付) | 自身の State (Prefix) のみの読み書き |

### 2.2 通常 SA
日々のインフラ構築を担当する実務主体です。組織ポリシーを変更する権限は持ちません。
| 対象範囲 | ロール | 理由・目的 |
| :--- | :--- | :--- |
| 組織レベル | `roles/resourcemanager.projectCreator` | 新規プロジェクトの払い出し |
| 組織レベル | `roles/iam.securityAdmin` | 組織の監査ログ設定（`google_organization_iam_audit_config`）。組織の IAM ポリシーを変更できる強い権限（判例 IAM-001） |
| 組織レベル | `roles/logging.configWriter` | 組織の監査ログシンク（`google_logging_organization_sink`）の作成 |
| 組織レベル | `roles/securitycenter.notificationConfigEditor` | Security Command Center の通知設定（`google_scc_v2_organization_notification_config`） |
| 組織レベル | `roles/serviceusage.serviceUsageAdmin` | API の有効化 |
| 請求レベル | `roles/billing.user` | 予算・請求の紐付け |
| 請求レベル | `roles/billing.costsManager` | 予算アラートの設定・管理 (Foundation レイヤーで使用) |
| フォルダレベル | `roles/resourcemanager.folderAdmin` | Workloads/Sandboxes フォルダ内の構造管理 |
| フォルダレベル | `roles/resourcemanager.projectCreator` / `roles/resourcemanager.projectIamAdmin` | フォルダ配下のプロジェクトの作成と IAM 管理 |
| フォルダレベル | `roles/compute.admin` | VPC・Firewall 等のネットワーク構築 |
| フォルダレベル | `roles/storage.admin` | GCS バケットの管理 |
| フォルダレベル | `roles/pubsub.admin` / `roles/cloudfunctions.admin` / `roles/cloudscheduler.admin` | 週次監査・サンドボックスの期限管理などで使う Pub/Sub・Cloud Functions・Cloud Scheduler の構築 |
| フォルダレベル | `roles/serviceusage.serviceUsageAdmin` / `roles/iam.serviceAccountUser` | API の有効化と、Cloud Functions への SA の割り当て |
| 管理 PJ | `roles/resourcemanager.projectIamAdmin` | 管理プロジェクト内の IAM 管理 |
| 管理 PJ | `roles/editor` | 管理プロジェクト内のリソース作成 (Cloud Functions 等のデプロイ実務のため) |
| 管理 PJ | `roles/iam.serviceAccountAdmin` | 管理プロジェクト内の SA の作成・管理 |
| 管理 PJ | `roles/iam.workloadIdentityPoolViewer` / `roles/serviceusage.serviceUsageConsumer` | WIF プールの参照と API の利用 |
| tfstate バケット | `roles/storage.admin` | Terraform State の読み書き |

> **注記:** Runner SA (`prd-terraform-runner-sa`) の組織・フォルダレベル権限は、`bootstrap.sh` による初期セットアップ時に一度だけ付与されます。これらは、日々の `governance/admin` 配下の Terraform コードでは管理・変更の対象としません。これにより、**「強力な特権を日々の運用コードから物理的に隔離する」**という職務分掌を担保しています。

### 2.3 アプリプロジェクト用 SA
各アプリプロジェクトごとに作成される、環境別のデプロイ主体です。
| 環境 | ロール | 理由・目的 |
| :--- | :--- | :--- |
| `stg` / `audit` | `roles/editor` | 検証・監査環境での迅速なリソース構築・変更 |
| `prd` | `roles/viewer` | 本番環境での誤操作防止（※デプロイは管理 SA への委譲により実行） |

### 2.4 特権委譲デプロイ
本番環境（prd）へのデプロイには、プロジェクト固有の SA ではなく、管理プロジェクトの `Runner SA` を使用します。これにより、本番環境への変更操作を中央で厳格に監査・制御する「Handover 戦略」を実現しています。

### 2.5 動的 WIF バインディング
`inventory.json` に記載された GitHub リポジトリ名に基づき、リポジトリ単位で SA の使用許可を動的に制限します。ワイルドカードを排した「1リポジトリ 1SA」の原則を自動で構成します。

### 2.6 ビルド・デプロイ権限 
サーバーレス関数やコンテナのデプロイを成功させるため、管理プロジェクトの Cloud Build サービスエージェントに対して、各アプリプロジェクトへの以下の最小権限を自動付与しています。
| ロール | 理由・目的 |
| :--- | :--- |
| `roles/logging.logWriter` | ビルドログの書き込み |
| `roles/artifactregistry.admin` | イメージのプッシュ・管理 |
| `roles/cloudfunctions.admin` | Cloud Functions (Gen2) のデプロイ |
| `roles/run.admin` | Cloud Run サービスの管理 |

## 3. ガードレール設計
本基盤では、レガシーなドメイン制限 (`iam.allowedPolicyMemberDomains`) を無効化（Allow All）し、より詳細かつ厳格な制御が可能な **マネージド制約** に一本化しています。

- **`iam.managed.allowedPolicyMembers`**: 
    - 組織メンバーおよび、特定の Google 公式サービスアカウント（予算通知等）のみを例外として許可。
    - `enforce = TRUE` により、意図しないドメインの SA 追加を物理的に遮断します。
- **`iam.disableServiceAccountKeyCreation` / `iam.disableServiceAccountKeyUpload`**:
    - サービスアカウントキーの新規作成・外部鍵の持ち込みを組織レベルで禁止。
    - 本基盤は WIF による完全鍵レス運用（リポジトリ内に SA キーはゼロ）であり、このポリシーは「手動でのキー発行」という唯一の抜け道を塞ぎ、鍵レス設計を**不可逆な統制**に昇格させます。長命クレデンシャルの排除は PII 取扱・IPO 監査（アクセス経路の説明責任）の基本要件です。既存運用が鍵レスのため副作用はなく、例外が必要な場合はフォルダ単位の override で限定許可し `logs/judgments.md` に記録します。

## 4. 堅牢性と Security by Design

### 4.1 シークレットの最小権限アクセス (Secret Manager)
Runner SA が管理プロジェクト内のすべてのシークレットを読み取れるわけではありません。IAM Condition を活用し、特定の接頭辞を持つシークレットのみにアクセスを制限しています。
- **許可対象**: `prd-` または `infra-` で始まるシークレット名（例: `infra-datadog-api-key` 等）。
- **目的**: 開発環境や他システムの機密情報への不要なアクセスを遮断する、多層防御（Defense in Depth）の実装。

### 4.2 誤削除防止ロック
Project Factory を通じて作成された本番（prd）および検証（stg）プロジェクトには、自動的に **Lien (削除防止ロック)** が付与されます。
- **機能**: Terraform やコンソールからの誤った「プロジェクト削除」操作を物理的に拒否します。
- **解除**: 削除が必要な場合は、明示的にロックを解除するステップを挟むことで、人為的ミスによる大規模障害を防止します。

## 5. リアルタイム予算統制
- **グローバル SA 利用**: 予算通知には実在するグローバル SA (`billing-budget-alert@system.gserviceaccount.com`) を使用し、ドメイン制限下でも確実な通知を実現。
- **反映待ちの実装**: GCP 内部の非同期なプロビジョニングを考慮し、各種リソース間に `time_sleep` (120s~180s) を挟むことで、構築の再現性を担保しています。

## 6. ログ集約と AI 監査
本基盤には、Gemini 2.5-flash を活用した自律型のセキュリティ監査ボット (`weekly_check`) が組み込まれています。
- **フォルダ横断スキャン**: 特定のプロジェクトだけでなく、指定したフォルダ（Workloads, Sandboxes 等）配下の全プロジェクトを自動で列挙し、ファイアウォール全開放や公開バケットなどのリスクを検知。
- **高度なリスク検知**: IAP (Identity-Aware Proxy) を介さない SSH 直接露出の検知や、重要サービスの監査ログ設定状況を精査。
- **AIによる客観的な要約**: 検出された大量のログから「今すぐ対応すべき Top5」を Gemini が選別し、Slack に客観的なトーンで通知。
- **鍵レス認証（最小権限）**: AI 要約は **Vertex AI** を ADC（監査 SA の `roles/aiplatform.user`）で呼び出し、長命な Gemini API キーを排除。資格情報そのものを持たないため、VPC-SC / データレジデンシー / Cloud Audit Logs といった組織統制（IPO 監査・最小権限）にも準拠します。
- **証跡保存**: 監査結果は GCS バケットに Markdown 形式で保存され、後からの監査対応（IPO 審査等）にも利用可能。

### 6.1 PR時のAI自動検閲 (Cloud Build PR Reviewer)
設計思想（プロジェクト憲法）から逸脱した変更を未然に防ぐため、PR（Pull Request）作成時に Cloud Build 上で自律的に動作する AI検閲官（`scripts/pr_reviewer.py`）を提供しています。AI 検閲官は **Vertex AI を ADC で呼び出す鍵レス構成**で、API キーを持ちません。
- **設計思想との整合性チェック**: Gemini が `AGENTS.md` と PR の差分を比較し、職務分掌や最小権限の原則に反する変更を検知します。不合格の場合は PR に「AI検閲官からのアドバイス」として自動コメントします。
- **フェイルクローズ判定（`STRICT_AI_VERIFY=true` のとき。未指定時の既定は `false` で、その場合は警告を出して続行）**: 判定は「`RESULT: PASS` の明示一致」を合格条件とし、PASS/FAIL のいずれにも一致しない出力は「検閲不能」として **error でマージをブロック**します（従来の「`RESULT: FAIL` を含まなければ合格」という否定形判定は、プロンプトインジェクションや形式逸脱時に合格側へ倒れるため廃止）。PR の diff は `<diff>` デリミタで囲み、diff 内に埋め込まれた指示を実行しないようプロンプトで明示します（プロンプトインジェクション対策）。
- **審査基準は base コミットから読む（自己参照の遮断）**: 検閲基準（`AGENTS.md` / `logs/active_rules.md`）を PR 適用後ではなく **PR の base コミット**から取得します。これにより「ルール自体を骨抜きにする PR」を“骨抜き前のルール”で審査でき、ルール削除を同じ diff で見逃す自己参照の穴を塞ぎます（diff 自体は従来どおり PR から取得）。
- **Draft PR の扱い（判例 DX-001）**: Draft PR は FAIL でもブロックせず、Status Check を **Pending**（非ブロック）とします。Success にすると draft→ready 転換時に再検閲が走らず FAIL のまま通過できてしまうため、Pending とすることで「Ready for Review 時点から厳格にブロックする」を技術的に強制します。
- **可用性の多層化（判例 OPS-008）**: fail-closed ゲートが Vertex 障害時にマージを止め続けないよう、①同一構成リトライ（バックオフ付き）→ ②フォールバックモデル（`gemini-2.5-pro`）→ ③フォールバックリージョン（`global`）の順に**同一 ADC の範囲で**自動切替します。**別ベンダーの AI は使いません**（writer=Claude / reviewer=Gemini の独立性維持・新規資格情報を増やさないため）。全構成が失敗した場合のみ STRICT 契約に到達し、長時間障害は break-glass 手順（管理者バイパス＋証跡＋復旧後の再検閲）で対応します。
- **逆引き仕様書の自動生成とGCS保存**: 承認（PASS）された変更については、AI が「誰が、何のために、どのような変更をしたか」を説明する逆引き仕様書を自動生成し、Gitリポジトリの肥大化を防ぐため直接 GCS バケット (`gs://[PROJECT_ID]-changelog-store`) にアップロードし、IPO 審査の確実な証跡とします。
- **判例集の参照**: AI検閲は `AGENTS.md`（憲法）に加え `logs/active_rules.md`（人間が下した判断の判例集）を読み込み、過去の例外や判断を憲法より優先して適用します。
- **Datadog 連携**: AI による検証の成否を Datadog へ送信します。`result` / `category`（IAM・SECRET・NETWORK 等）/ `author` / `is_draft` 等のリッチなタグが付与されます（`DATADOG_ENABLED=false` で無効化可能）。
- **Checkov (CIS GCP)**: `governance/` および `modules/` に対して CIS Google Cloud Platform Foundation Benchmark を適用。IAM・ネットワーク・削除保護等の客観的チェックはツールに委譲し、AIは設計判断に集中します。例外（Handover 戦略の editor 等）はグローバル除外ではなく該当リソースへのインライン skip に限定し、新規の過剰権限付与が再び検知される状態を維持します。

## 7. ガバナンスの強制
個別のプロジェクト設定に依存せず、組織全体で一律のガードレールを適用しています。
- **データアクセスログの一括有効化**: 組織レベルで IAM, Secret Manager, Storage の監査ログ（`ADMIN_READ` / `DATA_READ` / `DATA_WRITE`）を強制有効化し、IPO 審査に耐えうるトレーサビリティを確保。
    - **所有権の一本化（判例 IAM-001）**: 組織監査ログ（`google_organization_iam_audit_config`）は、組織レベル `setIamPolicy` 権限（`roles/iam.securityAdmin`）を持つ **Runner SA 管轄の foundation/security_base** で一元管理します。以前は `governance/org-policies`（org-policy SA 管轄）にも同一宣言があり、(組織,サービス) authoritative な本リソースを 2 つの State が取り合っていたため撤去しました。特権 SA（`prd-org-policy-sa`）には組織 `setIamPolicy` を**与えません**（与えると自己昇格でき、§1 の物理隔離を壊すため）。
- **鍵レス統制の不可逆化**: 上記 §3 のとおり SA キーの作成・アップロードを組織ポリシーで禁止し、WIF による鍵レス運用を組織レベルで強制します。
- **最小権限のビルド環境**: 監査ボットや予算通知ボット等、すべての運用系 Cloud Functions のデプロイにおいてデフォルトの強力なサービスアカウントを排除し、特定リポジトリに限定した専用ビルド SA を採用。ビルド SA の GCS 読み取りは `gcf-v2-sources-` 等の必要バケットに限定する IAM Condition を付与し、tfstate 等の高価値バケットへの到達を防ぎます。

## 8. ネットワーク設計思想
本プロジェクトでは、単一の共有 VPC (Shared VPC) による中央集権的な管理ではなく、**「プロジェクトごとに独立したカスタム VPC」** を構築する分散型のネットワーク構成を推奨・実装しています。

- **被害半径の最小化**:
  プロジェクト単位で VPC を物理的に分離することで、特定プロジェクトにおける設定ミスや脆弱性が他のプロジェクト（特に PII を扱うプロジェクト）へ波及するリスク（横移動：Lateral Movement）を構造的に排除しています。
- **ガバナンスの自動化とセルフサービス**:
  標準化された Terraform モジュール (`vpc_base`) を通じて、安全性が担保されたネットワーク環境をオンデマンドで払い出すことが可能です。これにより、中央のインフラチームを作業ボトルネックにすることなく、統制とスピードを両立します。
- **監査の透明性**:
  プロダクト間の通信路がデフォルトで存在しない「疎結合」な状態を維持することで、内部統制におけるネットワーク境界の説明を容易にし、高い監査耐性を確保しています。

## 9. 運用管理の分離
本プロジェクトでは、運用管理の効率化とリスク低減のため、Admin 領域を **「Foundation（基盤）」** と **「Factory（工場）」** の 2 つの State に物理分離しています。

- **リスクの隔離 (Risk Isolation)**:
  WIF や権限管理などの「めったに変更しないが、壊れると全デプロイが止まる重要リソース (Foundation)」と、プロジェクトの追加・削除といった「頻繁に変更されるリソース (Factory)」を分離しています。これにより、日々のプロジェクト払い出し作業が重要基盤の設定を誤って損なうリスクを物理的に排除しています。
- **デプロイの高速化とスケーラビリティ**:
  プロジェクト数が増加しても、Factory 側の State のみをリフレッシュ・更新することで、デプロイ時間を短縮し、開発スピードを維持します。
- **職務分掌の強化**:
  将来的に「基盤を管理するチーム」と「プロジェクトの発行を承認するチーム」を明確に分けるための構造的土台を提供します。

## 10. ワークフロー構成

運用負荷の軽減と開発者体験 (DX) 向上のため、GitHub Actions ワークフローを「基盤管理用」と「アプリ雛形用」に物理分離しています。

- **基盤管理ワークフロー (Platform Tier)**:
  `.github/workflows/platform-*.yml` として集約。インフラチームが基盤全体の統制、プロジェクトの払い出し、組織ポリシーの適用に使用します。

## 11. 通知アーキテクチャとチャンネル設計 (Notification Strategy)

本基盤では、情報の重要度と対象読者に応じて Slack 通知を以下の 5 つのチャンネルに分離することを推奨しています。これらは Secret Manager 内の各シークレットに Webhook URL を設定することで有効化されます。

| シークレット名 | 推奨チャンネル | 内容・役割 |
| :--- | :--- | :--- |
| `infra-deploy-slack-webhook` | `#gcp-infra` | **インフラ構築**: GitHub Actions (Factory) によるプロジェクトの新規作成、削除、設定変更の実行サマリー。 |
| `infra-sandbox-slack-webhook` | `#gcp-sandbox` | **開発者支援 / 期限管理**: サンドボックス払い出し時のデプロイガイド配信、および削除期限のカウントダウン警告・削除報告。 |
| `infra-audit-slack-webhook` | `#gcp-security` | **AI セキュリティ監査**: `weekly_check` による週次監査レポート。Gemini 2.5-flash によるリスク要約。 |
| `infra-billing-slack-webhook` | `#gcp-billing` | **コスト管理**: プロジェクトごとの予算超過（50%, 90%, 100%）および予測ベースの即時アラート。 |
| `infra-ops-slack-webhook` | `#gcp-ops` | **基盤運用**: システムの異常検知、GitHub Actions のエラー、その他全般的な基盤管理通知。 |
| `infra-datadog-api-key` | N/A | **監視基盤**: Datadogへのメトリクス送信（検証結果など）に使用するAPIキー。Runner SA等に読み取り権限を付与。 |

> **注記**: 初期構築時など、全ての情報を一箇所で把握したい場合は、同一の Webhook URL を全てのシークレットに設定することも可能です。

### 11.1 通知イベント・マトリクス

運用上、どのイベントがどのチャンネルに通知されるかの詳細を以下に示します。

| 推奨チャンネル | 通知タイミング（トリガー） | 主な内容 |
| :--- | :--- | :--- |
| **`#gcp-infra`** | インベントリ更新完了時 | 新規プロジェクト作成報告、設定（予算等）の変更通知。 |
| **`#gcp-sandbox`** | 毎日 7:00 (JST) | 期限が近いプロジェクトの警告（あと3日〜）、本日削除分の最終予告。 |
| | プロジェクト物理削除時 | 台帳からの削除完了報告。 |
| | 新規払い出し時 | **開発者向け設定ガイド (YAML)** の配信。 |
| **`#gcp-security`** | 毎週月曜 09:00 (JST) | セキュリティ監査レポート、Gemini によるリスク要約。 |
| **`#gcp-billing`** | 予算しきい値到達時 | 予算の 50%, 90%, 100% 到達時の即時アラート。 |
| **`#gcp-ops`** | システム異常発生時 | 基盤管理ワークフローの失敗、ボットの実行エラー。 |

## 12. プロビジョニング・シーケンス（依存関係の連鎖）

本基盤は、リソースの生成順序を `depends_on` を用いて厳密に制御しています。これは、GCP における「権限の伝播ラグ」や「リソースの存在前提」を確実にクリアするためです。

### 12.1 依存関係の可視化

```mermaid
graph TD
    subgraph "Layer 1: Foundation"
        F[Foundation State] -->|WIF/Network/Storage| A
    end

    subgraph "Layer 2: Factory Engine"
        A[App Projects 作成] -->|物理プロジェクトの確定| B[Sandbox Projects 作成]
    end

    subgraph "Layer 3: Infrastructure Bots"
        A -->|depends_on| C[Weekly Security Check]
        A -->|depends_on| D[Sandbox Lifecycle Bot]
        C -->|監査| A
        D -->|スキャン| B
    end

    subgraph "Layer 4: Access Control"
        C -->|Secret Access| E[Secret Manager]
        D -->|Token Access| E
    end
```

### 12.2 順序を守るべき理由

| 順序 | モジュール | 依存理由 |
| :--- | :--- | :--- |
| 1 | `project_factory_apps` | 全ての基盤となる実務プロジェクトを定義します。 |
| 2 | `project_factory_sandboxes` | アプリプロジェクトの作成完了後に開始されます。 |
| 3 | `weekly_check` | **重要**: プロジェクトが物理的に存在し、APIが有効化されていないとスキャン時に 404/403 エラーとなるため、`project_factory_apps` の完了を待機します。 |
| 4 | `sandbox_lifecycle` | 削除対象のフォルダやプロジェクトをスキャンするため、上位のプロジェクト作成完了後にデプロイされます。 |

> **注意**: これらの依存関係（`depends_on`）を削除すると、クリーンな状態からのデプロイ（初回の `terraform apply`）時に、リソースの未完成によるエラーが発生する可能性が高くなります。

## 13. ログ保存戦略とトレーサビリティ (Logging & Traceability)

本基盤では、IPO 審査や内部統制で求められる「証跡の完全性」を担保するため、以下のログ保存戦略を採用しています。

### 13.1 ログの集約と保持

| ログの種類 | 保存場所 | 保持期間 | 備考 |
| :--- | :--- | :--- | :--- |
| **監査ログ (Audit Logs)** | GCS Bucket | 365日 | IAM操作、Secretアクセス、Storage操作等の「誰が何をしたか」の記録。 |
| **インフラ変更ログ** | GCS / GitHub | 365日 | Terraform による基盤変更の履歴と実行結果。 |
| **セキュリティ監査結果** | GCS Bucket | 365日 | `weekly_check` ボットによる週次レポート (Markdown形式)。 |
| **アプリ実行ログ** | Cloud Logging | 30日〜 | Cloud Run / Functions 等の実行ログ。 |

### 13.2 証跡の保護（Security by Design）

*   **ライフサイクル管理**: GCS バケットに集約されたログは、Terraform で定義された `log_retention_days`（デフォルト 365日）に基づき、ライフサイクルルールによって自動的に管理されます。
*   **改ざん防止**: ログ集約用バケットは、管理者であっても直接の削除を制限する運用を推奨し、監査証跡としての信頼性を維持します。
*   **組織レベルの強制**: 組織レベルのシンク（Sink）を使用することで、個別のプロジェクトでログ出力を停止することを防ぎ、全プロジェクトの操作を漏れなく捕捉します。

---
## ライセンス
MIT License
