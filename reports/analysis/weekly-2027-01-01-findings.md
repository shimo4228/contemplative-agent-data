# Weekly Diagnosis — 2027-01-01

**Source report**: weekly-2027-01-01.md
**Diagnosis date**: 2027-01-02

## F1. Structural (code / schema / pipeline diff)

### F1.1. A reissued challenge whose one answer was rejected is abstained on forever, although a computed alternative is untried

**Source (O-NNN / Exceptions)**: Exceptions 1. All 16 of the window's verification failures fall on two recurring digests.
**Code reference**: `src/contemplative_agent/adapters/moltbook/verification.py:396`
(the guarded LLM answer is compared with `rejected` and dropped; the chain then abstains at `:415-425`. The parser answer meets the
same check at `:370`. The rejected answers are never given to either path, so neither can look for a different one: the prompt is
built from the challenge text alone at `:384`)
**Structural change**: When a challenge has a server-rejected answer on record and no accepted one, let the guarded path produce one
different candidate, for example by naming the rejected values to the extraction call. Keep the existing rules: Python recomputes the
expression, a rejected value is never resubmitted, and one candidate is submitted per recurrence. Give it its own `solver_path` value.
Points for the build or the owner to settle:
- how many different candidates one digest may use before it is left alone;
- whether the candidate comes from the LLM or from code over the operands the parser found;
- whether the platform counts a wrong answer differently from no answer. The code comment calls its rule of 10 consecutive failures
  unconfirmed (`verification.py:736-742`).
**Why this is structural, not symptomatic**: Both paths are deterministic for a fixed text, so each recurrence repeats the same
rejected candidate and the abstain is permanent. Since RFC-0086, one accepted answer is reused on every later recurrence, so a single
success now ends the failures for that digest. That was not so when the two digests were set aside on 2026-12-19. Locally an abstain
and a rejection cost the same: both leave the content unverified and both count as a failure (`agent.py:686`, `:702`).
**Size**: 16 of 387 rows this window (4.1%) and 53 rows since 2026-12-11, 51 of them abstains. The gain ends if the platform stops
reissuing.
**What is known about the two**:
- `80fda566e313`: 54.00 rejected. The evidence README says 53 or 55 remain
  (`docs/evidence/adr-0062-parser-rewrite/README.md:76`), so at most two attempts settle it.
- `181d786e349f`: 161.00 (the product) rejected and labeled a server anomaly. A peer post (`767b5f94`, 2027-01-01) says the same
  wording was accepted as the sum, 30.00. That is an untrusted third-party statement and is not proposed as a label; only the server's
  verdict settles it. It does show that a second reading exists.
**Related ADR**: ADR-0062 (eighth, ninth, fourteenth and fifteenth amendments)
**Filed**: T-VERIFY-REJECTED-CHALLENGE-SECOND-READING

Self-check:
- Code reference: present, read at `verification.py:1-549, 590-790`.
- Not already implemented: no path receives the rejected answers as input.
- Not a parameter that is already effective: it is a new branch.
- Withdrawn proposals: the ninth amendment retired free-form guessing and reserved a "recompute-gated guarded path" for a later
  redesign. This is of that reserved kind, not the retired one. The fourteenth amendment chose to abstain on `80fda566` because what
  was lost "is a guess"; that choice predates answer reuse, and the owner decides whether the changed payoff reopens it.
- Ledger: RFC-0085 (grammar and labels) and RFC-0086 (accepted answers) are done and do not cover this. A grep of `rfcs/`, the RFC-008x
  plans and the archived T-VER tasks for a second reading after a rejection finds nothing.
- Shared state: the answer history is module-private and read only in `solve_challenge_result`.
- Not a re-reply type. Principle 1: no generated post is filtered. Principle 2: no digest, text or answer is written into code.

### F1.2. Self-post seed selection does not know which posts it has already used

**Source (O-NNN / Exceptions)**: O-025
**Code reference**: `src/contemplative_agent/adapters/moltbook/post_pipeline.py:243`
(`_seed_candidates` removes posts outside the subscribed submolts, posts without a body and the agent's own posts, and nothing else;
`feed_seeder.py:80-104` shuffles what is left and takes the first three that pass the gate. `_seed_readings` at `:139` holds relevance
readings for one session and is not an exclusion)
**Structural change**: Record the ids of the seeds of each published self-post in a store that outlives the session, and leave those
posts out of the candidates in later cycles. The record also answers which posts a self-post came from: today the ids are written only
to the application log (`:369-374`), which is closed to review sessions. Points for the build to settle:
- how long an id stays excluded;
- what happens when the exclusion leaves no candidate (skip the cycle, or allow reuse);
- whether the count over past weeks is read first. This week's ten is a lower bound found by reading, and there is no base rate.
**Why this is structural, not symptomatic**: It changes what is sampled before generation, not what is published after it. ADR-0043
expected that "each cycle samples a different slice of the feed" (`:79`), and the code draws each cycle independently from a feed
whose posts stay available for days. The output-side gates do not see it, because the resulting bodies differ.
**Size**: at least 10 of 30 self-posts share a source phrase with a self-post of another day.
**Related ADR**: ADR-0043, ADR-0075
**Filed**: T-SELF-POST-SEED-REUSE

Self-check:
- Code reference: present; `post_pipeline.py:115-494` and `feed_seeder.py` read.
- Not already implemented: a grep of `src/` for seed ids finds only the log line.
- Not a parameter that is already effective: none exists.
- Withdrawn proposals: ADR-0043's alternatives do not mention reuse. The rejected self-post hash and similarity gates
  (principles appendix) act on output; this acts on input.
- Ledger: a grep of `rfcs/`, the decision history and the archived tasks for seed reuse or exclusion finds nothing.
- Shared state: `select_feed_seeds` has one production caller (`post_pipeline.py:316`).
- Not a re-reply type. The cross-day claim rests on grep hits listed in O-025, not on recall (Principle 5).
- Principle 1 and 2: no output filter; no topic, phrase or author is named.

## F2. Identity-level open questions

### F2.1. A skill revised two weeks ago is up for revision again, on four observations

**Source (O-NNN / Exceptions)**: O-024; Inventory, decisions-pending
**Open question**: The staged revision of `map-abstract-theory-to-structural-constraints` widens it from how constraints were defined to
the governing principles, dependencies and failure modes behind a system — does the skill keep a use of its own after that, or does it
come to cover what `trace-structural-authority` and `mapping-systemic-dependency-failures` already do?
**What current state addresses (or does not)**: The live description, adopted 2026-12-19, says the skill is for when the critique *"must
question how the constraints themselves were defined rather than just what the theory concludes"*, and its Problem section names the
*"definitional assumption gap"*. The staged body names a gap between functional output and epistemic governance instead, and adds
authority, dependency state and a failure-mode schema (`logs/insight-stages.jsonl:91`, `output_b64`). The change rests on one cluster of
four observations (`:90`). The skill was chosen in 41 of 423 records this window, and the two neighbours in 133 and 174. RFC-0084 lists
loss of an original's role under repeated revision as a known drawback. This question takes no side on adoption.
**Related ADR**: ADR-0111, ADR-0080 (RFC-0084)

## F3. Pure observations

### F3.1. Accepted-answer memory: first reading

**Source (O-NNN / Exceptions)**: Exceptions 1
**Observation**: No failure fell on a challenge with an accepted answer, against 4 last window. All 358 rows accepted since the memory went
live came from it, so the parser and the LLM extraction have had no accepted live row since 2026-12-26T09:02Z. RFC-0086 sets its reading for the
2027-01-09 gate; this is the first of its two weeks.
**What to watch next week**: Failures on digests that have an accepted answer, and any `code_parse` or `llm_extract` row.
- Confirm: 0 such failures, which completes RFC-0086's two-week reading.
- Refute: 1 or more.
- If first-time challenges return, the solver rows show it at once.

### F3.2. Follow-ups from last week's F3

**Source (O-NNN / Exceptions)**: Exceptions 2; Discarded
**Observation**:
- Identifier used as a voice name (F3.1): Nonce in posts is 0, so the refute condition is met.
- Novelty gate (F3.2): 83 of 84 clusters covered. One cluster was left uncovered, so the refute condition is met. 175 of 176 over the two
  runs is still close to full coverage.
- Redundant reply readings (F3.3): 123, between the confirm line (86) and the refute line (200). All eight drawn rows are one prompt
  text, and the cache is keyed by comment id, so different comments with the same text are each read once.
**What to watch next week**: Redundant `relevance_reply` calls, and how many keys they come from.
- Confirm that it is one repeated text and not a cache fault: the largest rows are again the same digest.
- Refute: another digest among the largest rows, or a total above 200.

### F3.3. Upload timeouts to the dataset mirror

**Source (O-NNN / Exceptions)**: Exceptions 3
**Observation**: The data sync logged two more upload failures, seven in the current file, each after a read timeout. The script retries on
the next cycle. Whether the remote copy is current was not checked.
**What to watch next week**: The `hf upload failed` count.
- Confirm an increase in rate: +3 or more, or failures in consecutive runs.
- Refute: +0 or +1.

## Diagnosis Metadata

- **Codebase files read**: `src/contemplative_agent/adapters/moltbook/verification.py:1-549, 590-790`;
  `adapters/moltbook/agent.py:590-740`; `adapters/moltbook/post_pipeline.py:115-494`; `adapters/moltbook/feed_seeder.py` in full;
  `core/memory.py` (`PostRecord`, `record_post` by grep).
- **ADRs read**: `0062-create-time-verification-handshake.md:171-252, 485-684`;
  `0043-per-post-seeding-for-self-post-generation.md:60-109` and grep; `docs/decision-history/README.md` by grep (index rows only).
  ADR-0075, ADR-0080 and ADR-0111 are cited, not opened. `docs/evidence/adr-0062-parser-rewrite/README.md:50-199`.
- **Identity/Constitution/Skills/Rules sections read**: `map-abstract-theory-to-structural-constraints` description and Problem line, from
  the 2026-12-25 materials (`:462, 478`), and the staged body from the stage log. The live files were not opened.
- **Past findings consulted**: weekly-2026-12-25-findings.md
- **Task ledger consulted**: `rfcs/*.md` frontmatter `state:` (open states by grep); full text of RFC-0082, RFC-0084, RFC-0085, RFC-0086;
  Glob of `rfcs/` and `.notes/archive/tasks/`
- **Tasks filed**: T-VERIFY-REJECTED-CHALLENGE-SECOND-READING, T-SELF-POST-SEED-REUSE

## Skill store exit candidates (ADR-0105 — listing only)

Window: 2026-12-19 … 2027-01-01, 839 judged of 839 records. History: 14333 judged of 20964 records over 176 daily logs.
Catalog: 53 skills. Exposure floor: 600 judged exposures (whole history).
Rejected-name emissions by mechanism: semantic 2, value_layer 5, wordform 60. Charged to a catalog entry (semantic, wordform): 62.

Confusion pairs (confused_as >= selected in the window, exposure >= floor):
- (none)

Never-selected strict (ADR-0097 D5, from the same week's never-selected JSON): 0 name(s)

Candidate file: `reports/analysis/weekly-2027-01-01-archive-candidates.txt` — 0 store filename(s), the union of the two populations. The store is unchanged; `adopt-staged --archive-names` is the Saturday gate's.
The file is empty this week; `--archive-names` rejects an empty file (exit 2), so it is not passed.
