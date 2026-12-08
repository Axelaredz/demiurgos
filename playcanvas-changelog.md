## 10.0.0 — 2026-12-08
Supersedes 9.1.0 (2026-12-06). Rollback: restore PLAYCANVAS.xml 9.1.0 from version control.
This file performs no host loader change.

Reason (R1): recurring PlayCanvas-stack work. Observed structural gap in 9.1.0: all ten
domain sets are always loaded (~11k tokens estimated, never measured) on every turn.
Named failure mode targeted: instruction drop and context exhaustion on a small-active-
parameter MoE target. Expected reduction: always-loaded core limited to mandatory controls;
domain rules loaded per task scope. The model-specific benefit is a design hypothesis —
no behavioural evaluation on the declared target was performed (R11: НЕТ ДАННЫХ).

Changes:
- Split: domain sets moved to playcanvas-domains.md. IDs, classes and force unchanged.
  Added load gates EN0, SIM0, UP0, NPR0, MOT0, MP0, TL0, EX0, SW0, IX0, SB0.
- Added loading-mode rule: deferred / bundled / unknown. Bundled mode satisfies all load
  gates at load time, so a host without deferral loses no capability.
- Added target_profile TP1, TP2 (restores PROTOS target_profile force; target unverified).
- Wording compressed across core and domains; no obligation removed.
- stack_snapshot table moved to the companion; SB1, SB2 remain inline.
- Added role_output report template (RECOMMENDATION) for low-instruction-budget targets.

DELTA — parent reference: 9.1.0 declared PROTOS 15.0.0, absent from the supplied set.
10.0.0 declares PROTOS 14.0.0 (supplied). Residual risk: gates present only in 15.0.0 are
not inherited here. Status НЕТ ДАННЫХ. Re-verify before activation.

Verification: PROTOS R6 parser/tokenizer checks not executed — НЕТ ДАННЫХ.
R11 behaviour evaluation not executed — НЕТ ДАННЫХ. Token ceilings provisional.
Outcome: INCOMPLETE draft. No file written. Loader status unknown.