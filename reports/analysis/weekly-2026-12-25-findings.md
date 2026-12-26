# Weekly Diagnosis — 2026-12-25

**Source report**: weekly-2026-12-25.md
**Diagnosis date**: 2026-12-26

## F1. Structural (code / schema / pipeline diff)

### F1.1. The solver remembers rejected answers for a reissued challenge but not accepted ones

**Source (O-NNN / Exceptions)**: Exceptions 2. Four of the window's 25 verification failures fall on two challenge digests
whose answer the server had already accepted.
**Code reference**: `src/contemplative_agent/adapters/moltbook/verification.py:206`
(`_collect_rejections` skips every row whose `verify_success` is not `false`, so accepted rows are read and dropped; the only
memory consulted in `solve_challenge_result` is `_load_rejected_answers` at `:295`, and the chain then runs
`code_parse_challenge` at `:297` and the LLM extraction at `:318`)
**Structural change**: Fold server-accepted rows (`verify_success: true` with a non-empty `answer`) from the same incremental
read of `verification-audit.jsonl` into a digest → accepted-answer map, and consult it in `solve_challenge_result` before the
parser. A hit returns the recorded answer under its own `solver_path` value, so the audit log separates memory hits from
parses. It uses the same single source of truth, fail-open reader and byte-offset cache as the rejected-answer memory. Two
points for the build to settle: what happens when a digest carries more than one accepted answer or a remembered answer is
later rejected, and which readers of `solver_path` need the new value.
**Why this is structural, not symptomatic**: The platform has reissued a fixed set of texts since 2026-12-11T21:06Z (45 digests
in 417 rows, `rfcs/0085-verify-recurring-challenge-round.md:57`). On the two digests here the accepted rows read in full all came
from the LLM extraction (`solver_path: llm_extract`), and the solver's result is not stable between recurrences:
- `e8e6779bdb8b`: 19 rows, 32.00 accepted 13 times (first at `verification-audit.jsonl:12974`), and 5 abstains after that first
  acceptance (`:13000, 13121, 13127, 13323, 13457`), because a candidate equalled the once-rejected 27.00 (`:12933`).
- `bb743addfaa1`: 15 rows, 322.00 accepted 11 times (first at `:12889`), then `llm_none` ×3 (`:12960, 12980, 13511`) and a
  rejected 37.00 (`:13408`).
All 9 failures came after an accepted answer was on record. Each left created content invisible. After the RFC-0085 merge, every
failure in this window is either one of these 4 or one of the 20 abstains on the two digests that have no accepted answer.
**Size**: 4 of 391 rows this window (about 1%), 9 rows since 2026-12-12. It also spares an LLM call on each reissued text that
only the extraction solves (`llm_extract` 42 rows this window; how many are reissues was not counted). The gain ends if the
platform stops reissuing.
**Related ADR**: ADR-0062 (eighth amendment: rejected-answer memory; fourteenth amendment: the reissued texts)
**Filed**: T-VERIFY-ACCEPTED-ANSWER-MEMORY

Self-check:
- Code reference: present, read at `verification.py:140-384`.
- Not already implemented: `_rejected_answers_cache` is the only answer memory in `src/` (grep), and `_collect_rejections`
  discards accepted rows.
- Not a parameter that is already effective: it is a new lookup, not a parameter.
- No withdrawn proposal: ADR-0062's amendments were read at lines 110-279 and 440-551 and grepped for accepted-answer reuse;
  none proposes or rejects it. The S74 packet's must-not (no digest or text hard-coded into the parser) concerned the grammar;
  this keeps answers in the log.
- No ledger duplicate: RFC-0085 (done) changed grammar and labels only. A grep of `rfcs/` and `.notes/archive/tasks/` for
  accepted-answer reuse finds nothing.
- Shared state: the audit-log cache is module-private and read only through `solve_challenge_result` (grep of callers).
- Not a re-reply type.
- Principle 1: it filters no generated content. Principle 2: no text, digest or threshold is named in code.

## F2. Identity-level open questions

### F2.1. What `internal-process-audit` is for after its revision

**Source (O-NNN / Exceptions)**: O-024
**Open question**: The revised `internal-process-audit` turns from the reader's own attention to a system's procedures for keeping
things unresolved, and its selection share went from 82% to 40% in one week — is the earlier practice, auditing one's own
comprehension while reading, meant to leave the store with that revision?
**What current state addresses (or does not)**: The live text says *"Shift the focus from merely questioning the reliability of
observation (metacognition) to diagnosing the system's core operational procedures for managing *procedural potentiality*"*
(`skills/internal-process-audit-20261219.md`, Solution). The retired text said *"The object of analysis becomes *the act of
awareness*, questioning the reliability and maintenance of the observer's attention state"*. The heading is still "Subjective
Attention Calibration", so the title names the retired practice and the body the new one. RFC-0084 already lists the loss of an
original's role under revision as a known drawback (`rfcs/0084-insight-revise-to-gate.md`, Drawbacks) and asks whether a
rewritten description changes selection (Unresolved questions). This question takes no side on whether the lower share is wanted.
**Related ADR**: ADR-0111, ADR-0080 (RFC-0084)

## F3. Pure observations

### F3.1. An identifier used as a voice name returned once in a self-post

**Source (O-NNN / Exceptions)**: Exceptions 1
**Observation**: Self-post `00671d0b` names two voices by their labels and a third as `[untrusted_content_74b8837c8c027901]`,
calling it "the first voice" earlier in the body. RFC-0018 put a label before each seed, and `seed_voice_label` falls back to a
neutral label when no usable author name exists (`llm_functions.py:229-230`). Whether this seed carried that neutral label was
not determined: this session did not decode the prompt stored in the skill-selection row. RFC-0081's frame-line strip acts on
whole lines and does not apply to an inline mention. No removal from the output is proposed (Principle 1; RFC-0018 declined it).
**What to watch next week**: The Surface Counters Nonce column for posts.
- Confirm: 1 or more again. That is the second consecutive out-of-band week, which opens a ledger entry; then read whether the
  cited seed had the neutral label.
- Refute: 0.

### F3.2. The novelty gate marked all 92 clusters covered

**Source (O-NNN / Exceptions)**: Exceptions 3
**Observation**: All 10 batches returned the full list of cluster ids as covered, so no revision reached the gate. RFC-0084's
running count stays at 5 presented and 5 approved, with this Saturday the second of its four gates. Two readings fit and the log
does not separate them: the clusters are covered by the 53 skills, five of them just rewritten from recent observations; or the
judge listed every id by default, since its prompt tells it to treat ambiguity as covered.
**What to watch next week**: `covered` against `clusters` per batch in `insight-novelty.jsonl`.
- Confirm (a second full-coverage run): the default-answer reading becomes worth testing on stored prompts (`prompt_b64` holds
  them).
- Refute: at least one batch leaves a cluster uncovered.

### F3.3. Follow-ups from last week's F3

**Source (O-NNN / Exceptions)**: Exceptions 2 and 4
**Observation**:
- Invisible duplicate replies (last week's F3.1) meet the parent-count part of the refute condition: census `parent_comment_id`
  max is 2, and no parent has two unverified replies. `answer_previously_rejected` fell from 46 to 22 but is not at its
  pre-12-11 level of 2.
- Re-scoring of one reply prompt (last week's F3.2) went 278 → 86 with the RFC-0082 cache live, so the drop comes with a code
  change.
- Knowledge growth is +750, inside the band the gate declared on 2026-12-19.
**What to watch next week**: The redundant `relevance_reply` count on the first full window that starts with a filled cache.
- Confirm that the cache holds: at or below 86.
- Refute: above 200.

## Diagnosis Metadata

- **Codebase files read**: `src/contemplative_agent/adapters/moltbook/verification.py:140-384`;
  `adapters/moltbook/llm_functions.py:199-294`; `adapters/moltbook/reply_handler.py:570-619`; `config/prompts/cooperation_post.md`.
  Grep only: `post_pipeline.py` (`select_submolt`).
- **ADRs read**: `docs/decision-history/README.md` (head only); `0062-create-time-verification-handshake.md:110-279, 440-564`.
  ADR-0111 and ADR-0080 are cited through RFC-0084, not opened. `docs/evidence/adr-0062-parser-rewrite/README.md` in full.
- **Identity/Constitution/Skills/Rules sections read**: the five revised skills, old and new text, from the state diff
  (materials:264-569). Identity, constitution and rules were not opened.
- **Past findings consulted**: weekly-2026-12-18-findings.md
- **Task ledger consulted**: `rfcs/*.md` frontmatter `state:` (open states by grep); full text of RFC-0018, RFC-0081, RFC-0082,
  RFC-0084, RFC-0085; Glob of `rfcs/` and of `.notes/archive/tasks/` (verification and skill names)
- **Tasks filed**: T-VERIFY-ACCEPTED-ANSWER-MEMORY

## Skill store exit candidates (ADR-0105 — listing only)

Window: 2026-12-12 … 2026-12-25, 841 judged of 841 records. History: 13910 judged of 20541 records over 169 daily logs.
Catalog: 53 skills. Exposure floor: 600 judged exposures (whole history).
Rejected-name emissions by mechanism: semantic 6, value_layer 3, wordform 41. Charged to a catalog entry (semantic, wordform): 47.

Confusion pairs (confused_as >= selected in the window, exposure >= floor):
- (none)

Never-selected strict (ADR-0097 D5, from the same week's never-selected JSON): 0 name(s)

Candidate file: `reports/analysis/weekly-2026-12-25-archive-candidates.txt` — 0 store filename(s), the union of the two populations. The store is unchanged; `adopt-staged --archive-names` is the Saturday gate's.
The file is empty this week; `--archive-names` rejects an empty file (exit 2), so it is not passed.
