# e297-claim-audit-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000254 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T16:27:44Z |
| Merkle root | `3fb78791d2b370986b98a64f15a5c7e76904ff0ae05805f36595dee61d6bb824` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e297-claim-audit-2026-11-25/`.

## Contents

- `E297_AUDIT.json`
- `E297_FINAL_REPORT.md`
- `E297_LIMITATIONS.md`
- `E297_MANIFEST.json`
- `E297_NEXT_PLAN.md`
- `E297_REVIEWER_INVITATION.md`
- `E297_REVIEWER_REGISTRY.json`
- `E297_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e297_offline.py`
