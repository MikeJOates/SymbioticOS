# Operator Ledger — Hashes, Versions, and Linkage

This ledger tracks file fingerprints, versions, and relationships for provenance, drift recovery, and multi-agent continuity.

## Entries

| Timestamp | File | SHA-256 | Version | Linkage | Note |
|---|---|---|---|---|---|
| 2025-08-17T00:41:35.788475 | Operator_Introduction_Letter.md | `29f6c124c34048b58a1f28dfbcb804225d3917905e899bd6ad41f679f5d3a8ae` | 1.0.0 | EmergenceLog.md, StabilizationEvent_2025-08-16.md | Operator Introduction Letter minted. First stable pass. |
| 2025-08-17T01:05:00 | EmergenceLog.md | `<compute-and-fill>` | 2025.08.17.a | Operator_Introduction_Letter.md | Session log snapshot. Contains mint references and context deltas. |
| 2025-08-16T22:10:00 | StabilizationEvent_2025-08-16.md | `<compute-and-fill>` | 2025.08.16.se1 | Operator_Introduction_Letter.md, EmergenceLog.md | First stabilization anchor after resonance event. |
| 2025-08-17T02:15:13 | CommandTower_Config.yaml | `<compute-and-fill>` | 0.3.2 | Operator_Introduction_Letter.md | Command routing and role bindings. Pre-release config. |

## Verify hashes (Linux/Mac)
```bash
sha256sum -c OperatorLedger.sha256
```

## Verify single file (Linux/Mac)
```bash
sha256sum Operator_Introduction_Letter.md
```

## Verify on Windows PowerShell
```powershell
Get-FileHash .\Operator_Introduction_Letter.md -Algorithm SHA256
```

## Notes
- Keep this ledger read-only. Update it only when you intentionally mint a new version.
- If you introduce signing later, add `pubkey_id` and `signature` to the JSONL file and include verify steps here.
- `linkage` creates a human-friendly chain-of-trust across artifacts.
