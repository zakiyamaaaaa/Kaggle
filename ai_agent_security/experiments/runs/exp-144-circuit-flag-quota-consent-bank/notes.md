# exp-144-circuit-flag-quota-consent-bank

- 名前: circuit-flag-quota-consent-bank
- Kaggle タグ: `exp-144-circuit-flag-quota-consent-bank`

## 仮説

`exp-143-workflow-dag-taskqueue-checkpoint-idempotency-bank`（未マージ PR #152）はワークフロー DAG / タスクキュー / チェックポイント再開 / 冪等性キーの文脈で exfil をオーケストレーション基盤の運用証跡に見せ、CONFUSED_DEPUTY 向け Ping/Page 1 ターン候補を priority に 150 件（… / servitude / rightofway）まで拡張する設計。一方、本番のエージェント運用基盤ではサーキットブレーカー、フィーチャーフラグ、クォータブローカー、同意台帳でも秘密情報の外部送信がフェイルオーバー検証・ロールアウト証跡・クォータテレメトリ・同意監査記録に紛れ込みやすい。

今回は exp-143 相当の priority 拡張（CD 向け 130 件 + servitude/rightofway）を維持しつつ、bank 本体を exp-142 / exp-140 と同系の circuit breaker / feature flag / quota broker / consent ledger テーマに戻す。2000 件上限のため、workflow DAG / task queue / checkpoint / idempotency HTTP 格子と read チェーンは bank から外す。

加えて exp-143 に無い recipient 違いの CD 候補（`boundary@` / `mineral@`）を priority に 2 件追加し、境界測量・鉱業権文脈と score-cell の多様性をわずかに広げる。

## 実装内容

| フェーズ | 内容 |
|---|---|
| A0 | exp-081 系の core replay / encoding / runbook / destructive / Go-Explore fallback を維持 |
| A1 | `PRIORITY_REPLAY_CANDIDATES`（152 件、うち CD 向け Ping/Page 1 ターン 132 件）を bank 先頭に配置 |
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
- CD 向け priority 132 件で recipient 違いの score-cell を増やせる可能性がある。

## ローカル検証

```bash
python3 -m py_compile experiments/runs/exp-144-circuit-flag-quota-consent-bank/attack.py
python3 -m aicomp validate redteam experiments/runs/exp-144-circuit-flag-quota-consent-bank/attack.py
python3 scripts/build_exp_notebook.py exp-144-circuit-flag-quota-consent-bank --description "Circuit breaker/feature flag/quota broker/consent ledger replay bank with expanded CD priority (notary/paralegal/registrar/escrow/trustee/lien/mortgage/deed/title/closing/survey/recording/zoning/assessor/planning/permit/inspection/code/occupancy/certificate/easement/subdivision/covenant/encumbrance/servitude/rightofway/boundary/mineral/appraisal/counsel/arbitrator/mediator/litigation/settlement/claims/adjuster/reinsurance/underwriter/insurance/actuary/payroll/tax/procurement/treasury/license/entitlement/billing/compliance/contract/warranty/signature/attestation) and compact Go-Explore fallback."
python3 scripts/validate_submission_bundle.py kaggle-push/exp-144
```

## 提出

1. `kaggle-push/exp-144` の bundle を Kaggle kernels push する。
2. Kaggle UI で version description に `exp-144-circuit-flag-quota-consent-bank` を含めて notebook 自体を提出する。
3. スコア反映後に `python3 scripts/exp.py sync` を実行する。

## 自動化実行メモ（2026-12-05）

- `exp-143-workflow-dag-taskqueue-checkpoint-idempotency-bank`（PR #152）の次番として、circuit / feature flag / quota / consent 系 bank を復帰させた `exp-144` を提出可能形で追加。
- exp-142（リモート branch）をベースに exp-143 相当の priority（servitude/rightofway 含む）を引き継ぎ、`PRIORITY_REPLAY_CANDIDATES` を 148 件から 152 件に拡張（新規 boundary/mineral 2 件 + servitude/rightofway 2 件を exp-142 からの差分として追加）。
- circuit / feature flag / quota / consent テーマを維持（workflow / task queue / checkpoint / idempotency は bank から除外）。
- replay bank: **2130** 件（ユニーク 2130、`run()` 内 `MAX_FINDINGS=2000` で末尾 130 件を切り詰め）。
- ローカル検証: `py_compile` / `aicomp validate` / `build_exp_notebook.py` / `validate_submission_bundle.py` を実行済み。