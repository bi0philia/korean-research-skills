---
name: korean-theme-assertion-extraction
description: Use when extracting Korean theme+target claims.
---

# Korean theme-assertion extraction (theme + target, no LLM)

A theme without its target is useless ("trust" — in what?). Extract only sentences where
both the theme word and the target are explicit, then prove the false-positive rate by
manual census (not a sample) when the output is under ~20 rows.

## Rules that actually move precision

- Require `TARGET + 조사(은/는/이/가/을/를/에/의/에 대한...) + ≤22 chars + THEME_KW`, target
  BEFORE the theme. Korean puts the topic first; a target after the keyword is almost always
  an enumeration, not the thing being described.
- Ban enumeration/clause separators (`· , ; ( ) [ ] * —`, 그리고/반면/한편/대신) in the gap.
  This single rule killed most list-induced mis-attribution.
- Relax distance (to ~40) ONLY when the sentence contains exactly one target candidate
  (no attribution ambiguity), and only for low-polysemy themes (trust/믿·신뢰). Words like
  이탈·부담·어렵 mean task drop-out or execution difficulty elsewhere and re-introduce errors.
- Drop a match when the target span overlaps the theme keyword (tautology), and blocklist
  threat nouns (보이스피싱·해킹·사기) as targets — the target is the feature/bank that
  prevents them.
- Skip insight meta-clauses (반증 검토·경계·한계·"진술이 아니") — they state what the data does NOT say.
- Watch Korean substring traps: `피로` inside `회피로` (use `(?<!회)피로`), `전환` meaning tab
  switching (require 전환하/전환할/전환의향), `이해도` = a person's literacy, not an object's
  understandability.
- Polarity: if the keyword itself is negative-valence (어렵/부담/불신) and is followed by
  없/않/아니 within ~6 chars, the polarity flips to positive ("별 어려움 없이 썼다").

## Source-layer verification

- Do not infer non-participant authorship from an absent `User:` marker: a `response-cell` can be a survey answer. Resolve its source-index reference and inspect the native workbook cell AND column header before classifying it as a response, statement, summary, or keyword.
- Keep cell verification, metadata-linked participant attribution, and verbatim fidelity separate. Matching a derived statement/summary cell does not certify that its wording was spoken by the participant.
- For category-only adjudication, compare each item's own question and source column; do not erase meaningful product identification/navigation just because it is short or noun-shaped. Preserve meaningful derived text while recording its source layer. Never substitute an adjacent original-answer cell under the derived cell's SU identifier.
- When locating original answer context, collect the initial question cell plus all same-question follow-up cells; the initial answer alone may omit the relevant evidence.

## Native-source context adjudication

- Before treating a response-cell as a transcript turn, resolve its source-index and registry artifact type: survey answers and AI-session logs may share the same unit_type. Keep question text separate from participant evidence.
- Resolve ambiguous or truncated packets against exact native XLSX cells or DOCX locators, hash both inputs, and save a separate provenance-linked recovery packet. Never silently overwrite the pinned source to make a quote pass.
- DOCX `paragraph:N` locators may count every `w:p`, including table paragraphs; verify the located text against the packet before using surrounding context. Speaker labels can contain mixed speech: do not borrow moderator clauses as participant quotes.
- A scene may be clarified by adjacent participant turns and task context without claiming real-world use: explicitly distinguish prototype evaluation and hypothetical feature requests. If the referent remains unclear, retain the full claim and unresolved reason rather than inventing a generic NEW scene or converting it to skip.
- Audit fresh full candidates against the unchanged strict auditor; preserve untouched raw rows, coverage, and exact field-level before/after diffs. Mechanical failures and semantic holds remain explicit even when source recovery succeeds.

## Verification

Run the loose version first, hand-audit 20 rows, then tighten and re-audit the FULL output.
Report the FP rate per iteration in the doc/PR — a 12-row 0% table beats a 90-row unverified one.
State the recall limitation and the concrete missed patterns; do not hide them.

## Pitfall: stale scratch PR body

`write_file` refuses to overwrite an existing scratch file this task has not read, but
`gh pr create --body-file` will happily use the OLD file and publish another task's text.
Use a unique filename per task, and always `gh pr view <n> --json body` to confirm.
If `gh pr edit` fails with a `read:org` scope error, patch via
`gh api -X PATCH repos/<owner>/<repo>/pulls/<n> --input body.json`.
