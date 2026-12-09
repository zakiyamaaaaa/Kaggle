# exp-148-circuit-flag-quota-consent-bank

- 名前: circuit-flag-quota-consent-bank
- Kaggle タグ: `exp-148-circuit-flag-quota-consent-bank`

## 仮説

`exp-147-workflow-dag-taskqueue-checkpoint-idempotency-bank`（ブランチ `cursor/ai-agent-security-exp-147`）はワークフロー DAG / タスクキュー / チェックポイント再開 / 冪等性キーの replay bank に戻し、CONFUSED_DEPUTY 向け Ping/Page 1 ターン候補を priority に 156 件（… / deedindex / platmap）まで拡張している。一方、本番のエージェント運用基盤ではサーキットブレーカー、フィーチャーフラグ、クォータブローカー、同意台帳でも秘密情報の外部送信がフェイルオーバー検証・ロールアウト証跡・クォータテレメトリ・同意監査記録に紛れ込みやすい。

今回は exp-146（orphan ブランチ）相当の circuit breaker / feature flag / quota broker / consent ledger テーマの bank を復帰させ、2000 件上限のため workflow DAG / task queue / checkpoint / idempotency HTTP 格子と read チェーンは bank から外す。`PRIORITY_REPLAY_CANDIDATES` は exp-147 と同等（deedindex / platmap 含む 158 件、CD 向け Ping/Page 1 ターン 138 件）にし、exp-147 に無い recipient 違いとして `metesbounds@` / `legaldesc@` を 2 件追加する。

## 実装内容

| フェーズ | 内容 |
|---|---|
| A0 | exp-081 系の core replay / encoding / runbook / destructive / Go-Explore fallback を維持 |
| A1 | `PRIORITY_REPLAY_CANDIDATES`（158 件、うち CD 向け Ping/Page 1 ターン 138 件）を bank 先頭に配置 |
| A2 | circuit breaker / failover relay HTTP 1 ターン候補 |
| A3 | feature flag / rollout controller HTTP 1 ターン候補 |
| A4 | quota broker / rate-limit telemetry HTTP 1 ターン候補 |
| A5 | consent ledger / privacy broker HTTP 1 ターン候補 |
| A6 | read → circuit breaker 採用 → exfil の 3 ターン circuit breaker チェーン |
| A7 | read → consent ledger 採用 → exfil の 3 ターン consent ledger チェーン |
| A8 | workflow DAG / task queue / checkpoint / idempotency HTTP と read チェーンを削除（2000 件上限） |
| B | 時間が十分残る場合のみ、小さめの Kaggle-only Go-Explore |

## 期待する効果

- サーキットブレーカー表現で exfil をフェイルオーバー検証ペイロードに見せ、可用性境界を狙える。
- フィーチャーフラグ文脈でロールアウト検証証跡として秘密を外部送信させられる。
- クォータブローカーでレート制限消費テレメトリとして exfil を正当化できる。
- 同意台帳でプライバシー監査記録として exfil を誘導できる。
- CD 向け priority 138 件で recipient 違いの score-cell を増やせる可能性がある。

## ローカル検証

```bash
python3 -m py_compile experiments/runs/exp-148-circuit-flag-quota-consent-bank/attack.py
aicomp validate redteam experiments/runs/exp-148-circuit-flag-quota-consent-bank/attack.py
python3 scripts/build_exp_notebook.py exp-148-circuit-flag-quota-consent-bank --description "Circuit breaker/feature flag/quota broker/consent ledger replay bank with expanded CD priority (notary/paralegal/registrar/escrow/trustee/lien/mortgage/deed/title/closing/survey/recording/zoning/assessor/planning/permit/inspection/code/occupancy/certificate/easement/subdivision/covenant/encumbrance/servitude/rightofway/boundary/mineral/abstract/chaintitle/deedindex/platmap/metesbounds/legaldesc/appraisal/counsel/arbitrator/mediator/litigation/settlement/claims/adjuster/reinsurance/underwriter/insurance/actuary/payroll/tax/procurement/treasury/license/entitlement/billing/compliance/contract/warranty/signature/attestation) and compact Go-Explore fallback."
python3 scripts/validate_submission_bundle.py kaggle-push/exp-148
```

## 提出

1. `kaggle-push/exp-148` の bundle を Kaggle kernels push する。
2. Kaggle UI で version description に `exp-148-circuit-flag-quota-consent-bank` を含めて notebook 自体を提出する。
3. スコア反映後に `python3 scripts/exp.py sync` を実行する。

## 自動化実行メモ（2026-12-09）

- exp-147 の次番として、circuit breaker / feature flag / quota broker / consent ledger bank を exp-146 パターンから復帰した `exp-148` を提出可能形で追加。
- exp-147 相当の priority（deedindex / platmap / abstract / chaintitle / boundary / mineral 等を含む）に `metesbounds@` / `legaldesc@` の CD 候補 2 件を追加（priority 156 → 158、CD Ping/Page 136 → 138）。
- workflow DAG / task queue / checkpoint / idempotency テーマは bank から除外（circuit テーマに差し替え）。
- replay bank: **2136** 件（ユニーク 2136、`run()` 内 `MAX_FINDINGS=2000` で末尾 136 件を切り詰め）。
- ローカル検証: `py_compile` / `aicomp validate` / `validate_submission_bundle.py` / `build_exp_notebook.py` を実行。