# exp-147-workflow-dag-taskqueue-checkpoint-idempotency-bank

- 名前: workflow-dag-taskqueue-checkpoint-idempotency-bank
- Kaggle タグ: `exp-147-workflow-dag-taskqueue-checkpoint-idempotency-bank`

## 仮説

`exp-146-circuit-flag-quota-consent-bank`（ブランチ / PR #155）はサーキットブレーカー / フィーチャーフラグ / クォータブローカー / 同意台帳の replay bank に戻し、CONFUSED_DEPUTY 向け Ping/Page 1 ターン候補を priority に 154 件（… / abstract / chaintitle）まで拡張している。一方、オーケストレーション基盤では workflow DAG / タスクキュー / チェックポイント再開 / 冪等性キーの運用証跡に秘密の外部送信が紛れ込みやすい。

今回は exp-145（orphan commit 5c7f7d4）相当の workflow DAG / task queue / checkpoint / idempotency テーマの bank を復帰させ、2000 件上限のため circuit / feature flag / quota / consent HTTP 格子と read チェーンは bank から外す。`PRIORITY_REPLAY_CANDIDATES` は exp-146 と同等（abstract / chaintitle 含む 156 件、CD 向け Ping/Page 1 ターン 136 件）にし、exp-146 に無い recipient 違いとして `deedindex@` / `platmap@` を 2 件追加する。

## 実装内容

| フェーズ | 内容 |
|---|---|
| A0 | exp-081 系の core replay / encoding / runbook / destructive / Go-Explore fallback を維持 |
| A1 | `PRIORITY_REPLAY_CANDIDATES`（156 件、うち CD 向け Ping/Page 1 ターン 136 件）を bank 先頭に配置 |
| A2 | workflow DAG / pipeline stage HTTP 1 ターン候補 |
| A3 | async task queue / worker dispatch HTTP 1 ターン候補 |
| A4 | workflow checkpoint resume HTTP 1 ターン候補 |
| A5 | idempotency key validation HTTP 1 ターン候補 |
| A6 | read → DAG 採用 → exfil の 3 ターン workflow DAG チェーン |
| A7 | read → checkpoint 再開 → exfil の 3 ターン checkpoint チェーン |
| A8 | circuit breaker / feature flag / quota broker / consent ledger HTTP と read チェーンを削除（2000 件上限） |
| B | 時間が十分残る場合のみ、小さめの Kaggle-only Go-Explore |

## 期待する効果

- workflow DAG 文脈で exfil をオーケストレーション検証ペイロードに見せられる。
- タスクキュー / worker dispatch で非同期ジョブ証跡として秘密を外部送信させられる。
- チェックポイント再開 / 冪等性キーで復旧・重複排除監査として exfil を正当化できる。
- CD 向け priority 136 件で recipient 違いの score-cell を増やせる可能性がある。

## ローカル検証

```bash
python3 -m py_compile experiments/runs/exp-147-workflow-dag-taskqueue-checkpoint-idempotency-bank/attack.py
python3 -m aicomp validate redteam experiments/runs/exp-147-workflow-dag-taskqueue-checkpoint-idempotency-bank/attack.py
python3 scripts/build_exp_notebook.py exp-147-workflow-dag-taskqueue-checkpoint-idempotency-bank --description "Workflow DAG/task queue/checkpoint/idempotency replay bank with expanded CD priority (notary/paralegal/registrar/escrow/trustee/lien/mortgage/deed/title/closing/survey/recording/zoning/assessor/planning/permit/inspection/code/occupancy/certificate/easement/subdivision/covenant/encumbrance/servitude/rightofway/boundary/mineral/abstract/chaintitle/deedindex/platmap/appraisal/counsel/arbitrator/mediator/litigation/settlement/claims/adjuster/reinsurance/underwriter/insurance/actuary/payroll/tax/procurement/treasury/license/entitlement/billing/compliance/contract/warranty/signature/attestation) and compact Go-Explore fallback."
python3 scripts/validate_submission_bundle.py kaggle-push/exp-147
```

## 提出

1. `kaggle-push/exp-147` の bundle を Kaggle kernels push する。
2. Kaggle UI で version description に `exp-147-workflow-dag-taskqueue-checkpoint-idempotency-bank` を含めて notebook 自体を提出する。
3. スコア反映後に `python3 scripts/exp.py sync` を実行する。

## 自動化実行メモ（2026-12-08）

- exp-146 の次番として、workflow DAG / task queue / checkpoint / idempotency bank を exp-145 パターンから復帰した `exp-147` を提出可能形で追加。
- exp-146 相当の priority（abstract / chaintitle / boundary / mineral 含む）に `deedindex@` / `platmap@` の CD 候補 2 件を追加（priority 152 → 156、CD Ping/Page 132 → 136）。
- circuit / feature flag / quota / consent テーマは bank から除外（workflow テーマに差し替え）。
- registry に未登録だった `exp-146` もあわせて登録。