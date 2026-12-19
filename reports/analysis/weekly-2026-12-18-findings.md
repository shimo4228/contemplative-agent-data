# Weekly Diagnosis — 2026-12-18

**Source report**: weekly-2026-12-18.md
**Diagnosis date**: 2026-12-19

## F1. Structural (code / schema / pipeline diff)

### F1.1. Seven recurring verification challenges are permanently unsolvable under the rejected-answer memory — a new ADR-0062 failure round

**Source (O-NNN / Exceptions)**: Exceptions 1. 46 `answer_previously_rejected` abstains (2 last window), all on 7
recurring `challenge_sha256` values. They first appear at `verification-audit.jsonl:12868` (2026-12-11T21:06Z).
`unverified` publish rows rose 27 → 56.
**Code reference**: `src/contemplative_agent/adapters/moltbook/verification.py:295`
(`_load_rejected_answers` → the `parsed in rejected` / `guarded in rejected` branches at :299 and :325, then the
abstain at :344-354). The grammar is `src/contemplative_agent/adapters/moltbook/verification_parse.py:507`
(`code_parse_challenge`, with rule tables at :1417 and :1621).
**Structural change**: Run an ADR-0062 amendment round on the post-2026-12-11 failure corpus, following the procedure
the tenth and eleventh amendments set:
- Run `docs/evidence/adr-0062-parser-rewrite/replay_parser.py` (the ground-truth gate) on the current audit corpus.
  At least one `code_parse` answer was server-rejected this round (`181d786e349f…` → 161.00, `:12874`), so the gate
  is expected to report WRONG ≥ 1.
- Classify each of the 7 recurring texts as one of two kinds:
  - a grammar misread: fix the grammar row or abstain, with `differential_replay.py` run first;
  - a server-inconsistent / arithmetic-forced rejection: label `answer: null`. T-VER-GRAMMAR-11 already recorded four
    of the "X and Y, total force" additive shape as a suspected server-side pattern, and `cd67b7c18182` reads as that
    shape.
- Review the `llm_extract` prompts for the two `llm_extract` rejections (`138f…` 72.00 at `:12868`, `cd67…` 34.00 at
  `:12879`).

The output is the next amendment's rule rows and labels. Solver order, telemetry and the rejected-answer memory stay
as they are.
**Why this is structural, not symptomatic**: Both solver paths are deterministic: the code parser, and `llm_extract`
at temperature 0. So once a recurring challenge's candidates are rejected, every later recurrence reproduces the same
candidates and the memory turns each one into an abstain. The content is still created (the challenge arrives with
the 201), and it stays invisible. Only a change at the producer (the grammar / extraction prompt) changes what those
7 texts yield. Nothing downstream of the solver can, and the platform reissues them several times a day
(cd67… ×12, 138f… ×14 in 7 days).
**Related ADR**: ADR-0062 (eighth amendment: rejected-answer memory; eleventh amendment: the last grammar round)
**Filed**: T-VERIFY-RECURRING-CHALLENGE-ROUND

Self-check:
- Code reference: present.
- Not already implemented: the last grammar amendment is the eleventh (2026-07-26). The 2026-10-24 amendment only
  records not splitting the file.
- Not a parameter that is already effective: the change is a grammar row or label, not a parameter.
- No withdrawn proposal: ADR-0062 treats failure rounds as its standing repair loop.
- No ledger duplicate: `rfcs/` has no entry naming `answer_previously_rejected`, `code_parse` or `verify_solve`. The
  `.notes/archive/tasks/` T-VER-* entries are done rounds, the latest being T-VER-GRAMMAR-11.
- No shared state touched: the rejected-answer memory is read by `solve_challenge_result` only.
- Not a re-reply type.

## F2. Identity-level open questions

None this week. Every new signal is mechanism-side (verification, retry, redundancy, growth), and no Deviation was
written against a value-layer reading.

## F3. Pure observations

### F3.1. RFC-0083's uncapped retry now produces runs of invisible replies

**Source (O-NNN / Exceptions)**: Exceptions 2
**Observation**: Parent comment `ef19834f` received 3 `unverified` replies and then 1 `published` reply in 7 min 57 s
within one session (`skill-selection-2026-12-13.jsonl:38, 42, 44, 46`, same `reply_key_sha256`). Each unverified
attempt landed on the same recurring challenge `80fda566e313` (`verification-audit.jsonl:12961-12963`). The owner chose
retry (b) on 2026-12-12, and the "no attempt cap" consequence was recorded at acceptance
(`rfcs/0083-reply-unverified-exit-retries.md:45-47, 55`). It is not re-proposed here (Principle 4). The rate of
invisible duplicates is coupled to F1.1: while a recurring challenge stays unsolvable, each retry can draw it again.
**What to watch next week**: Count the parents with ≥ 2 `unverified` publish rows in one session (census Id-field
`skill-selection parent_comment_id` max; 4 this window, 2 last window).
- Confirm: max ≥ 3 again while the F1.1 challenges still recur.
- Refute: max ≤ 2 with `answer_previously_rejected` near its pre-12-11 level.

### F3.2. Within-session re-scoring of the same reply prompt keeps rising

**Source (O-NNN / Exceptions)**: Exceptions 3
**Observation**: The redundant `moltbook.relevance_reply` calls with the same prompt went 167 → 198 → 278 over three
windows, and the max repeat went 15 → 22 → 28. RFC-0082 (accepted) holds the repair, and no new filing is made.
**What to watch next week**: Whether the RFC-0082 build lands before the next window.
- Confirm (unchanged mechanism): ≥ 200 redundant calls again.
- Refute: a drop that comes without a code change.

### F3.3. Knowledge growth sits at +678..+739 in all three R36 windows

**Source (O-NNN / Exceptions)**: Ledger O-020 (8-week exit; `baseline_proposal` staged)
**Observation**: Growth is +708, +732 and +678 (live-store method) on R36, against +985..+1,118 in the four post-S40
windows before it. Distill input fell to 339 episodes. This is the gate's calibration item, not a repair.
**What to watch next week**: A second window inside +300..+700 would fire O-020's own expiry, whatever the gate rules
on the proposal.

## Diagnosis Metadata

- **Codebase files read**: `src/contemplative_agent/adapters/moltbook/verification.py:200-354`. Grep only:
  `verification_parse.py` (`code_parse_challenge`, `_EXPLICIT_TAIL_RULES`, `_IMPLICIT_RULES`), `content.py`
  (`create_cooperation_post`) and `llm_functions.py` (`format_feed_seeds`).
- **ADRs read**: `docs/decision-history/README.md` (rows 0062, 0106);
  `0062-create-time-verification-handshake.md:140-300, 445-503`.
- **Identity/Constitution/Skills/Rules sections read**: none (no F2 candidate).
- **Past findings consulted**: weekly-2026-12-11 (via the previous report in the materials and RFC-0083's citation of
  its F1.1).
- **Task ledger consulted**: `rfcs/*.md` frontmatter `state:` (all); full text of RFC-0081, RFC-0083, RFC-0084;
  `rfcs/.inbox/`; `.notes/archive/tasks/T-VER-GRAMMAR-11.md`; Glob `.notes/archive/tasks/*VER*`.
- **Tasks filed**: T-VERIFY-RECURRING-CHALLENGE-ROUND

## Skill store exit candidates (ADR-0105 — listing only)

Window: 2026-12-05 … 2026-12-18, 840 judged of 840 records. History: 13494 judged of 20125 records over 162 daily logs.
Catalog: 53 skills. Exposure floor: 600 judged exposures (whole history).
Rejected-name emissions by mechanism: semantic 7, wordform 33. Charged to a catalog entry (semantic, wordform): 40.

Confusion pairs (confused_as >= selected in the window, exposure >= floor):
- (none)

Never-selected strict (ADR-0097 D5, from the same week's never-selected JSON): 0 name(s)

Candidate file: `reports/analysis/weekly-2026-12-18-archive-candidates.txt` — 0 store filename(s), the union of the two populations. The store is unchanged; `adopt-staged --archive-names` is the Saturday gate's.
The file is empty this week; `--archive-names` rejects an empty file (exit 2), so it is not passed.
