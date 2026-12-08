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