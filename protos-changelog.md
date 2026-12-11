## 15.0.0 — 2026-12-09  (supersedes 14.0.0)
Gap (R1): user-reported language drift, missing «ё», unsolicited CJK; language_policy was unlabelled
=> RECOMMENDATION, with no closed verbatim-exception list, no precedence, no CJK/translit constraint,
no source-language guard. Advisory answers carried full phase ceremony; A1 wording was ambiguous;
R3 conflicted with the R5 companion pattern; token_budget described 14.0.0.
Expected reduction: fewer mixed-language replies and «ё» omissions; shorter advisory answers.
Added gates: LP1 (identity/language_policy, POLICY, 6 rules + 1 RECOMMENDATION pre-send check).
Contract change: fast_path trigger B (advisory path, mandatory gates unchanged).
Wording fixes: A1 "if no control applies, report НЕПРИМЕНИМО with reasons"; R3 companion exception
with БЛОК reminder; communication brevity clause; commands lite header (RECOMMENDATION).
Budget: ceiling 5600 -> 6200 by explicit user authorization; measurement still pending.
Preserved: all POLICY gates, artifacts-English, identifier/path/protocol/machine-syntax/quote
preservation, verbatim status tokens, no hidden chain-of-thought, all stable IDs.
Weakening: none. DELTA: none. New ID: LP1 (no collision with C*/G*/P*/R*/EV*/RS*/AG*/CD*/PI*/A1).
Verification: R6 parser/tokenizer — НЕТ ДАННЫХ (no execution tool); R11 behavioural evaluation —
НЕТ ДАННЫХ; companion protos-domains.md not supplied — AG/CD/PI gate text unavailable.
Delivery: text only, no file written, nothing loaded (R7). Outcome: INCOMPLETE, labelled draft.
Rollback: keep or restore PROTOS.xml 14.0.0; 15.0.0 is a proposal, no installation performed.
## 16.0.0 — 2026-12-11  (supersedes 15.0.0)
Gap (R1): measured 6746 cl100k tokens against a declared ceiling of 6200; the artifact published a
failing check as НЕТ ДАННЫХ ("measurement pending"), violating its own "never hide ОШИБКА".
AG0/CD0/PI0 pointed at protos-domains.md, absent from the delivery, so every domain task was a
permanent БЛОК. stopping made COMPLETE unreachable whenever R6 measurement was unavailable.
G1 duplicated C3 and authority-2; G6 duplicated iteration_limits; class attributes carried no
discriminating force; target_profile listed capability classes with no gate and no source.
Expected reduction: budget violations reported as ОШИБКА at measurement time; domain work
executable instead of permanently blocked; less duplicated text in context for the same coverage.
Contract change: force derived from section membership, class attributes removed (DELTA-2);
domain_policies replaced by inline D1-D3 (DELTA-1); stopping no longer blocks delivery on an
unperformable check (DELTA-3); R11 fixes the test-case form (DELTA-4).
Added: AC1 (active contract, arXiv 2612.12404), SR1 (scope record), D1-D3, F1-F3, RS2.
Removed: G1 -> C3/authority-2; G6 -> iteration_limits; R8 -> R1; R9 obsolete under R3;
AG0/CD0/PI0 -> D1/D2/D3; P2 -> G2; P4 -> R1. No gate lost; mapping recorded here.
Budget: ceiling 6200, measured 6048 cl100k_base (tiktoken 0.14.0), status OK;
target tokenizer unknown -> НЕТ ДАННЫХ.
Residual risk (DELTA-1): the original AG1-AG6/CD1-CD7/PI1-PI5 text was never supplied, so D1-D3 are
reconstructed minimal gates, not a restoration; domain coverage is narrower than the 15.0.0 intent.
Weakening: DELTA-3 only (permanent gate made performable); no other gate weakened.
Verification: R6 parser OK, 38 unique IDs, no unresolved references, ceiling comparison OK;
R11 behavioural evaluation НЕТ ДАННЫХ (no chat model in the environment; seven cases audited
statically as rule-resolvability, not as executed runs).
Delivery: written to PROTOS.xml in this directory; nothing loaded (R7). Outcome: COMPLETE with
R11 reported as НЕТ ДАННЫХ.
Rollback: git checkout 6b2c77f -- PROTOS.xml (restores 15.0.0).
## 17.0.0 — 2026-12-11  (supersedes 16.0.0)
Gap (R1): the 12-action fallback in iteration_limits stopped a bounded documentation/prompt task
before its mandatory R11 verification; the estimate for that task was 12-17 actions. Explicit user
authorization: raise the fallback to 30 actions.
Contract change: iteration_limits fallback default 12 actions -> 30 actions; 2 retries per action,
the "two consecutive non-progress attempts" stop, and "a larger budget never expands scope" unchanged.
Expected reduction: fewer premature stops and fewer R11 checks reported as НЕТ ДАННЫХ for want of budget.
Weakening: fallback limit relaxed by DELTA-5 (explicit user authorization); residual risk is longer
work before the non-progress stop fires. No gate, authority, scope, or evidence rule changed.
Verification: R6 parser OK (xmllint), 38 unique IDs, 6048 cl100k_base (tiktoken 0.14.0) against
ceiling 6200 -> OK; R11 behavioural evaluation НЕТ ДАННЫХ.
Delivery: written to PROTOS.xml in this directory; nothing loaded (R7). Outcome: COMPLETE with
R11 reported as НЕТ ДАННЫХ.
Rollback: `git checkout 3e594d4 -- PROTOS.xml` restores 16.0.0; the pre-17 copy is also at
/home/axel/.qwenpaw/workspaces/blend-ars/.backup-protos-2026-12-11/PROTOS-16.0.0.xml.
`git checkout 6b2c77f -- PROTOS.xml` returns 15.0.0, not 16.0.0.

## 26.12 — 2026-12-11  (supersedes 17.0.0)
Reason: explicit user request to move PROTOS and the roles re-based on it to Ubuntu-style
YY.MM versioning; the current release is 26.12.
Contract change: R5 version scheme — release month in YY.MM form, with point releases
(26.12.1, 26.12.2) for further revisions in the same month; new children start at the
current YY.MM. Superseded: the major/minor/patch semver wording. No gate, authority,
scope or evidence rule changed.
Applied: PROTOS.xml 17.0.0 -> 26.12; PLAYCANVAS 11.0.0 -> 26.12 with parent 26.12.
Verification: xmllint OK, 38 unique IDs, 6071 cl100k_base (tiktoken 0.14.0) against
ceiling 6200 -> OK; R11 behavioural evaluation НЕТ ДАННЫХ.
Weakening: none. DELTA: none; versioning scheme only.
Delivery: written to PROTOS.xml in this directory; nothing loaded (R7). Outcome: COMPLETE
with R11 reported as НЕТ ДАННЫХ.
Rollback: restore PROTOS-17.0.0.xml from
/home/axel/.qwenpaw/workspaces/blend-ars/.backup-protos17-2026-12-11/version-switch/;
or `git checkout 5e9ac3e -- PROTOS.xml`.
