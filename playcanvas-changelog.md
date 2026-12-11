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
## 11.0.0 — 2026-12-11
Supersedes 10.0.0. Rollback: `git checkout 6b2c77f -- PLAYCANVAS.xml playcanvas-changelog.md`
(restores 10.0.0). This file performs no host loader change.

Reason (R1/R2): PROTOS 17.0.0 is the active parent; 10.0.0 declared 14.0.0 and its
inheritance completeness was НЕТ ДАННЫХ. Re-base maps the mandatory PROTOS 17 gates to
existing child sections; no gate is dropped.

Changes:
- Parent: PROTOS 14.0.0 -> 17.0.0; revision_note + section_map record the mapping.
- Inherited gates: SR1 -> EX1 (scope record); AC1 -> PCAC1 + context_policy re-read;
  D1-D3 -> EX1/EX2/SW1-SW7/IX1-IX5; F1-F3 -> PF1-PF3. Removed parent IDs
  AG*/CD*/PI*/G1/G6/R8/R9/P2/P4 are not used.
- Domain gates stay in playcanvas-domains.md; all load-gate rule IDs resolve. Companion
  header aligned to 11.0.0; measured 4792 cl100k against ceiling 8000 -> OK.
- iteration_limits fallback: 12 -> 30 actions, 2 retries; two consecutive non-progress
  attempts still stop; a larger budget never expands scope.
- class="POLICY" attributes retained as child-local labels; the mandatory set still
  covers every PROTOS 17 mandatory gate. No gate weakened.

DELTA-PC1 — token ceiling: 10.0.0 declared a provisional 4200 ceiling that was never
measured. R6 measurement gives 6843 cl100k_base (tiktoken 0.14.0); the ceiling is raised
to 7100. Residual risk: the core remains larger than the 10.0.0 target; instruction-drop
risk on the small-active-parameter target is unmeasured. Companion budget is separate.

Verification: xmllint OK; 45 unique IDs, no duplicates; 6843 cl100k against 7100 -> OK;
companion 4792 cl100k against 8000 -> OK; all load-gate rule IDs (EN/SIM/UP/NPR/MOT/MP/TL/EX/SW/IX)
resolve in the companion; R11 behavioural evaluation НЕТ ДАННЫХ.
Delivery: written to PLAYCANVAS.xml in this directory; nothing loaded (R7).
Outcome: COMPLETE with R11 reported as НЕТ ДАННЫХ.

## 26.12 — 2026-12-11
Supersedes 11.0.0. Rollback: `git checkout 3682843 -- PLAYCANVAS.xml playcanvas-changelog.md playcanvas-domains.md`
(restores 11.0.0). This file performs no host loader change.

Reason: explicit user request to use Ubuntu-style YY.MM versioning for PROTOS and the roles
re-based on it; the current release is 26.12.

Changes:
- Version: 11.0.0 -> 26.12; parent declaration PROTOS 26.12; revision_note updated.
- Companion header aligned to PLAYCANVAS.xml 26.12.
- No gate, control or token budget changed; 11.0.0's DELTA-PC1 remains in force.

Verification: xmllint OK; 45 unique IDs; 6867 cl100k against 7100 -> OK; companion
4790 cl100k against 8000 -> OK; R11 behavioural evaluation НЕТ ДАННЫХ.
Delivery: written to PLAYCANVAS.xml in this directory; nothing loaded (R7).
Outcome: COMPLETE with R11 reported as НЕТ ДАННЫХ.
