# 品質管理とフィードバックループ (Quality Assurance & Feedback Loop)

本ドキュメントは、本GCP基盤におけるAI生成コードの品質管理アーキテクチャ、および継続的な品質改善のためのフィードバックループについて定義する。

---

## 1. 全体構造
本プロジェクトでは、コードの自動生成から本番デプロイに至るプロセスを複数のレイヤーに分割し、段階的に品質を保証する。AIによる主観的検証と、ツールによる客観的検証を適材適所で組み合わせることで、検証コスト（時間・金銭）の最適化を図っている。

```mermaid
flowchart TD
    L0["**Layer 0**<br>コーディング<br>Claude Code + CLAUDE.md<br>Stop hook で terraform validate"]
    L1["**Layer 1**<br>pre-commit<br>gitleaks + Checkov<br>ローカルで即時フィードバック<br>（スキップ可）"]
    L2["**Layer 2**<br>PR時の自動検査（並列）<br>強制ゲート（スキップ不可）<br>A: gitleaks　B: Checkov　C: terraform plan<br>D: AI検閲官（Gemini）　E: CodeQL<br>＋ D の回帰テスト（eval・検閲基準を変える PR のみ）"]
    L3["**Layer 3**<br>デプロイ<br>terraform apply<br>prd-org-policy-sa"]

    L0 -->|git commit| L1
    L1 -->|git push → PR作成| L2
    L2 -->|全チェックPASS → mainマージ| L3
```

---

## 2. Layer 2 の詳細：判定基準と責任分界点

Layer 2における各検証プロセスは、その判定基準となる「根拠」によって明確に役割が分担されている。外部標準に基づく客観的なチェックと、プロジェクト固有の設計思想に基づくAI検閲官（D。`scripts/pr_reviewer.py`。Status 名は `AI-Verifier`）の検証を分離することが本設計の核心である。

```mermaid
flowchart LR
    CR["AGENTS.md<br>役割分担を明記"]

    CR -->|客観的・静的<br>外部標準に委譲| EXT
    CR -->|設計思想が要るもの<br>AI検閲官に残す| AI

    subgraph EXT["外部標準"]
        A["**A: gitleaks**<br>公式デフォルトルールセット<br>シークレット検知"]
        B["**B: Checkov**<br>CIS GCP Benchmark<br>IAM・削除保護・VPC Flow Logs"]
        C["**C: terraform plan**<br>HashiCorpエンジン<br>差分の事実を表示"]
        E["**E: CodeQL**<br>GitHub公式<br>Pythonコードの脆弱性"]
    end

    subgraph AI["プロジェクト固有"]
        D["**D: AI検閲官（Gemini）**<br>AGENTS.md（憲法）<br>+ active_rules.md（判例）<br>prd-プレフィックス・Shared VPC・<br>Runner SA（prd-terraform-runner-sa）への<br>組織ポリシー権限付与・State の混在"]
    end
```

| チェック | 根拠 | 判定基準を決める主体 |
|---|---|---|
| A（gitleaks） | gitleaks公式デフォルトルールセット | OSSコミュニティ |
| B（Checkov） | CIS Google Cloud Platform Foundation Benchmark | CIS（国際標準団体） |
| C（terraform plan） | Terraform エンジンの差分計算 | HashiCorp |
| D（AI検閲官） | `AGENTS.md`（憲法）+ `logs/active_rules.md`（判例） | 本プロジェクト |
| E（CodeQL） | GitHub公式セキュリティクエリ | GitHub Security Lab |

---

## フィードバックループ

### Layer 0（開発 AI エージェント）

開発を担当するAIエージェント（Claude Code）はセッション間でコンテキストを保持しないため、必要な記憶は用途別に永続化先を分け、ファイルシステムまたは個人メモリに残す。

> **writer と reviewer の関係:** 設計思想は `AGENTS.md`（全モデル共通の憲法）に定め、writer・reviewer の双方がこれに従う。writer（Claude Code）は CLAUDE.md 経由で `AGENTS.md` を取り込み「正しいコードを書くため」に参照する。reviewer（AI検閲官 / Layer 2 D / Gemini）は同じ憲法で独立に照合する強制ゲート。二段レビューの価値は、writer が審査基準を知らないことではなく、別のモデル（Gemini）が独立したゲートとして検査することにあり、writer が「レビュー通過」を目的化しないことが要点（Goodhart の罠の回避）。

記憶の永続化先は、種別ごとに次の3経路に分ける（Cline 時代の単一ノート `logs/ai-notes.md` は廃止）：

| 種別 | 永続化先 | 読む主体 |
|---|---|---|
| 設計思想・ルールの更新 | `CLAUDE.md` / `AGENTS.md` | writer（次回セッション） |
| 人間判断の判例 | `logs/judgments.md` → `logs/active_rules.md`（`pr_reviewer.py` が次の PR からプロンプトに読み込む）＋ 対応ケースを `evals/cases/` に追加（回帰テストに固定化） | AI検閲官／ eval |
| 個人の作業習慣 | auto-memory（Claude Code 個人メモリ） | writer（自動） |

```mermaid
flowchart TD
    EVENT["設計変更・差し戻し・背景の共有"]
    R{種別で振り分け}
    RULE["CLAUDE.md / AGENTS.md<br>（設計・ルール）"]
    JUDGE["logs/judgments.md<br>（人間判断 → active_rules.md 経由で<br>AI検閲官が次の PR から読み込む）"]
    MEM["auto-memory<br>（個人の作業習慣）"]
    NEXT["次のセッションで<br>該当経路から読み込む"]

    EVENT --> R
    R --> RULE
    R --> JUDGE
    R --> MEM
    RULE --> NEXT
    MEM --> NEXT
```

> **特性:** かつては単一の `logs/ai-notes.md` に人間が申し送りを書いていたが、記録先を用途ごとに上記3経路へ分けたため廃止した（`ai-notes.md` にしかなかった判例は `logs/judgments.md` に移して残してある）。

---

### Layer 2 D（AI検閲官）

Pull Request作成時に自動実行されるAI検閲官のフィードバックループ。継続的な運用に耐えうるよう、人間向けとAI検閲官向けの記録ファイルを分離している。
- `logs/judgments.md`: 人間が下した判断の全履歴（Append-only）。IPO監査や経緯確認用。
- `logs/active_rules.md`: AI検閲官が参照する現在有効なルールのスナップショット。同トピックは上書きされ、コンテキスト長を節約する。

**ゲートの堅牢性（強制ゲートとして成立させるための設計）:**
- **Fail-Closed 判定**: 合格は `RESULT: PASS` の**明示一致**のみ。PASS/FAIL いずれにも一致しない出力（プロンプトインジェクション成功・形式逸脱）は「検閲不能」として扱う。従来の「FAIL を含まなければ合格」という否定形判定は合格側に倒れるため廃止。PR の diff は `<diff>` デリミタで囲み、diff 内の指示を実行しないようプロンプトで明示する。検閲不能をブロックにするかは `STRICT_AI_VERIFY`（本番運用では `true` 推奨）で制御する。
- **審査基準は base コミットから読む**: `AGENTS.md` / `active_rules.md` を PR 適用後ではなく **PR の base** から読む。これにより、ルール自体を緩める PR も変更前のルールで審査され、判例の改変も変更前の基準で検閲される（diff は PR から取得するので変更内容は審査される）。判例を更新する PR が、自分で追加・変更した（未承認の）判例を根拠に合格することもできない。
- **Draft PR の扱い**: Draft は FAIL でもブロックしないが、Status Check は Success ではなく **Pending** にする。Success にすると、draft→ready 転換で再検閲が走らず FAIL のまま通過できてしまう。Pending にしておけば、Ready にした後は再検閲で Success になるまでマージできない。
- **可用性の多層化**: Vertex 障害時は ①リトライ → ②フォールバックモデル（`gemini-2.5-pro`）→ ③フォールバックリージョン（`global`）の順に同一 ADC で自動切替。**別ベンダーの AI は使わない**（writer と AI検閲官の独立性維持・新規資格情報を増やさない）。

```mermaid
flowchart TD
    FAIL["AI検閲官がFAILを出す<br>or<br>人間が判定ミスに気づく"]
    HUMAN["人間が判断<br>（エスカレーション）"]
    J["logs/judgments.md に追記<br>append-only・削除禁止"]
    AR["logs/active_rules.md を更新<br>upsert・最新判断のみ<br>同トピックは上書き"]
    PR["次のPR時に<br>pr_reviewer.py が自動で読み込む"]
    UP["AI検閲官の判定精度が上がる"]

    FAIL --> HUMAN --> J
    HUMAN --> AR
    J -->|同時に更新| AR
    AR --> PR --> UP
```

> **特性:** 判例が増えるほど、AI検閲官は同じ判定ミスを繰り返さなくなる。人間の介入は「最終判断の明文化」のみで完結する。

---

### 検証ツールの性質と、検知漏れへの対処の違い
外部標準に依存するツール（A, B, C, E）の検知漏れはツールのカバレッジ限界に起因するが、プロジェクト固有のAI検閲官（D）の検知漏れは「判例の不足」または「プロンプトの曖昧さ」に起因する。
さらに、検知漏れに対してプロジェクト側でできる対処も、ツールによって異なる。

```text
A の検知漏れ → .gitleaks.toml の見直し（allowlistの縮小）
B の検知漏れ → .checkov.yaml の見直し（skip-checkの削減）+ judgments.md への記録
C の検知漏れ → terraform plan の人間によるレビュープロセス改善
D の検知漏れ → judgments.md へ判例追加 → active_rules.md 更新 → 次回PRから自動適用
            ＋ evals/cases/ にケース追加 → 同じ判定ミスの再発を回帰テストで機械検知
E の検知漏れ → CodeQL設定見直し（クエリやdismissの調整のみ）
```

```mermaid
flowchart LR
    subgraph LOOSE["検知ルールは外部標準のまま（除外の追加のみ）"]
        A2["A: gitleaks<br>allowlistに追記"]
        B2["B: Checkov<br>skip-checkに追記<br>※judgments.md参照必須"]
        C2["C: terraform plan<br>フィードバックループなし<br>（事実の表示のみ）"]
        E2["E: CodeQL<br>dismissで無視<br>クエリ設定で除外<br>ルールはGitHub固定"]
    end

    subgraph TIGHT["判例の追加で精度を上げられる"]
        D2["D: AI検閲官<br>judgments.md + active_rules.md<br>の二層構造<br>＋ evals/cases（判例の回帰テスト固定化）"]
    end
```

フィードバックループで「判断ルール」に反映できるかどうかで、対処の中身が分かれる。CodeQLのルールはGitHub Security Lab固定であり、プロジェクト側でできるのはalert dismissやクエリ除外（制約を緩める方向）のみ。判例の蓄積で精度を上げられるのは AI検閲官（D）だけである。

```mermaid
flowchart TD
    J2["logs/judgments.md<br>append-only・削除禁止<br>人間が下した判断の全履歴"]
    AR2["logs/active_rules.md<br>upsert・最新のみ<br>AI検閲官が参照する現在有効な判例"]
    PR2["GitHub PRコメント<br>AI検閲官の判定結果<br>PASS / FAIL + 理由"]
    CS["GitHub Commit Status<br>マージブロックの根拠"]
    GCS["GCS change-logs/<br>自動生成・PASS時のみ<br>逆引き仕様書<br>誰が何のために何を変えたか"]
    DD["Datadog<br>gcp.ai_verifier.review<br>result / author / category タグ<br>FAIL傾向の可視化"]
    J2 -->|同時に更新| AR2
    AR2 -->|pr_reviewer.py が毎PR読み込む| PR2
    PR2 --> CS
    PR2 --> GCS
    PR2 --> DD
```

## 3. バグ発生時のトラブルシューティングと切り分け

本番環境または結合テストで問題が発覚した場合、以下のフローに従って原因となったチェックを特定し、フィードバックループを回す。

```mermaid
flowchart TD
    BUG["バグ発生"]
    Q{"バグの性質は？"}

    BUG --> Q

    Q -->|シークレット・トークンが混入| A3
    Q -->|roles/owner・IAMワイルドカード<br>削除保護なし| B3
    Q -->|Terraform構文エラー<br>意図しないリソース差分| C3
    Q -->|Pythonコードの脆弱性<br>平文ロギング等| E3
    Q -->|設計思想違反<br>prd-プレフィックスなし<br>Shared VPC・Runner SA への<br>組織ポリシー権限付与・State の混在| D3

    A3["**A（gitleaks）の検知漏れ**<br>原因: allowlistが広すぎる<br>対処: .gitleaks.tomlを見直す"]
    B3["**B（Checkov）の検知漏れ**<br>原因: skip-checkが広すぎた<br>対処: .checkov.yamlを見直す<br>+ judgments.mdに記録"]
    C3["**C（terraform plan）の検知漏れ**<br>原因: planを人間が見ていなかった<br>対処: レビュープロセスを見直す"]
    E3["**E（CodeQL）の検知漏れ**<br>原因: クエリがカバーしていない<br>対処: CodeQL設定見直し（クエリ追加・dismiss調整）<br>※ active_rules.mdには連携しない"]
    D3["**D（AI検閲官）の検知漏れ**<br>原因: active_rules.mdに判例がなかった<br>対処: judgments.md追記<br>→ active_rules.md更新<br>→ evals/cases/ にケース追加<br>→ 次PRから自動反映・再発は機械検知"]
```

---

## 4. 運用上の課題と今後の展望

### 4.1 フィードバックループの人手依存
現状、各種ログファイル（`judgments.md`, `active_rules.md`）の更新は人間の介入を前提としている。今後はIssueやPRの議論からAIが自動で判例ドラフトを作成する仕組みが望まれる。

### 4.2 terraform plan の自動ゲート化
現在 `terraform plan` の結果はPRにコメントされるのみであり、破壊的変更を機械的にブロックする仕組みが存在しない。OPA（Open Policy Agent）や Sentinel の導入によるポリシーのコード化（Policy as Code）が今後の課題である。

### 4.3 AI検閲官の精度の機械検証（promptfoo evals）と Datadog の位置づけ
AI検閲官（D）の判定精度は、ゴールデンセット（合格/不合格にすべき diff）への回帰テスト（`evals/` / promptfoo）でマージ前に機械検証する。

- 本番（`pr_reviewer.py`）と同一の `prompts/reviewer_prompt.txt` をテストするため、eval が本番と違うプロンプトをテストすることはない
- 検閲基準（`AGENTS.md` / 判例集 / プロンプト / `evals/`）を変更する PR では、Cloud Build（`scripts/run_evals_ci.sh`）が eval を自動実行し、全ケース合格しないとマージできない（手動で実行し忘れても、CI が必ず実行する）。無関係な PR では実行しない（モデル側の一時障害で、無関係な PR までマージできなくなるのを避けるため）
- 新しい判例の追加時に対応ケースを `evals/cases/` へ追加し、同じ判定ミスの再発を機械検知する（運用詳細は `evals/README.md`）

Datadog 送信（オプション機能）は実行結果の事後可視化であり、判定精度は主に上記のマージ前の回帰テストで確認する。Datadog 利用時は連続FAIL等の異常検知アラートが未設定という課題が残る。

### 4.4 GitHub Code Scanning との関係（設計上の決定）

GitHub Code Scanning（CodeQL + Checkov SARIF）はセキュリティアラートの履歴を蓄積するが、**`active_rules.md` への自動連携は行わない**という設計判断を下している。

理由は、CodeQLやCheckovが検出するのは「コードの客観的パターン」（未使用import、平文ロギング、IAMワイルドカード等）であり、これらはすでに静的解析ツールがカバーしている。「プロジェクトの設計思想を知らないと判定できない」という性質を持たないため、判例として AI検閲官（D）のプロンプトに入れる必要はない。

```text
GitHub Code Scanning
  └─ CodeQL / Checkov SARIF アラート蓄積
       └─ alert dismiss / クエリ除外 でのみ対応（緩める方向）
            ※ active_rules.md には連携しない
```

> **判断基準:** `active_rules.md` に追加すべきなのは「同じ状況でAI検閲官が同じ判定ミスを繰り返す」ケースのみ。CodeQL findings はGitHub Code Scanningで管理し、ツールの設定（クエリ・dismiss）で対応する。

### 4.5 自動化の境界と人間の役割（設計哲学）
障害の根本原因や「例外か違反か」の判断は、プロジェクトの設計思想に深く依存するためAIによる完全自動化は困難である。したがって、本システムの自動化のゴールは**「人間が判断できるよう、論点と選択肢を整理して提示するところまで」**に設定している。
ウォーターフォール開発における「バグの流出フェーズ分析」と同様に、AI駆動開発においても「どのツール/プロンプトがそのバグを検出すべきだったか」を特定し、そのツール・プロンプトを改善することが、長期的な品質安定化の鍵となる。

---

## 5. レイヤーごとの責務と仕組みの強制

開発体験とセキュリティ・ガバナンス要件を両立するため、以下の役割分担を定義する。

* **Layer 0（コーディング）:** Claude Code の Stop hook（`terraform validate`）
  * **目的:** AI が `.tf` を変更したターンで自己検証し、構文エラーを次レイヤーへ送らない
  * **制約:** Claude Code 限定（Cline・手書きには非適用。ツール非依存の検証は Layer 1 / 2 が担う）
* **Layer 1（pre-commit）:** gitleaks + Checkov 
  * **目的:** 開発者への即時フィードバック
  * **制約:** スキップ可（ローカルの柔軟性確保）
* **Layer 2（PR）:** gitleaks + Checkov + AI検閲官 + eval（D の回帰テスト）
  * **目的:** 本番環境への危険なコードの混入防止
  * **制約:** 強制ゲート（GitHub Actions Required Status Checksによるスキップ不可）
  * **eval（条件付き強制ゲート）:** 検閲基準（`AGENTS.md` / `logs/active_rules.md` / `prompts/` / `evals/`）を変更する PR でのみ、D と同一ビルド内（`scripts/run_evals_ci.sh`）でゴールデンセット回帰テストを実行し、全ケース合格しないとマージ不可。無関係な PR では実行しない（§4.3 参照）

### Layer 1 の確実な運用（仕組み化）
Layer 1 は開発者のローカル環境に依存するため、pre-commit をインストールし忘れると、検査されないままコミットされるリスクがある。これを防ぐため、本プロジェクトでは**初期セットアップスクリプト（`scripts/bootstrap.sh`）が `pre-commit` をインストールし、`pre-commit install` でフックを設定する**ようにしている。ただし `pre-commit` も `pip3` も無い環境では、スクリプトは警告を出すだけでフックを設定しないので、警告に従って `pre-commit` をインストールし、`pre-commit install` を実行する。
