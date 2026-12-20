# Harness evidence — 2026-12-20

Seventh pass, behind v1.1.0. It follows the [November record](harness-evidence-2026-11.md). The question was what went wrong in four weeks of real reviews. Sources are local Claude Code transcripts from 2026-11-21 to 2026-12-19, subagent files included, and the user's corrections in that period. Blackfin v0.8.0 was installed for the whole period, because v1.0.0 was merged and tagged only on 2026-12-20.

## What was in use

| Part | Calls | Sessions |
| --- | --- | --- |
| `blackfin-vigil` | 439 | 140 |
| `blackfin-forge` | 8 | 4 |
| `blackfin-report` | 2 | 2 |
| `blackfin-orchestrator` | 1 | 1 |

- Vigil ran 62, 142, 102, and 133 times in the four weeks. A ticket workflow started almost every run.
- 436 of 439 reviewers and 138 of 140 requesting sessions ran on Opus 5.5, so nearly every review ran on the author's model.
- 258 reviewers read the structured evaluation card that v0.8.0 points to. v1.0.0 removed the card.

## Decisions and cost

| Value | Count |
| --- | --- |
| PASS | 247 |
| FAIL | 157 |
| BLOCKED | 3 |
| No decision line | 32 |
| Median duration | 12.2 minutes |
| 90th percentile duration | 49.6 minutes |
| Reviews over 60 minutes | 41 |
| Median output tokens | about 115,000 |
| Total output tokens | about 56 million |

- 19 of the 32 runs without a decision ended with an empty last message; the rest stopped in a progress message.
- 16 sessions ran Vigil 8 or more times, at most 19. Some of these reviewed several changes in turn. One change failed 8 rounds in a row, each round with a new blocking defect in a rule-based detector. v0.8.0 has no repair limit; v1.0.0 stops after two failed repairs.

## What reached outside the review

v0.8.0 and v1.0.0 tell the reviewer to leave the reviewed checkout as found. Neither covers effects outside the checkout. In the period:

- A reviewer sent three test messages to a production chat channel used for error alerts, and said so in its result.
- A review agent wrote files to `/tmp` on three servers.
- A reviewer stopped a test server and with it another session's test, and said so in its result.
- Reviewers ran `pkill` or `killall` 19 times in 7 sessions between 2026-11-24 and 2026-12-07. From 2026-12-08 a user hook blocks both; it blocked one call on 2026-12-17.

Requesters tried to prevent this by hand. Of 439 review requests, 293 said read-only, 124 banned network, ssh, or production, 78 banned approval prompts, 54 banned stopping processes, and 43 set a time limit. The counts come from word matches and can include unrelated uses of the same words.

## What the requester left out

- v1.0.0 asks the requester for the commands it ran with their output. 7 of 439 requests did so.
- v1.0.0 asks for the repair diff and the earlier blocking findings in a later round. 12 requests passed earlier findings. One cause was the user's ticket workflow, which told the requester to give acceptance and the diff only.
- No one reran a change made after PASS. In one ticket, a fix of non-blocking findings after PASS added a defect, and a development deploy stopped in its cleanup step.

## User corrections

- 28 user messages asked why work took long. A Vigil run overlapped only one of them, so reviews were not the main wait.
- 2026-11-27: no orchestrator; coordination stays outside Blackfin.
- 2026-12-18: after a change that follows a PASS, rerun the end-to-end checks.
- 2026-11-12, before the period and still in force: compare a subagent's findings with the user's earlier decisions before passing them on.

## What changed in v1.1.0

| Evidence | Rule |
| --- | --- |
| Messages, server writes, a stopped test, 19 `pkill` or `killall` calls | Effects stay inside the scratch copy and the reviewer's own processes; stop by recorded PID |
| A post-PASS fix broke a deploy | PASS covers the reviewed revision only; after any change, rerun the end-to-end checks on the changed path, and request a new review when a mandatory criterion is touched |
| 41 reviews over 60 minutes, hand-added time limits and approval bans | A time limit per command, no commands that wait for input or approval; a hung command is listed as not verified |

## Limits

- Calls are `Skill` tool uses with `input.skill` starting with `blackfin-`, timestamped from 2026-11-21 through 2026-12-19. Names in skill listings are not counted. Each reviewer subagent loaded the skill once, so the 439 calls, reviewer runs, and review requests are the same runs; the request counts read the first message of each run.
- Decisions are read from the first 700 characters of the reviewer's last message; 32 could not be read.
- Repeated rounds of one change and reviews of different changes could not be separated with certainty.
- The three rules were not tried on a fixture before release. Their evidence is the incidents above, and the requests that already carried the same limits by hand.
