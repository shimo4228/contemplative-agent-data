# Weekly Diagnosis — 2026-12-11

**Source report**: weekly-2026-12-11.md
**Diagnosis date**: 2026-12-12

## F1. Structural (code / schema / pipeline diff)

### F1.1. The reply path's `unverified` exit leaves the reply key unmarked, so the next cycle replies to the same comment again

**Source (O-NNN / Exceptions)**: Exceptions 1 (10 of 12 unverified replies followed by a second, published reply to
the same `parent_comment_id`).
**Code reference**: `src/contemplative_agent/adapters/moltbook/reply_handler.py:1010` (the `unverified` exit returns
`_REPLY_DECLINED` and writes neither `ctx.commented_posts` nor `ctx.memory.record_commented`), read by
`src/contemplative_agent/adapters/moltbook/reply_handler.py:680` (`_reply_dedup`, which looks only at those two)
**Structural change**: Make the `unverified` exit and the code's stated intent agree. Two statements in the file now
point opposite ways:
- `reply_handler.py:89-98` and `:1011` say an unverified reply already exists on the platform, that "another try would
  post it twice", and that only a 429 carries. This is the S60 ruling on review finding C1
  (`rfcs/0075-comment-quality-under-fifty.md:175`).
- `reply_handler.py:700-702` (`_reply_failed` docstring) says the `unverified` exit "records nothing on purpose … so
  those stay retryable", which RFC-0038 kept as "current behaviour" in 2026-09 (`rfcs/0038-reply-parent-rejected-requeue.md:20`).

The behaviour follows the second. The owner picks one of these:
- (a) Write the reply key to the dedup ledger on the `unverified` exit, the same way `_reply_failed` does for
  `parent_rejected` (`:733-734`). That makes the S60 ruling true.
- (b) Keep the retry, and rewrite `:89-98` / `:1011` to say the next cycle retries an unverified reply. The feed path
  already does this on purpose (`feed_manager.py:1064-1066`: "must not poison a legitimate same-session retry").

Either way the decision is written in one place, and a test fixes it.

The evidence, from self-written logs (ids, statuses and digests only):
- 12 publish rows with a parent id read `unverified` in the window. For 10 of them, a later `published` row names the
  same `parent_comment_id` on the same UTC day (`skill-selection-2026-12-06.jsonl:53→66, 74→80`;
  `-12-07.jsonl:19→54, 73→77, 81→83`; `-12-08.jsonl:78→95`; `-12-10.jsonl:27→40`;
  `-12-11.jsonl:79→83, 86→101, 113→119`).
- On 2026-12-11 each pair shares its `reply_key_sha256` and its session, 6–23 minutes apart. The selection rows before
  the two publishes carry the same `output_sha256`, so the second pass rebuilt the same prompt for the same comment.
- Moltbook keeps unverified content out of view, so the platform now holds an invisible reply and a visible one under
  the same comment. Neither the duplicate scan nor the comment report can see it, because unverified bodies are not
  recorded.
**Why this is structural, not symptomatic**: This is about what the dedup ledger records at one exit, not a filter on
output. The second reply comes from the cycle re-gathering a comment whose key nobody marked. The code states two
contradicting intents for that same exit. Which one is wanted (no retry, or a retry because the first reply is
invisible) is a design choice that has never been made in one place.
**Related ADR**: ADR-0106 D3 (publish outcome rows), ADR-0075; RFC-0038 (done), RFC-0075 S60 (done)
**Filed**: T-REPLY-UNVERIFIED-EXIT-RETRIES

Self-check (all passed):
- code reference given (`reply_handler.py:1010`, `:680`);
- not implemented: the exit at `:1010-1012` has no ledger write. The freeze reading shows `mechanism_commits=0` for
  W50;
- not an existing parameter;
- not withdrawn: RFC-0038 left the `unverified` exit as it was before S60 *on purpose*, and S60 later declared the
  opposite intent without changing the exit. The proposal is to reconcile the two, and option (b) keeps RFC-0038's
  behaviour;
- `rfcs/` (grep `unverified`: RFC-0029, RFC-0038, RFC-0049 — none proposes this) and `.notes/archive/tasks/` (file
  names: no `*UNVERIFIED*` / `*REREPLY*`) hold no same intervention;
- shared state: `record_commented` / `has_commented_on` keys are namespaced `reply:{post}:{comment}` for replies and a
  bare `post_id` for the feed (`rfcs/0038-reply-parent-rejected-requeue.md:36-38`), so option (a) cannot suppress feed
  comments;
- re-reply check: settled by id. Same `parent_comment_id` and the same `reply_key_sha256` in self-written publish rows,
  in one session on 12-11. This is one comment answered twice, not a post reached by different counterparties on
  different days.

## F2. Identity-level open questions

None this week. No value-layer diff landed in the window (materials:109-155). The staged identity row is the gate's
decision, not a question for this diagnosis. The O-021 question (weekly-2026-11-20 F2.1) stays unanswered and is not
re-asked (Principle 4).

## F3. Pure observations

### F3.1. Reply share BELOW for a second R36 window → O-023

**Source (O-NNN / Exceptions)**: O-023
**Observation**:
- 24.5% (90/367), after 30.3% (107/353). Both windows ran on R36. The band was declared for the regime before.
- Daily totals 45–49 sit just under `DAILY_ENGAGEMENT_TARGET = 50`, and new comments take 30–38 of them a day. This is
  the shape the 2026-12-09 triage named when RFC-0075 closed (`rfcs/0075-comment-quality-under-fifty.md:193`). Part 5
  (the reply / new-comment split) was closed undone.
- No filing. The band belongs to an earlier regime, and re-declaring it for R36 is a calibration change that passes the
  gate.

**What to watch next week**:
- The gate's choice on O-023: re-declare the band for R36, or keep it.
- Refute: reply share returns into 48–65% without a code change.

### F3.2. The weekly insight run left no trace for 2026-12-11

**Source (O-NNN / Exceptions)**: Exceptions 2
**Observation**:
- `insight-novelty.jsonl` has a batch every Friday ~23:00Z from 11-06 to 12-04, and none on 12-11.
- `insight-launchd.log` stops mid-run at `Batch 9/11` of the 12-04 run, with no summary line, even though
  `insight-stages.jsonl` holds rows up to 23:06:29Z for that run. Nothing follows.
- Distill ran on schedule (`distill-processed.jsonl` last row 2026-12-11T18:52:25Z), and so did the agent sessions.
- From this session (no shell) I cannot tell a job that did not fire from a run that hung before its first write.
  On 2026-10-26 launchd jobs disappeared without any alarm.

**What to watch next week**:
- Confirm: still no `insight-novelty.jsonl` row after 2026-12-18T23:00Z, or `com.moltbook.insight` missing from
  `launchctl list`. The gate can check this directly.
- Refute: a late 12-12 run shows up in `insight-novelty.jsonl`, or the next Saturday's run writes normally.

### F3.3. Reply-path re-scoring grew again

**Source (O-NNN / Exceptions)**: Exceptions 4
**Observation**:
- 72 / 198 / 22 against 60 / 167 / 15. The top key is still `relevance_reply / 9bada29dc086`.
- The draft from weekly-2026-12-04 F1.1 (`rfcs/.inbox/reply-score-reading-session-only.md`) covers it, and it has not
  been ruled on, because 2026-W49 had no gate. Nothing new is filed.
- The two sessions with the largest repeats (`be5be269` ×22, `1ea13048` ×19) are also the two sessions behind the
  12-11 unverified → re-reply pairs (F1.1).

**What to watch next week**:
- The gate's ruling on the inbox draft. Whether max repeat stays ≥ 15.

### Follow-up on last week's F3

- F3.1 (first S60 window, reply share BELOW): confirmed. It became O-023 (F3.1 above).
- F3.2 (verification solver abstentions): `solve_success` False 6. That is ≥ 5 for the second window, so the confirm
  condition holds. The handshake rate (5.9%) stays in band. Nothing more to state.
- F3.3 (notifications fallback): did not recur. There were 0 `GET /notifications` calls in the window (Exceptions 8).
- F3.4 (metabolism floor): week 4 of 8. No `insight-staged.jsonl` row. See F3.2 for why no insight run is visible
  this week.

## Diagnosis Metadata

- **Codebase files read**: `src/contemplative_agent/adapters/moltbook/reply_handler.py:75-110, 255-295, 530-568,
  660-735, 870-1070`, `src/contemplative_agent/adapters/moltbook/feed_manager.py:1030-1071`; grep over
  `adapters/moltbook/` for `passes_verification`, `unverified()`, `record_commented`, `commented_posts.add`
- **ADRs read**: none opened. ADR-0106 D3 / ADR-0075 are cited through RFC-0038 and code comments
- **Identity/Constitution/Skills/Rules sections read**: state diff only (no changes in any layer)
- **Past findings consulted**: weekly-2026-12-04-findings.md (full)
- **Task ledger consulted**: RFC-0075 (full), RFC-0078 (lines 1-50), RFC-0038 (lines 1-40), RFC-0032 (lines 1-60),
  `rfcs/.inbox/reply-score-reading-session-only.md` (name only); `rfcs/` and `.notes/archive/tasks/` filename lists;
  grep `unverified` over `rfcs/`
- **Logs read (self-written, ids / digests / statuses only)**: `skill-selection-2026-12-0{5..9}.jsonl`,
  `-2026-12-1{0,1}.jsonl` (named fields), `api-audit.jsonl` (grep), `insight-novelty.jsonl` (ts),
  `insight-launchd.log:1940-1987`, `distill-processed.jsonl` (grep), `weekly-pipeline-audit.jsonl` (grep)
- **Tasks filed**: T-REPLY-UNVERIFIED-EXIT-RETRIES

## Skill store exit candidates (ADR-0105 — listing only)

Window: 2026-11-28 … 2026-12-11, 823 judged of 823 records. History: 13069 judged of 19700 records over 155 daily logs.
Catalog: 53 skills. Exposure floor: 600 judged exposures (whole history).
Rejected-name emissions by mechanism: semantic 3, wordform 31. Charged to a catalog entry (semantic, wordform): 34.

Confusion pairs (confused_as >= selected in the window, exposure >= floor):
- (none)

Never-selected strict (ADR-0097 D5, from the same week's never-selected JSON): 0 name(s)

Candidate file: `reports/analysis/weekly-2026-12-11-archive-candidates.txt` — 0 store filename(s), the union of the two populations. The store is unchanged; `adopt-staged --archive-names` is the Saturday gate's.
The file is empty this week; `--archive-names` rejects an empty file (exit 2), so it is not passed.
