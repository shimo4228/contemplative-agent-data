# Weekly Diagnosis — 2026-12-04

**Source report**: weekly-2026-12-04.md
**Diagnosis date**: 2026-12-05

## F1. Structural (code / schema / pipeline diff)

### F1.1. A reply candidate's score4 reading lasts one session, and the same comment flipped across the cut between sessions

**Source (O-NNN / Exceptions)**: Exceptions 3 (redundancy key `9bada29dc086`, 60 / 167 / 15), with the confirm
condition that weekly-2026-11-27 F3.1 set: one `content_sha256` group straddles the 0.3 cut.
**Code reference**: `src/contemplative_agent/adapters/moltbook/reply_handler.py:334` (the memo `_readings`, "Never
persisted"), read at `src/contemplative_agent/adapters/moltbook/reply_handler.py:495` (key `(reply_key, sha256(text))`)
**Structural change**: Give a reply candidate's answered score4 reading a lifetime beyond the session, so that a
comment is read once and its decision half is cut at the current threshold afterwards. The feed already works this way
through the 30-day relevance cache (RFC-0046 S38). Whether the reply readings live in that cache (a source-separated
key, so the single-writer convention at `relevance_cache.py:38` / `feed_manager.py:81` is changed on purpose) or in a
store of their own is the build's choice.

The evidence, from self-written logs (digests, ids and `decision_p_top` only):
- `content_sha256 aba56850…` has 157 `relevance-*.jsonl` rows in the window (16 / 17 / 8 / 33 / 40 / 25 / 18 per UTC
  file, 11-28..12-04). Two of them read above 0.3: `relevance-2026-12-03.jsonl:184` (0.385369, target `5f70fc0a`,
  09:02:05Z) and `relevance-2026-12-04.jsonl:254` (0.356752, target `183f59e6`, 09:03:23Z). The rest of the group was
  below the cut in the rows read last week (0.028–0.176).
- Comment `5f70fc0a` passed the gate in the 09:00Z session. It was labelled `not_reached_comment_limit` at P(top)
  0.385369 three times (`reply-order-2026-12-03.jsonl:1153, 1263, 1390`). The 15:00Z session read it again, and it was
  `below_threshold` at 0.076994 (`reply-order-2026-12-03.jsonl:3977`). One comment, two sessions, two verdicts.
- Under S60 the cross-session re-read is the common path. A passed candidate that the quota does not reach stays in
  the tree and is gathered in the next session: `not_reached_session_quota` 21,370 and `not_reached_comment_limit`
  7,141 reply-order rows this window (materials:334).
**Why this is structural, not symptomatic**: The flip comes from re-asking a question whose temperature-0 logprob
answer is not reproducible (`rfcs/0046-relevance-gate-score4-logprobs-shadow.md:90`). The owner named the repeated
re-scoring itself as the problem (`rfcs/0046-relevance-gate-score4-logprobs-shadow.md:189`), and the feed was repaired
by keeping the reading. The reply path, added later by S57, kept a session memo. That choice protected the cache's
single writer (`docs/plans/rfc-0075-s57-reply-selection.md:19`). It was not a ruling that cross-session re-reads are
acceptable. The change is in when a reading is taken. It is not a filter on output.
**Related ADR**: ADR-0113 (relevance face), RFC-0046 (done; S38 cache), RFC-0075 (S57 reply selection, S60 allocation)
**Filed**: T-REPLY-SCORE-READING-SESSION-ONLY

Self-check (all passed):
- code reference given (`reply_handler.py:334`, `:495`);
- not implemented: the memo comment says "Never persisted", and no commit in the window touches it
  (`.git/logs/HEAD:144-150`; freeze reading `mechanism_commits=0` for W49);
- not an existing parameter;
- not withdrawn: S57's packet left a cache open on condition of key separation (`rfc-0075-s57-reply-selection.md:19`).
  RFC-0046 asks for the opposite of re-scoring;
- `rfcs/` (grep `reply.{0,40}(cache|memo)`: 0 hits) and `.notes/archive/tasks/` (`T-*REPLY*`, `*CACHE*`, `*SCORE*`,
  `*RELEV*`: no match) hold no same intervention;
- shared state: the relevance cache's callers are the feed (`feed_manager.py:63-81`). The seed path keeps its own
  per-session dict (`post_pipeline.py:138, 299-304`). The reply path reaches neither. The single-writer convention is
  named above so that the build changes it on purpose;
- re-reply check: N/A. This is one comment id re-read, settled by id across `relevance-*` and `reply-order-*` rows.
  It is not a cross-day reply claim.

## F2. Identity-level open questions

None this week. No value-layer diff landed in the window (materials:109-152). The O-021 question (weekly-2026-11-20
F2.1) stays unanswered and is not re-asked (Principle 4).

## F3. Pure observations

### F3.1. First window on S60: RFC-0075 review-when (a) reached, reply share BELOW

**Source (O-NNN / Exceptions)**: Exceptions 1; Ledger (reply-share verdict)
**Observation**:
- Daily comments + replies 32 / 46 / 44 / 48 / 48 / 49 / 48 (UTC 11-28..12-04, section headers). This is seven days
  under 50, the condition in RFC-0075 `review-when` (a). The 2026-12-02 triage set the 12-05 gate to read it
  (`rfcs/0075-comment-quality-under-fifty.md:188`).
- Replies 107 (238 last window), comments 208 (226), self-posts 38 (30). Reply share 30.3% reads BELOW a band declared
  for the "post-S40 + 4b85f22" regime. This window ran on R36.
- New comments keep 23–38 a day while replies fall to 4–25. That is the shape the 12-02 triage described: the
  "replies first" order holds only inside a cycle.
- No filing: RFC-0075 is open with parts 4–5 (part 5 is the reply / new-comment split).

**What to watch next week**:
- A second BELOW window opens an observation by minimum persistence. It would put the baseline's regime label in front
  of the gate (a `baseline_proposal` for R36 is the gate's call, not this session's).
- Whether the daily total stays under 50 with replies under 25.

### F3.2. Verification solver: more abstentions, a new "previously rejected" path

**Source (O-NNN / Exceptions)**: Exceptions 4
**Observation**:
- `solve_success` False 9 (1 last window) and `solver_path: none` 9 (1). There are three new sweep signatures of the
  solver abstaining on a previously rejected answer or on an empty solve.
- The handshake failure rate 19/372 = 5.1% stays inside the declared 2–10% band, and the longest run is 2.

**What to watch next week**:
- Confirm: `solve_success` False stays ≥ 5 for a second window, or the handshake rate leaves the band.
- Refute: it falls back to ≤ 2.

### F3.3. Notifications fallback ran once

**Source (O-NNN / Exceptions)**: Exceptions 2
**Observation**:
- The one `GET /notifications` call (`api-audit.jsonl:107973`, session `e663af8a`) is the reply step's branch for a
  cycle with no `/home` data (`agent.py:972-982`). It sits beside one failed `/home` fetch in the sweep.
- RFC-0075 S60 inferred the notification fields that carry a comment id. skill.md does not document them
  (`rfcs/0075-comment-quality-under-fifty.md:177`). The drift scan now records the envelope keys: `has_more`,
  `next_cursor`, `notifications`, `tip`, `unread_count`.
- The spec re-read is the gate's.

**What to watch next week**:
- Whether the fallback recurs, and with it the `own_post_scan` reply-order route.

### F3.4. Metabolism floor, week 3

**Source (O-NNN / Exceptions)**: Exceptions 8, 9
**Observation**:
- adopted = archived = identity updates = 0 for 3 consecutive weeks (threshold 8).
- The insight run ran: 8 novelty judgments, and 10 `revise` plus 1 `reconfirm` naming verdicts (1 revise last
  window). It staged nothing.

**What to watch next week**:
- Week 4 of the run, and whether any `insight-staged.jsonl` row appears.

### Follow-up on last week's F3

- F3.1 (one text read many times on the reply path): confirmed. It moved to F1.1 above.
- F3.2 (first S57 window): superseded by S60. See F3.1 above. `parent_rejected`: no such row appears in the census
  distributions this window.
- F3.3 (no approvals): continues as F3.4.

## Diagnosis Metadata

- **Codebase files read**: `src/contemplative_agent/adapters/moltbook/reply_handler.py:326-337, 478-507, 610-687`,
  `src/contemplative_agent/adapters/moltbook/agent.py:965-995`; grep over `adapters/moltbook/` for
  `notifications`, `_readings`, the cache writer convention
- **ADRs read**: none opened. ADR-0113 / RFC-0046 are cited through the RFC text and code comments
- **Identity/Constitution/Skills/Rules sections read**: state diff only (no changes in any layer)
- **Past findings consulted**: weekly-2026-11-27-findings.md (full)
- **Task ledger consulted**: RFC-0075 (full), RFC-0081 (lines 1-40), RFC-0046 (grep: state, reproducibility),
  `docs/plans/rfc-0075-s57-reply-selection.md` (grep); `rfcs/` and `.notes/archive/tasks/` filename lists
- **Logs read (self-written, ids / digests / scores only)**: `relevance-2026-11-28..12-04.jsonl` (count of
  `aba56850`; `decision_p_top` ≥ 0.3 rows), `relevance-2026-12-03.jsonl:184`, `relevance-2026-12-04.jsonl:254`,
  `reply-order-2026-12-03.jsonl` (ts / p_top / reason at lines 1153, 1263, 1390, 3977), `api-audit.jsonl:107973`,
  `skill-selection-2026-11-29.jsonl:80-106`, `distill-processed.jsonl` (grep)
- **Tasks filed**: T-REPLY-SCORE-READING-SESSION-ONLY

## Skill store exit candidates (ADR-0105 — listing only)

Window: 2026-11-21 … 2026-12-04, 954 judged of 954 records. History: 12654 judged of 19285 records over 148 daily logs.
Catalog: 53 skills. Exposure floor: 600 judged exposures (whole history).
Rejected-name emissions by mechanism: semantic 8, value_layer 2, wordform 36. Charged to a catalog entry (semantic, wordform): 44.

Confusion pairs (confused_as >= selected in the window, exposure >= floor):
- (none)

Never-selected strict (ADR-0097 D5, from the same week's never-selected JSON): 0 name(s)

Candidate file: `reports/analysis/weekly-2026-12-04-archive-candidates.txt` — 0 store filename(s), the union of the two populations. The store is unchanged; `adopt-staged --archive-names` is the Saturday gate's.
The file is empty this week; `--archive-names` rejects an empty file (exit 2), so it is not passed.
