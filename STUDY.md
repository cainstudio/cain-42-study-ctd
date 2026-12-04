# ctd-confirm-to-decide-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The confirmation protocol, not the estimator, was the ceiling.

| | |
|---|---|
| OMEGA seal | OMEGA-000001035 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T17:06:28Z |
| Merkle root | `724fba03cd478182885297a3f904ee98ceeb0719d3980c2d7dc5075a4765dd29` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CONFIRMATION_PROTOCOL_REPAIRED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ctd-confirm-to-decide-2026-11-30/`.

## Contents

- `CTD_ENGINE_FREEZE.json`
- `CTD_PREREGISTRATION.json`
- `CTD_ROWS.json`
- `CTD_RUN_REPORT.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SALTS.revealed.json`
- `VERIFICATION_RESULTS.json`
- `verify_ctd_offline.py`
