# S.A.B.E.R. Audit Log

**Security Asymmetry Balance Equalization Record**
Public checkpoint archive for the O.D.I.A. platform corpus integrity tier.

## What This Is

This repository publishes daily checkpoint files from the S.A.B.E.R. audit log embedded in the [O.D.I.A.](https://github.com/SynTechRev/ODIA) platform. Each checkpoint is a signed JSON record committing to:

- The **root hash** of the Merkle audit chain at that moment
- The **entry count** (total operations recorded since genesis)
- The **publication timestamp** (UTC)

Anyone can verify that no entries were modified, deleted, or inserted by recomputing the root hash from a local copy of `saber.log` and comparing it against the checkpoint.

## Verification

Root hashes are computed as SHA-256 over the concatenation of all `entry_hash` values in sequence order. Each `entry_hash` is the SHA-256 commitment of that entry's fields (excluding `entry_hash` itself), with keys sorted for determinism.

To verify locally:

```bash
pip install oraculus-di-auditor  # or clone the ODIA repo
python -c "
from oraculus_di_auditor.legal.saber import AuditLog
log = AuditLog('path/to/saber.log')
print(log.root_hash())
"
```

Compare the output against the `root_hash` field in the most recent checkpoint file here.

## Checkpoint Format

```json
{
  "saber_audit_checkpoint": true,
  "published_at": "2026-10-04T21:04:56+00:00",
  "entry_count": 54,
  "root_hash": "00b16be764a7b9d94e9216fafb46be90d624912338d41b8f2ae7b7fdd7ffbe4c"
}
```

## Phase 1 Corpus

The S.A.B.E.R. store currently holds the embedded CPRA/CCPA legal corpus (13 provisions, Cal. Civ. Code §§ 1798.100-1798.150 and related CCP sections). Additional corpora (California Codes, US Code, CFR) will be migrated in subsequent phases.

## Signing

All corpus lookup tables are signed with an Ed25519 key held by the Architect (SynTechRev). The public key is available at `SynTechRev/ODIA` under `data/saber/store/cpra/lookup/public.json`.

---

Mars (Marco Anthony Ramon Sanchez), In Propria Persona, Sui Juris, All Rights Reserved, Without Prejudice.
SynTechRev / Polymathic Technology
