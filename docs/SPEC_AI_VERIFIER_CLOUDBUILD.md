# AI検閲官 (Cloud Build版) 実装仕様書

本ドキュメントは、ローカルの `pre-commit` フックで動作していたAIコードレビューを、Cloud Build 上で動く AI検閲官（`scripts/pr_reviewer.py`。Status 名は `AI-Verifier`）による非同期のPRフィードバックループへ移行するための**実装・コーディング用仕様書**です。AIエージェント（Cline等）がこのドキュメントを読み、迷いなくコードを生成・修正できるレベルの具体性を持ちます。

## 1. 移行のスコープと目標

*   **対象**: `scripts/cross_verify.sh` および関連する検証ロジック。
*   **移行先**: Dockerコンテナ化され、Cloud Build上で動作するPythonアプリケーション。
*   **トリガー**: GitHubのPull Request作成・更新時。
*   **主要な変更点**:
    *   ローカルでの `git diff` から、GitHub PRの差分取得へ変更。
    *   ターミナルへの出力から、GitHub PRへの自動コメント（Suggestion含む）へ変更。
    *   Bashスクリプトから、保守性の高いPythonスクリプトへの完全移行。

### 1.1 アーキテクチャ進化の背景と理由

本仕様は、初期構想から実践的な運用を見据えて以下の3点で設計がシフトしています。

1. **実行環境の「クラウド化・標準化」**
   * **最初**: 開発者のローカルPCで動く `pre-commit`（スクリプト）想定。
   * **最終**: Cloud Build + Docker によるCI/CD統合。
   * **理由**: 自律型AIは、自分のローカル環境でスクリプトを回避したり書き換えたりするリスクがあります。クラウド側（CI）でコンテナを動かして検閲し、その結果（`AI-Verifier`）を必須チェックにすることで、AIがローカルの操作では回避できないようにしました。
2. **主な監視対象を、人のミスから AIエージェントによる権限変更に切り替え**
   * **最初**: 人間のエンジニアの「うっかりミス」を防ぐためのチェック。
   * **最終**: AIエージェントが勝手に権限を広げないか監視する「AI検閲官」。
   * **理由**: 人間のエンジニアがレビューできない間に、AIエージェントが「動かすこと」を優先して必要以上に広いIAM権限を付与するのを防ぐため、より「セキュリティ・統制」に特化した役割に変更しました。
3. **「証跡の保存先」をコストと実用性で見直し**
   * **最初**: ログや変更記録（`pr_reviewer.py` のログでは「逆引き仕様書」と表示）を Datadog に保存（案）。
   * **最終**: PRへの自動コメント ＋ GCS（Google Cloud Storage）への保存。（※Datadogへの保存もオプションとして選択可能）
   * **理由**: プレシリーズAの段階でDatadogに長文ドキュメントを貯めるとコストが高すぎるため、開発者がすぐ見られる「PRコメント」と、監査法人が後で確認できる「GCS」に分けることで、現実的かつ安価な構成にしました。Datadogを使う実装部分もオプションとして残しており、将来的な要件に応じて選べるようにしています。

## 2. 変更・新規作成が必要なファイル一覧

| ファイルパス | アクション | 概要 |
| :--- | :--- | :--- |
| `docker/ai-verifier/Dockerfile` | 新規作成 | AI検閲官の実行環境（Python 3.11ベース） |
| `docker/ai-verifier/requirements.txt` | 新規作成 | 依存ライブラリ（`google-genai`(Vertex AI), `requests`, `datadog` 等） |
| `scripts/build_ai_verifier.sh` | 新規作成（2026-06） | 上記イメージを `infra-tools/ai-verifier:latest` に build & push するブートストラップ（鶏と卵の解消。詳細は §3.5） |
| `scripts/pr_reviewer.py` | 新規作成 | AI検閲官のメインロジック（`cross_verify.sh` のPython移植版） |
| `cloudbuild-pr.yaml` | 新規作成 | PR時に発火するCloud Buildのパイプライン定義 |
| `governance/admin/foundation/build.tf` | 修正/追記 | Artifact Registry, Cloud Build Trigger, IAM権限の定義 |
| `governance/admin/foundation/secrets.tf` | 修正/追記 | GitHub Token等のシークレット定義 |
| `.githooks/pre-commit` | 修正 | `cross_verify.sh` の呼び出しを削除（フォーマッタ等は残す） |
| `prompts/reviewer_prompt.txt` | 新規作成（2026-06） | 検閲プロンプト本体（本番と eval が同一ファイルを参照・base コミットから読む審査基準） |
| `evals/` | 新規作成（2026-06） | AI検閲官の回帰テスト（promptfoo・ゴールデンセット。運用は `evals/README.md`） |
| `scripts/run_evals_ci.sh` | 新規作成（2026-06） | 検閲基準を変更する PR でのみ eval を実行し、全ケース合格しないと Cloud Build のビルドを失敗させる CI 用スクリプト |

## 3. 各コンポーネントの実装詳細

### 3.1 Docker環境 (`docker/ai-verifier/`)

*   **ベースイメージ**: `python:3.11-slim`
*   **インストールパッケージ**: `git`, `jq` (OSパッケージ)
*   **Pythonパッケージ**:
    *   `google-genai` (Vertex AI バックエンド経由の Gemini 呼び出し / ADC 認証・API キー不要)
    *   `requests` (GitHub API呼び出し用)
    *   `datadog` / `ddtrace` (メトリクス送信・オブザーバビリティ)

### 3.2 メインロジック (`scripts/pr_reviewer.py`)

現在の `cross_verify.sh` の後継となるPythonスクリプトです。Cloud Build環境で実行されます。

**環境変数**:
*   `PROJECT_ID`: GCPプロジェクトID
*   `GITHUB_TOKEN`: GitHub API操作用トークン
*   `REPO_FULL_NAME`: リポジトリ名（例: `shinkawamisaki/project-23378`）
*   `PR_NUMBER`: プルリクエスト番号
*   `COMMIT_SHA`: 対象コミットハッシュ
*   `DATADOG_ENABLED`: `true` で Datadog メトリクス送信を有効化（デフォルト: `false`）
*   `DATADOG_API_KEY`: Datadog API キー（`DATADOG_ENABLED=true` 時のみ必要）
*   `VERTEX_LOCATION` / `GEMINI_MODEL`: 主構成（デフォルト: `asia-northeast1` / `gemini-2.5-flash`）
*   `VERTEX_FALLBACK_LOCATION` / `GEMINI_FALLBACK_MODEL`: 障害時フォールバック構成（デフォルト: `global` / `gemini-2.5-pro`）

**処理フロー**:
1.  **差分取得**: GitHub API を使用してPRの差分を取得。
    *   **GitHub API エラー時の扱い**: PR 情報・diff 取得で 401/403・5xx・通信例外が起きた場合は「検閲不能」として `STRICT_AI_VERIFY` の設定に従う（true なら error でブロック・exit 2、false〔このテンプレートの既定〕なら skipped として success・exit 0）。判定が出た後の PR コメント投稿の失敗は検閲不能ではないので、警告だけ出して判定を変えない（FAIL は failure・exit 1、Draft の FAIL は pending、PASS は success）。401/403 時は「トークン失効・権限不足の可能性。PR レビュー用の GitHub トークンをローテーション」と原因を示す短いメッセージのみを出し、シークレット名・スタックトレース・トークン値は出さない（憲法〔`AGENTS.md`〕§5）。ローテーションするのは本書 §3.4 の PR レビュー用 GitHub トークン（手順も §3.4）。Commit Status の更新も同じトークンを使うため失敗し得るが、その場合も警告を出すだけで、判定と終了コードは変えない。このとき今回の判定の `AI-Verifier` Status は付かない。GitHub は context ごとに最新の Status で判定するため、同じコミットに以前の `AI-Verifier` の success が残っていると、その success で必須チェックが通ることがある（今回の判定は Status に反映されていない）。以前の success がなければ、必須チェックでマージが止まる。どちらの場合もマージは保留し、PR レビュー用 GitHub トークンをローテーションして Cloud Build を再実行し、Status と実行結果を確認してからマージする。
2.  **機密情報のマスク**: 正規表現によるパスワード・IPのマスク。
3.  **AIプロンプト構築**: 検閲プロンプト本体（`prompts/reviewer_prompt.txt`）に `AGENTS.md`（憲法）と `logs/active_rules.md`（判例集）と差分を埋め込む。判例集は upsert 運用で行数が一定に保たれる。プロンプトでは、判例を憲法より優先するよう指示する。プロンプトを外部ファイル化しているのは、回帰テスト（`evals/` promptfoo）と本番が**同一のプロンプト**のファイルを読むことで、本番のプロンプトだけが変わり、eval が古いプロンプトを検証し続けることを防ぐため。プロンプト本体も審査基準の一部として `AGENTS.md` と同様に **base コミットから読む**（プロンプトを緩める PR も、変更前のプロンプトで検閲される。取得できないときは `STRICT_AI_VERIFY` の設定に従う）。
    *   **審査基準は base コミットから読む**: 検閲基準（`AGENTS.md` / `active_rules.md`）は PR 適用後ではなく **PR の base コミット**（GitHub Contents API、`base.sha` 固定）から取得する。ルールを緩める・削除する PR も変更前のルールで審査されるため、PR の中でルールを消して、その PR 自身の違反を見逃させることはできない。判例集の更新 PR も、未承認の新判例を自らの正当化根拠に使えない（承認は人間が `judgments.md` で行う）。diff 自体は従来どおり PR から取得するため変更内容は審査される。base 取得は PR 内容に左右されない（攻撃者が失敗を引き起こせない）ため、一時的な API エラー時のみ警告付きで head 版へフォールバックして可用性を保つ。base SHA を特定できない場合は検閲不能として `STRICT_AI_VERIFY` の設定に従う。
4.  **Gemini 呼び出し (Vertex AI 経由)**: `gemini-2.5-flash` を使用（`google-genai` + ADC 認証。API キー不要）。
    *   **可用性の多層化（判例 OPS-008）**: fail-closed ゲートは Vertex 障害時にマージを止めるため、①同一構成でリトライ（一時的な 429/503 を吸収、バックオフ付き）→ ②フォールバックモデル → ③フォールバックリージョン、の順に同一 ADC の範囲で自動切替する。**別ベンダーのモデルは使わない**（writer=Claude / reviewer=Gemini の独立性維持・資格情報を増やさないため）。全構成が失敗した場合のみ `STRICT_AI_VERIFY` の設定に従う（true なら error でブロック）。長時間障害時の緊急マージは break-glass 手順（本書「障害時運用」セクション）による。
5.  **結果解析とGitHubフィードバック**:
    *   **ノイズ管理**: 既存のボットコメントが存在する場合は Update する（新規投稿でタイムラインを汚さない）。
    *   **Draft PRの扱い**: Draft状態ではFAIL判定でもブロックしない（`logs/judgments.md` 判例 DX-001 参照）。Status Check は Success ではなく **Pending** とする。Draft はマージ不可のため Pending にしても作業は止まらない。Success にすると draft→ready 転換時に再検閲が走らず（GitHub は ready_for_review で synchronize を発火しない）FAIL のまま必須チェックを通過できてしまう。Pending なら、Ready for Review にした後、再実行で Success になるまでマージできない。
    *   **想定外出力のフェイルクローズ**: AI応答が `RESULT: PASS` / `RESULT: FAIL` のいずれにも一致しない場合は「検閲不能」として扱い、`STRICT_AI_VERIFY` の設定に従う（true なら error でブロック）。従来の「FAILを含まなければ合格」という判定は、プロンプトインジェクションや出力形式の崩れがあると合格になってしまうため廃止。diff は `<diff>` デリミタで囲み、diff 内に含まれる指示を実行しないようプロンプトで明示する。
    *   **PASSの場合**: 既存コメントを「✅ AI検閲を通過しました」に更新し Status Check を Success に。
    *   **FAILの場合（Ready for Review時）**: 指摘事項・修正案（Suggested Changes）をPRコメントに更新/投稿。Status CheckをFailureにしてマージをブロック。AIは `CATEGORY: IAM|SECRET|NETWORK|HARDCODING|POLICY|OTHER` を出力し、Datadogタグとして使用する。
6.  **変更記録の生成**: PASSした場合、Geminiに変更記録を生成させ GCS (`gs://[PROJECT_ID]-changelog-store/`) へアップロード。
7.  **Datadogメトリクス送信**: `DATADOG_ENABLED=true` の場合のみ送信。メトリクス名 `gcp.ai_verifier.review`、タグは `result` / `category` / `author` / `is_draft` / `repo` / `pr_number`。

### 3.3 Cloud Build パイプライン (`cloudbuild-pr.yaml`)

PRトリガーで実行される定義ファイルです。

```yaml
steps:
  - name: 'asia-northeast1-docker.pkg.dev/$PROJECT_ID/infra-tools/ai-verifier:latest'
    entrypoint: 'python'
    args: ['scripts/pr_reviewer.py']
    secretEnv: ['GITHUB_TOKEN', 'DATADOG_API_KEY']
    env:
      - 'PROJECT_ID=$PROJECT_ID'
      - 'PR_NUMBER=$_PR_NUMBER'
      - 'REPO_FULL_NAME=$REPO_FULL_NAME'
      - 'COMMIT_SHA=$COMMIT_SHA'
      # Datadog に送らない場合は false にする（このテンプレートの設定は true。未指定時の既定は false）
      - 'DATADOG_ENABLED=true'

  # 2. AI検閲官の回帰テスト（検閲基準を変更する PR でのみゴールデンセット eval を
  #    実行し、全ケース合格しないとビルドを失敗させる。詳細は evals/README.md）
  - name: 'node:20'
    entrypoint: 'bash'
    args: ['scripts/run_evals_ci.sh']
    secretEnv: ['GITHUB_TOKEN']
    env:
      - 'PROJECT_ID=$PROJECT_ID'
      - 'PR_NUMBER=$_PR_NUMBER'
      - 'REPO_FULL_NAME=$REPO_FULL_NAME'

availableSecrets:
  secretManager:
    - versionName: projects/$PROJECT_ID/secrets/github-token-pr-reviewer/versions/latest
      env: 'GITHUB_TOKEN'
    - versionName: projects/$PROJECT_ID/secrets/infra-datadog-api-key/versions/latest
      env: 'DATADOG_API_KEY'
```

### 3.4 インフラリソース定義 (`governance/admin/foundation/`)

Terraformで以下のリソースを構築（または追記）します。

1.  **Artifact Registry**: `ai-verifier` コンテナイメージの保存先 (`infra-tools` リポジトリ等)。
2.  **Secret Manager**:
    *   `github-token-pr-reviewer`: GitHub PRにコメントを書き込むための権限（`repo`）を持ったPAT（Personal Access Token）。
        *   **ローテーション手順**（失効・権限不足で 401/403 が出たとき。§3.2 の「GitHub API エラー時の扱い」も参照）:
            1. GitHub で、同じ権限（`repo`）の PAT を新しく発行する。対象のリポジトリを持つ organization が SAML SSO を使っている場合は、発行した PAT をその organization 向けに SSO 認可する（認可しないと、再実行しても 401/403 のままになる）。
            2. `scripts/setup_secrets.sh` を実行し、この PAT の入力欄だけに新しい値を貼り付ける（ほかの欄は空のまま Enter でスキップできる。値は画面に出ない）。登録すると新しいバージョンが追加される。
            3. 当該 PR の Cloud Build トリガーを再実行する。
            4. `AI-Verifier` の Status の説明が `AI verification passed` で、更新時刻が今回の再実行のものであることを確認してから、マージする。このテンプレートの既定（`STRICT_AI_VERIFY=false`）では、検閲できなかったときも Status は success になり、説明が `AI verification skipped (...)` になる。新しい PAT が無効なときは、Status の更新にも同じ PAT を使うので更新できず、古い Status が残るか、Status が付かない（Cloud Build のログに `[WARN] Commit Status` が出る）。Cloud Build の成功だけでは PASS と判断せず、`skipped` のときや、ログに `[WARN] Commit Status` が出ているときは、マージを保留する。
            5. 古い PAT を GitHub で失効させる。
3.  **Cloud Build Trigger**:
    *   対象リポジトリのPRイベント（作成・更新）で発火。
    *   代入変数（Substitutions）として `_PR_NUMBER` 等を渡す設定。
    *   （※GitHub App連携が前提）
4.  **IAM権限 (Cloud Build Service Account)**:
    Cloud BuildのデフォルトSA（またはカスタムSA）に対して以下を付与。
    *   `roles/secretmanager.secretAccessor` (特定のシークレットのみ)
    *   `roles/storage.objectAdmin` (Changelogバケットへの書き込み用)
    *   `roles/aiplatform.user` (Vertex AI / Gemini 呼び出し用)

### 3.5 イメージのブートストラップ build & push (`scripts/build_ai_verifier.sh`)

**鶏と卵の問題**: §3.3 の `cloudbuild-pr.yaml` と §3.4 の Cloud Build トリガーは、起動時に
`infra-tools/ai-verifier:latest` を **pull して実行**する。つまり「PR を検閲する Cloud Build」を
動かすには、その前段で **一度イメージをビルドして push しておく初期化（ブートストラップ）** が要る。
この工程が無いと、GCP 接続直後の最初の PR で「イメージ不在」により Cloud Build が pull に失敗する
（GCP に接続したリポジトリで実際に発生した）。`build.tf` は Artifact Registry の `infra-tools` リポジトリを作り Cloud Build SA に `reader` を付与する
だけで、**それ以外にイメージを push する処理はリポジトリ内に無い**ため、`scripts/build_ai_verifier.sh` を追加してイメージを push する。

**方式（ローカル build を採用した理由）**: イメージのビルドは PR ごとのホットパスではなく、
`Dockerfile` / `requirements.txt` を変更したときだけ実行する低頻度のブートストラップ操作である。
ここに専用 SA・logs バケット・追加 IAM を足す Cloud Build 方式は過剰（org policy で Cloud Build は
user-managed SA 必須のため、`gcloud builds submit` 方式は SA 指定＋logs バケット＋`infra-tools` への
`artifactregistry.writer` 付与が追加で要る）。実行者の Owner / `artifactregistry.writer` 権限と
ローカル Docker で完結する `scripts/build_ai_verifier.sh` が、低頻度のブートストラップに見合った
最小構成である。将来、ローカル Docker を使わず SA だけでビルド・push する必要が出てきたら、その時点で専用 SA と
logs バケットを設計して Cloud Build 方式へ移行する。

**実行タイミング**:
1. `governance/admin/foundation` を `terraform apply`（Artifact Registry の `infra-tools` リポジトリが作られる）。
2. **初回 PR を出す前に** `./scripts/build_ai_verifier.sh` を実行してイメージを push する。
3. 以後、`Dockerfile` / `requirements.txt` / `scripts/pr_reviewer.py` の依存を変えたときに再実行する。

```bash
# tfvars から PROJECT_ID / REGION を読み、build & push（実行前に確認プロンプトあり）
./scripts/build_ai_verifier.sh

# 実行内容だけ確認（build/push しない）
./scripts/build_ai_verifier.sh --dry-run
```

スクリプトは、Apple Silicon 等の arm64 開発機でビルドしても Cloud Build の実行環境（amd64）で動くよう
`--platform linux/amd64 --provenance=false` を明示し、push 前に Artifact Registry の `infra-tools` リポジトリの存在を
確認して、無ければ先に `terraform apply` が必要なことを分かりやすく案内する。

## 4. AI (Cline) への実装指示

この設計書に基づき、以下のステップで実装を進めてください。

*   **Step 1**: `docker/ai-verifier/Dockerfile` と `requirements.txt` を作成する。
*   **Step 2**: `scripts/cross_verify.sh` のロジックを読み解き、GitHub APIと連携する `scripts/pr_reviewer.py` を実装する。
*   **Step 3**: `cloudbuild-pr.yaml` をプロジェクトルートに作成する。
*   **Step 4**: `governance/admin/foundation/` 配下のTerraformコードを修正し、Cloud Buildトリガー、Artifact Registry、IAM権限、Secret Manager定義を追加する。
*   **Step 5**: ローカルの `.githooks/pre-commit` から `cross_verify.sh` の呼び出しを削除し、ローカル検証からクラウド検証への切り替えを完了させる。
*   **Step 6（ブートストラップ／§3.5）**: `scripts/build_ai_verifier.sh` を作成する。これは Step 4 の Terraform apply 後・**初回 PR を出す前に**実行し、`infra-tools/ai-verifier:latest` を build & push してイメージ不在による Cloud Build 起動失敗（鶏と卵）を防ぐ。Dockerfile / requirements 変更時に再実行する運用も本スクリプトに集約する。

## 5. 障害時運用（break-glass）

`STRICT_AI_VERIFY=true`（fail-closed）の下で Vertex AI の長時間障害が発生すると、AI-Verifier は必須チェックとして全 PR のマージをブロックする。これは設計どおりの挙動である（検閲できないときに通過させる設計だと、エラーを意図的に起こせる攻撃者がチェックを回避できてしまうため）。緊急時にマージする方法は以下の手順に限定する（判例 OPS-008）。

**前提**: branch protection の `enforce_admins=false`（現行設定）により管理者は必須チェックをバイパスしてマージできる。この設定を `true` に変更する場合は、本手順に代わる手段（必須チェックの一時解除等）を先に決めておくこと。

**適用条件（すべて満たす場合のみ）**:
1. リトライ＋フォールバック（別モデル・global リージョン）をすべて尽くした failure であること（Cloud Build ログの「全リトライ・フォールバック試行後」の ERROR で確認）
2. Cloud Build の再実行（Retry）を1回以上試しても回復しないこと
3. マージを障害復旧まで待てない緊急性があること（本番影響のある修正等）。待てるなら待つのが既定

**手順**:
1. 当該 PR に以下を**コメントで記録してから**管理者権限でマージする:
   - break-glass 適用の宣言と理由（何が緊急か）
   - 障害の確認方法（Cloud Build ログ・[Google Cloud ステータス](https://status.cloud.google.com/) 等）
2. **復旧後 48 時間以内に再検閲**する: Cloud Build トリガーを再実行し、結果を同 PR にコメントで記録する
3. 再検閲が FAIL の場合は、即時にフォローアップ PR で是正する

**証跡**: バイパスの事実は GitHub の監査ログと PR コメントに残る。PR コメントへの事前記録を必須とすることで、「誰が・なぜ・何を確認して」バイパスしたかを IPO 監査で説明可能にする。`[skip ai]` のような恒常的バイパス機構は判例（2026-05-07 / DX-001 の理由②）どおり設けない。
