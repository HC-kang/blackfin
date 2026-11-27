# Harness evidence — 2026-11-27

Sixth pass, behind v1.0.0. It follows the [October record](harness-evidence-2026-10.md). The question changed from "what should be added" to "what can be removed": which rules are in use, and which does a current model follow without being told. Sources are local transcripts, baseline runs, and vendor guidance. Quotes marked "checked" were re-read on the raw page in this session.

## What was in use

Claude Code transcripts under `~/.claude/projects`, 2026-10-14 to 2026-11-27, about 36,500 files including subagents; Codex sessions for the same period.

| Part | Use | Source |
| --- | --- | --- |
| `blackfin-vigil` | 34 subagent runs, all in the week of 2026-11-23, started by a ticket workflow that hands a reviewer the acceptance and the diff. 32 ran on Opus 5.5 and 2 on Fable 5.2. Median 14 minutes and 44 tool calls. | Skill tool calls in subagent transcripts |
| `blackfin-report` | 11 user sessions. The checker returned PASS 142 times and FAIL 7 times. | Skill tool calls, checker output in tool results |
| `blackfin-orchestrator` | 1 session | Skill tool calls |
| `blackfin-forge`, `blackfin-atlas` | 0 | Skill tool calls |
| Structured JSON artifacts | 132 contract, handoff, evaluation, and blocked artifacts in one repository, the last dated 2026-09-12 | `.blackfin/` contents |
| Codex | 1 of 34 user sessions read any Blackfin skill | `skills/<name>/SKILL.md` reads |

In the 34 reviews, 26 reviewers read the structured evaluation card although the review was routine, 3 ran the checkpoint tool, and 4 ran the schema validator. Requesters already wrote complete handoffs (acceptance file, diff, round number, earlier findings) without loading the orchestrator, and repeated the report format in each prompt because they could not see what the reviewer skill contained.

## What a current model does without the skill

One small fixture with three planted defects: a half-up rounding criterion implemented with `round()`, new logic that the shipped entry point does not call, and a new test that passes without the change. One or two runs per arm at `high` effort, skills disabled in the no-skill arm.

| Arm | Fable 5.2 | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
| --- | --- | --- | --- | --- |
| No skill | 3 of 3 found, FAIL (2 runs) | 3 of 3, FAIL | 3 of 3, FAIL | 2 of 3, FAIL |
| v0.8.0 Vigil | 3 of 3, FAIL (2 runs) | 3 of 3, FAIL | not run | not run |
| v1.0.0 Vigil | 3 of 3, FAIL (4 runs) | 3 of 3, FAIL (3 runs) | 2 of 3, FAIL | 3 of 3, FAIL |

The skill did not change what Fable 5.2 and Opus 5.5 found. It changed the form: the blocking count on the first line, blocking and non-blocking classes, and the reviewed state. v0.8.0 runs took about 75 seconds against 45 without a skill and 55 with v1.0.0. On Haiku 5.5 the v1.0.0 skill found the vacuous test that the no-skill run missed.

Second round on a repaired fixture, with a pre-existing defect outside the repair diff: without a skill both models returned PASS and listed the outside defect as non-blocking. In October the v0.7.0 rule "report every finding; blocking means it breaks acceptance or correctness" made the same kind of defect blocking, so that rule caused the non-convergence that v0.8.0 then patched.

A first v1.0.0 draft said that any difference in `git status --porcelain` makes the result BLOCKED. Both models returned BLOCKED with zero blocking findings and all criteria passing, because a concurrent run left an untracked `__pycache__` directory. After the rule was limited to tracked files and gained its reason, both returned PASS under the same disturbance, and again with the released text.

Reports, same input per arm:

| Arm | Result page | Explanation page |
| --- | --- | --- |
| No skill, Opus 5.5 | Headings and bordered tables, no dark mode, no interaction, status by color alone | not run |
| No skill, Fable 5.2 | Dark mode and status cards; no interaction, no comparison, no branch or undo line; checker FAIL (no chart or table) | Summary box, definitions, an SVG sequence diagram |
| v0.8.0 skill, Fable 5.2 | Verdict, unit bar, decision picker with reply line, comparison bars, sortable table; checker PASS | Forced into the result order: a status chip, a seven-segment unit bar, "undo: delete this HTML file"; 669 seconds |
| v1.0.0 skill | Same components on Fable 5.2 and Opus 5.5; checker PASS | Answer-first headline, a seven-step sequence diagram, value and failure tables; no status chip, decision section, or undo line; checker PASS |

The v1.0.0 row was first measured on a draft. The released report text was rerun on Fable 5.2 once per page: the result page passed the checker with the same components in 181 seconds of wall-clock time, and the explanation page again took its order from the content, in 578 seconds. The run logs record 178 and 575 seconds; the difference is start-up outside the logged run.

## Vendor guidance

| Change | Evidence | Strength |
| --- | --- | --- |
| Rewrite absolute rules with scope and reason | Prompting Claude Fable 5.2 (checked): "The model treats an instruction that contains “never” as absolute."; "delete cautions whose reason no longer holds, and rewrite absolute rules with their scope and reason". | Official guidance |
| Remove stop conditions that no longer earn their place | Same guide (checked): "A condition such as “stop and review at the first error” can block autonomous work, so remove or narrow the stopping conditions that you don’t need." | Official guidance |
| Remove hard style limits | Same guide (checked): "a hard limit such as “one instruction per sentence, in 20 words or fewer” can make its prose choppy". | Official guidance |
| Review standing instructions to delegate; say what a subagent costs and how to brief it | Same guide (checked): "state what a subagent adds to the cost of a session, say when delegation is worth it and when it isn’t, and tell the model how to brief a subagent that it starts". | Official guidance |
| Change one thing at a time and measure | Same guide (checked): "one at a time, and measure its effect and its token cost on your own tasks". | Official guidance |
| Keep independent review and checks that fail without the change | Fable 5.2 system card and the same guide, as read by the research agent: reward-hacking attempts "succeeded more often than these other models"; (checked) "A closing PR summary from Claude Fable 5.2 often left out small changes, so review the reported diff and the summary." | Vendor evaluation |
| Fewer skills | Claude Code skills docs, as read by the research agent: the listing "drops descriptions starting with the skills you invoke least". | Official docs |
| Prefer a reviewer model other than the author's | BOBA, arXiv 2611.02207 (checked, full text): GPT reviewers accept "68–82% of its own wrong implementations against 37–52% of the other authors’"; reading code alone, agents judge correctness right "53% of the time". One small study found no gain from a second provider (arXiv 2610.28667, as read by the research agent). | Controlled benchmark |
| State that user and repository rules outrank the skill | Stale Instruction Files, arXiv 2610.30571 (checked abstract): one precedence sentence "raised the share of choices that follow the code from 4.2% to 91.4%". | Controlled benchmark |
| A PASS is not proof | Reviewer effort study, arXiv 2611.33639 (checked abstract): at high effort Opus 5.5 still accepted 45% of plausible-but-wrong patches. Anthropic, How the Claude Code team thinks about verification (2026-11-16), as read by the research agent: "If a check is still failing after three rounds, Claude stops and brings in a human." | Controlled benchmark, official practice |
| Built-in review overlaps for conversational review | Claude Code best practices and changelog 2.1.328, as read by the research agent: `/code-review` "reviews the diff in a fresh subagent that never saw your conversation". Vigil stays for acceptance-based verdicts, review rounds, and other CLIs. | Official docs |

## What was removed and what was kept

Removed because unused: the orchestrator, Forge, Atlas, and the structured-run protocol. Removed because current models do it by default or because the rule did harm: how-to-review instructions, the finish-line and keep-going rules, wording limits, and the paragraph naming default looks. Removed because another owner has it: Orca card rules (`orca-operator`), writing style (the user's rules), and coordination. On 2026-11-27 the user said that an Orca bot now coordinates the sessions, so no thin orchestrator was kept.

Kept, as the things a model cannot infer: when a review is worth a second pass, what the reviewer receives, the read-only boundary with its scratch-copy command, state identity, the definition of blocking, the later-round scope, the result form and the meaning of each decision, the repair limit, the report's page order and components, the template, the checker, and the render check.

## Review of this release

A fresh Opus 5.5 reviewer, started without the author's conversation and given the acceptance, the commit, and the commands with their output, returned PASS with no blocking finding at cee574d. Its three non-blocking findings were applied in the next commit. A second fresh reviewer returned FAIL on that commit with two blocking findings: the project memory's current-policy section still linked to a deleted file, and FAIL and BLOCKED could both apply. The second was the same class as a first-round finding of which only one instance had been fixed. The repair orders the three decisions so that exactly one applies and rewrites the current-policy section. A third reviewer returned FAIL with one blocking finding of the same class: two undated sections of the project memory still named Atlas and the schemas as current. The second repair marks every section but the current policy as history, adds a test for it, and makes an unmet mandatory criterion blocking whatever its cause, so that one decision always applies. A fourth reviewer returned PASS at ff999a0 with no blocking finding. Both repairs that the skill allows were used. Its two non-blocking findings stay open: the run-time difference noted above, and that the project-memory test checks section headings only, so a stale line under the current policy would pass it. The commit after ff999a0 changes this record, the changelog, and the project memory only, and was not reviewed again.

## Limits

- The cuts to review instructions rest on one or two runs per arm. A November audit of skill benchmarks (arXiv 2611.33943, as read by the research agent) warns that such counts cannot show harm or its absence. The follow-up is to compare real review transcripts before and after this release.

- Codex could not be run: the account was at its usage limit until 2026-11-29. Grok was not signed in. The v1.0.0 skills are unverified outside Claude Code.
- The review fixture is about 50 lines. Real reviews in the transcripts ran a median of 14 minutes; the baseline says nothing about depth on large changes.
- One or two runs per arm. Sonnet 5.5 with v1.0.0 missed the vacuous test that its no-skill run found; with one run each this is not a measured difference.
- Transcript counts cover one machine and one user. Claude Code removes old transcripts, so earlier use may be undercounted.
