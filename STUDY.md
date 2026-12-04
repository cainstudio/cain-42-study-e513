# e513-blind-grammar-transfer-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Blind grammar transfer: what survives when the notation changes.

| | |
|---|---|
| OMEGA seal | OMEGA-000001512 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T03:39:57Z |
| Merkle root | `5a849dd432087cd82503ed66bd54100dbb55d882cccbdd909f3926fb6355e5a3` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 12 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e513-blind-grammar-transfer-2026-12-01/`.

## Contents

- `BLIND_GRAMMAR_DEVIATIONS.json`
- `BLIND_GRAMMAR_ENGINE_FREEZE.json`
- `BLIND_GRAMMAR_PREREGISTRATION.json`
- `BLIND_GRAMMAR_ROWS.json`
- `BLIND_GRAMMAR_RUN_REPORT.json`
- `EXPLORATORY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SALTS.revealed.json`
- `VERIFICATION_RESULTS.json`
- `verify_blind_grammar_offline.py`
