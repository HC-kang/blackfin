# Blackfin project memory

## Current policy

- Since v1.0.0 Blackfin is two skills: `blackfin-vigil` (the review contract for requester and reviewer) and `blackfin-report`. Routing, implementer rules, acceptance writing, and structured JSON runs were removed; do not reintroduce them without usage evidence.
- Before changing a rule, measure: usage in transcripts, a no-skill baseline, then one change at a time. Evidence for each release is under `references/harness-evidence-*.md`.
- Orca notes are mandatory at meaningful transitions and completion, including trivial work; the `orca-operator` skill owns them. Chat and this file do not replace them.
- A reviewer does not change the reviewed code, and a claim does not replace observed evidence. A worktree isolates files, not credentials or permissions.
- Validate a release with `python3 -m unittest discover -s tests`, the Codex skill validator on both skills, and install discovery through the `skills` CLI.
- Every section below this one is history, dated or marked as superseded. Files and skills it names may no longer exist.

## Policy through v0.8.0 (superseded by v1.0.0)

- Use the current release's skills and task classification (`references/task-classification.md`, removed in v1.0.0) for routing; dated entries below are historical evidence, not additional current mandates.
- v0.3 keeps routine low-impact work in one session; requested/required review or weak verification adds fresh Vigil. High-risk/high-uncertainty and explicitly structured runs retain the existing full protocol. Never downgrade an active run around blockers.
- Orca notes are mandatory at meaningful transitions and completion, including trivial work; chat and this file do not replace them. Continue already-authorized delivery after passing checks/review without inventing another approval stop.

## v0.1 decisions (superseded by v1.0.0)

- v0.1.0 is a documentation-and-schema protocol only; Orca remains the execution runtime.
- Roles are provider-independent: Atlas plans, Forge implements, and Vigil evaluates.
- Normal work uses Atlas -> Forge -> deterministic gates -> Vigil; trivial work skips Atlas and Vigil.
- Automated repair defaults to two attempts after the initial Forge implementation, then escalates.
- Installed skills are self-contained at the decision boundary and keep expanded protocol policy in small skill-local reference cards; repository-level canonical detail lives under `references/`.

## Constraints through v0.8.0 (superseded by v1.0.0)

- Acceptance criteria remain externally owned by Atlas or the human.
- Vigil never modifies implementation code, and agent claims never substitute for executable evidence.
- Orca commands must come from the installed, version-matched `orca-cli` and `orchestration` guides rather than memory.
- Worktree isolation is not a security sandbox; execution permissions require separate controls.

## Validation through v0.8.0 (superseded by v1.0.0)

- Validate all `SKILL.md` files with the Codex skill validator.
- Parse and compile all schemas as JSON Schema 2020-12.
- Exercise installation discovery and a clean project-scope install through the `skills` CLI.

## v0.1 bootstrap wrap-up — 2026-09-03

- User correction: when a complete implementation PRD is supplied to this otherwise empty repository, proceed with the implementation instead of asking them to restate or confirm the obvious intent.
- `skills@latest` discovered and copied all four skills in a clean temporary project, including each skill-local reference card. Global installation was not executed to avoid changing the user's installed skills; the same CLI exposes the documented `--global` path.
- All four skills passed the Codex skill validator. All three schemas compiled under JSON Schema 2020-12; valid examples passed and seven hard-gate, digest, checkpoint, and blocker violations were rejected.
- A cold-read and evaluation-leakage pass exposed and fixed ambiguous trivial completion, duplicate classification ownership, Forge-test circularity, missing cross-worktree artifact rules, and revision/contract identity gaps.

## Behavioral validation wrap-up — 2026-09-03

- Orca Run `run_4b5e756483ba` exercised the real HIGH_RISK route with three fresh agents: Atlas -> Forge -> deterministic gate -> Vigil. Each role loaded its Blackfin skill, used artifact-only handoff, completed its dependency-tracked task, and released its worker terminal.
- The fixture began with a reproducible refresh-token race. Atlas produced a schema-valid four-criterion contract without changing code; Forge fixed the shared-store race with a store-owned lock and passed the repository gate; Vigil did not modify protected files and independently returned PASS.
- Vigil's stress evidence was 100 rounds of 64 simultaneous rotations with exactly one success per round, 32,000 rejected consumed-token retries, correct token state, preserved API shape, and stdlib-only imports. Evaluation schema, mandatory-criterion mapping, and hard-gate consistency passed an independent coordinator check.
- Practical gap: DIRTY checkpoint generation has no canonical documented algorithm or manifest field. Vigil eventually reverse-engineered Forge's digest, but spent several minutes trying encodings; define one reproducible algorithm before calling v0.1 frictionless.
- Packaging gap: installed skill directories contain their local cards but not the root JSON schemas, so standalone agents can only validate structured artifacts when the source repository or another schema location is supplied.
- Anti-happy-path Run `run_b6dfda382082` proved the repair loop. Vigil rejected a schema-valid Forge handoff whose PASS claim contradicted execution (`1 != 2`; 32 successes in each 32-worker race), emitted a reproducible FAIL, Forge consumed that artifact without evaluator conversation and repaired/committed the root cause, and a fresh Vigil emitted PASS after 250 rounds x 128 workers (32,000 attempts).
- Role boundaries held across the failure loop: Vigil agents changed only evaluation artifacts, Forge did not alter the contract/evaluation, hard-gate semantics survived schema validation, all worker terminals were released, and PASS stopped at configured human review.
- Operational overhead is material: dispatched role workers repeatedly loaded the full current Orca CLI and orchestration guides (about 850 lines total) to perform a small worker lifecycle. A narrow worker-lifecycle card or orchestrator-supplied protocol would preserve version matching with less context and latency.

## Operational hardening wrap-up — 2026-09-03

- DIRTY worktrees now use `blackfin-checkpoint-v1`: a shipped stdlib Python tool builds a temporary Git index/tree, binds it to HEAD, excludes reserved `.blackfin/`, and rejects dirty or uninitialized submodules. CLEAN claims require the same tool to report matching HEAD and no changed files.
- Role installs are self-contained: Atlas carries its contract schema; Forge and Vigil carry their schemas, checkpoint card, and checkpoint tool. Repository-level files remain canonical, and tests fail on mirror drift.
- `TRIVIAL` is now a distinct exact-human-task route without an Atlas contract or non-trivial handoff. It is narrowly classified, baseline-bound, and accepted only after the orchestrator independently inspects the diff and reruns frozen gates.
- Mandatory gates are frozen before Forge, and orchestrator execution rather than Forge claims opens the Vigil gate. Every failed-gate or Vigil-FAIL transition back to implementation consumes a repair cycle regardless of session reuse.
- High-risk approval is pending rather than accepted: durable approval binds actor/time to contract digest, evaluation digest, and exact revision after a final state recheck.
- Fresh cold reads exposed the trivial-route, gate-ownership, retry, CLEAN-state, and stale-approval gaps; a final independent audit marked all five operational paths fixed.
- Cross-provider smoke tests: Claude Code Haiku produced an Atlas contract from the installed skill and exposed an unvalidated-output ambiguity that was fixed; Grok loaded the installed Vigil skill and correctly blocked a legacy noncanonical checkpoint without executing semantic tests or modifying implementation.
- Final local checks cover strict JSON Schema hard gates, CLEAN/DIRTY checkpoint behavior, dirty submodule rejection, installed-asset drift, all four skill validators, and a clean four-skill copy installation.
- The v0.1.0 tag CI passed but exposed GitHub's Node 20 deprecation annotation for `actions/checkout@v4` and `setup-python@v5`; main should use their Node 24-based v6 releases. This is CI maintenance, not an agent-behavior version change, so do not move the published v0.1.0 tag.

## Fable/Astra orchestration audit — 2026-09-08

- Orca Run `run_200af58f63b0` launched fresh `gpt-6-astra` and `fable` low-effort workers against the same read-only Blackfin routing audit. Both concluded `TRIM`: keep the trivial fast path and full high-risk/high-uncertainty routes, but allow a bounded normal-lite route that folds Atlas into an externally owned or orchestrator-authored contract while retaining independent evaluation.
- Astra completed its tracked audit in 39 seconds. The normal Fable `worker-start` failed at Claude Code's workspace-trust prompt (`agent_prompt_stalled`); a tracked noninteractive retry produced the audit but denied web/out-of-worktree reads and `worker_done`, requiring lifecycle-only recovery from the same terminal. Treat provider startup/permission preflight as operational evidence, not a Blackfin role failure.
- Confirmed protocol defects: `NORMAL` is too coarse for localized changes with explicit acceptance and focused tests; `references/orca-integration.md` advances from a Forge gate claim without showing the orchestrator's independent gate execution; and the Forge handoff schema requires every recorded check to pass although policy permits optional failed/unrun checks when mandatory gates pass.
- Rejected stale worker findings: installed role schemas are now self-contained, and current policy already prevents role workers from loading full Orca guides solely for lifecycle commands.

## v0.2 lean protocol — 2026-09-08

- Supersedes v0.1 routing above: trivial edits stay in the current session without JSON/workers; clear NORMAL work uses a coordinator-authored contract, Forge, actual gates, and fresh Vigil. Atlas remains for uncertainty/high risk, and shared-state concurrency remains HIGH_RISK. No new task class or orchestration runtime was added.
- Reuse trustworthy runner-observed evidence at the exact revision; Forge summaries alone still cannot open the Vigil gate. Preserve externally owned criteria, hard mandatory gates, revision identity, human approval for high risk, and the shared two-repair limit.
- Artifact schemas are 0.2.0; optional empty metadata can be omitted, handoff checks explicitly declare `mandatory`, and optional diagnostics cannot conceal mandatory failures. Checkpoint format remains v1.
- Prior Fable/Astra audit was read-only, not a paired implementation benchmark. Fable required operator-assisted lifecycle recovery, so it does not establish clean autonomous provider startup/completion. Never bypass trust or impersonate worker completion.
- Real Orca Run `run_db651489fdf8` exposed an untested operational defect: Git rejects an excluded `.blackfin/` path when that directory is ignored. Enumerate eligible tracked/nonignored paths first and pass NUL-delimited literal paths to the temporary-index add; do not force-add ignored data or suppress errors. Regression tests cover ignored artifacts/caches, deletions, literal paths, and unchanged real index.
- Independent protocol review and checkpoint follow-up passed. The latter additionally probed unusual path names, file/directory swaps, staged-index preservation, clean/changed submodules, and dirty/uninitialized rejection.
- Role entrypoints decreased from 131 to 71 lines. `/Users/ford/agent-skills/orca-operator/SKILL.md` and its separate installed copy now share 19 lines, down from 187; the previous source is retained at `/tmp/blackfin-orca-operator-v0.1-backup.md`. The external skills directory has no Git repository, so that edit is separate from the Blackfin release.
- The real NORMAL smoke completed after the checkpoint prerequisite was repaired: Forge produced a schema-valid handoff, coordinator executed frozen gates and checked identity, and a fresh Vigil from a clean four-skill installation passed 50 independently derived boundary cases without repeating the suite. Contract/criterion mapping and before/after revision checks passed; workers reported their own lifecycle outcomes and were released. This is one bounded workflow smoke, not a general performance benchmark.

## Post-merge status — 2026-09-08

- User merged PR #3 at `7af671034c61f33cd116b04a4a18debed28d129c`; main CI run `34198669927` passed. At this status check the remote still had only v0.1.0 and no GitHub releases: merging does not automatically create v0.2.0. Do not describe the release as published until its tag exists.
- For targeted global updates, rerun `skills add` with the local source path for orca-operator or the Blackfin `/tree/main` URL and all four skill names. This avoids pulling into the existing feature worktree; the user requested commands, not installation execution.
- Installation correction: omitting `--agent` broadened this user's global installs across many agent targets and produced per-skill PromptScript failures (project-only), even though the shared skills and supported agent links succeeded. Recommend explicit `--agent codex claude-code` for those intended clients; a PromptScript failure does not mean the other targets failed. Do not remove already-created links without user approval.

## Orca note requirement audit — 2026-09-10

- Compression weakened an operational invariant: old orca-operator explicitly required worktree checkpoint updates at meaningful transitions and completion; the current source/install retains only concise Korean comment style. The transition rule survives in repository-only `references/orca-integration.md`, not the installed Blackfin orchestrator. Preserve explicit note-writing triggers when trimming skills; formatting guidance alone is not a recording obligation. This turn diagnosed the gap without changing skill behavior.
- Restored the obligation after user approval: task owner reads the current Orca comment on start/resume, records meaningful transitions and completion (also trivial tasks), preserves unresolved items, and verifies persistence. Shared-worktree notes belong to the coordinator; chat and project memory are not substitutes, and failed writes must be surfaced. Synced orca-operator source/install and Blackfin orchestrator source/install; four skill validations, source/install comparisons, and diff checks passed. Orca 1.4.199 accepted the actual start/final comments and a separate worktree-show returned the exact final note. Repository edits remain uncommitted/unpushed; installed copies already include the rule.

## v0.2.1 release preparation — 2026-09-11

- Ship the restored note obligation as patch 0.2.1; artifact `schemaVersion` remains 0.2.0 and checkpoint format remains v1. Release/package versions do not require relabeling compatible artifacts.
- Scope the stable global install example to explicit supported agents; provider targeting in an install example does not couple models to Blackfin roles.
- All three regression-test methods, changed-skill validation, source/install comparisons, four-skill discovery, and diff checks passed. Tag only the reviewed main commit, verify tag CI and installation from the remote tag, and keep final release state in the Orca worktree note. The separate local orca-operator source is not part of this GitHub repository.
- Published v0.2.1 from PR #4's merge commit `1f0b483ba0d9307514d26181096fb18970292246`. PR, main, and tag CI passed; installation from the remote tag produced all four source-identical packages for both Codex and Claude Code. GitHub release: https://github.com/HC-kang/blackfin/releases/tag/v0.2.1. Existing tags were not moved; v0.2.0 remained an untagged main milestone.

## Harness research and v0.3 review — 2026-09-12

- [Research and limits](../references/harness-review-2026-09.md): OpenAI's September 11 Astra guidance supports narrower discovery and conditional procedures; Anthropic's long-running experiments retain review where it adds value. The AGENTS.md paper v2 finds no statistically significant success-rate benefit versus no context and increased cost; do not repeat the stronger v1-era claim that context universally worsens performance.
- Routine NORMAL work now avoids mandatory workers/JSON/checkpoints; review triggers and structured high-risk/high-uncertainty paths remain. This is a policy change, not a measured performance improvement. Keep active runs on their selected rules and distinguish ending repairs from continuing authorized delivery.
- Orca Run `run_0df393c4a5a2`, task `task_456468bd1cdc`, independently exercised freshly installed skills on a zero-limit preview bug. The worker selected NORMAL, made a one-line fix, reused the existing regression check, wrote fixture memory, and sent its own successful worker_done without creating Blackfin JSON artifacts or extra role workers. Coordinator execution confirmed the test result; this is one bounded smoke, not an A/B benchmark.
- The local Orca operator source defers lifecycle mechanics to current Orca guides while preserving verified worktree notes, unresolved items, and authority boundaries. It is separate from this repository and must be installed from its local source, not assumed updated by a Blackfin release.

## v0.4.0 invariants rewrite — 2026-09-17

- Second harness research pass (4 parallel agents: OpenAI/Astra, Anthropic/Claude 5, independent evidence, Claude Code spec) recorded in `references/harness-evidence-2026-09.md`. Dying: step recipes, verification/approval nagging, long descriptions, repo-overview context, forced resets. Surviving: fresh read-only reviewer for hard work, evidence over claims, acceptance before non-trivial work, single writer, counter-default-only instructions, user-over-skill precedence, persistent notes.
- Each SKILL.md is now a short invariant set (15–37 lines); frontmatter limited to `name`/`description` because the Codex `quick_validate.py` rejects other keys (Claude-only fields such as `context: fork` are unusable in shared packages). Descriptions must avoid `: ` (YAML mapping error) — caught once on orca-operator.
- New package test enforces portable frontmatter, ≤60-line body, resolvable links, and the orchestrator note obligation (guard for the 2026-09-10 regression). Routing labels kept for schema compatibility; the decision is framed as two questions (consequence, verification strength).
- Control runs with no skill (Fable 5.1) already fixed a boundary bug with evidence and FAILed a planted defect by probing; GREEN runs with the new skills kept that behavior and added route statement, no ceremony, whole-diff findings. Two runs, not a benchmark.
- Released via PR #6 squash merge `5ea8f46`, tag `v0.4.0`, GitHub release; installed globally for codex + claude-code (all other agent dirs symlink `~/.agents/skills`). `orca-operator` now lives in a new local git repo at `~/agent-skills` (tag `orca-operator-v0.2.0`) with a one-line note recipe (state | evidence | next) and card-status sync; installed from the local path.

## v0.5.0 model-guidance update — 2026-09-23

- Sources: Opus 5.5 guide (2026-09-22), GPT-6 prompting guide + Astra skills post + Sol/Luna pages, Grok 4.7 page; summary and limits in `references/harness-evidence-2026-09.md#update-2026-09-23`. WebFetch summaries drop detail; read the raw page (`curl`, or OpenAI's `.md` suffix) before quoting.
- Added counter-default rules only: finish line + stop rule (blocker, approval, destructive/out-of-scope), task list in a file, report leads with user needs, read-only fan-out with evidence check, Forge no first-implementation stop and no mirror tests, Vigil file/line/cause/repro findings, rule-vs-interpretation pause attribution, mid-run change handling, effort-level preflight. Skipped writing-style prompts (user-owned) and Grok (API-only guidance).
- orca-operator reviewed, no change needed. Tests, four validators, diff check passed; no behavioral smoke run for this release.
- User correction (same day): harmonize with Orca's built-in orchestration rules (`orca skills get orchestration`, coordinator-loop and placement references; Orca 1.4.207) before writing agent rules. Subagents are not read-only by default; only reviewers are. Orca allows non-overlapping parallel investigation or implementation with named edit ownership, separate worktrees/PRs for conflicting writes, review results that authorize synthesis but not coordinator edits, handoffs that end at the accepted send, `--model` only when the user named one, and dispatched workers that ask the coordinator and report via `worker_done`. Blackfin now says "one owner per write", not "one writer per worktree". orca-cli's "failed comment update is not an error unless the user asked" is consistent because this user requires notes.
- Install targets: codex, claude-code, grok. The user dropped agy (2026-09-23); do not install there. orca-operator (unchanged, `c4966d8`) was reinstalled from `~/agent-skills`; Orca `orchestration` stays Orca-owned.

## v0.6.0 reports, notes, and research pass — 2026-10-14

- Research (3 parallel agents: vendor guidance/user reports, papers, information design) recorded in `references/harness-evidence-2026-10.md`. Read raw pages; several claims needed correction (e.g. the "85% never interact" figure is a misquote; Aisch 2017).
- Orca notes: local data showed 54 of 65 in-progress worktrees with no note and this worktree's note stale through all v0.5 work. Root cause is triggering, not wording: orca-operator's description now triggers on any Orca worktree (ORCA_WORKTREE_ID/TERM_PROGRAM=Orca). Note format `state: change | command → result @sha | 다음: next`, rebuilt from repo state plus carried unresolved items; stale = branch/claims disagree (newer HEAD only ages evidence); one writer per card; `--unread` when the user must act. A skill trigger alone may still miss sessions; a global instruction line or session-start hook is the reliable fix (offered to the user, not applied).
- blackfin-report baseline: 4 runs without the skill produced no text dump (prose 10–31%); real gaps were no dark mode 4/4, no interaction in Claude pages, remote fonts, and a prose-input page with no data encoding. With the skill 4/4 passed the checker with 0 warnings and 11–17 controls. Do not claim the skill fixes text dumps the baseline did not show.
- Mistake: a heuristic HTML checker reviewed adversarially has an unbounded edge-case tail. Vigil rounds 1–4 each found new blocking checker cases (bypasses, false positives, then regressions from the fixes); the repair budget stopped the loop and the user chose targeted fixes verified by exact-count tests and mutation checks. Lessons: state a checker's scope in its docstring, test exact values rather than thresholds, mutation-test every FAIL branch, and check that a fix's new code respects existing conditions (visibility).
- `codex exec` in a backgrounded shell waits on stdin forever; pass `< /dev/null`. macOS has no `timeout`. Headless Chrome cannot go below ~500px window width; measure mobile layout inside a 390px iframe. Grok CLI was not signed in, so Grok was not exercised.
- Released v0.6.0 (PR #8, a0dc325), v0.6.1 (PR #9, 22cb8f7: template metadata labels wrapped per character at 390px, found by the render check of this release's own report), and v0.7.0 (PR #10, 9801ee1: ASD-STE100 wording for report pages at the user's request; Codex note-style endings 26 → 6 in a 1-run micro-test, Claude already formal). orca-operator v0.3.0 tagged locally (e177c33). Installed from tags for codex, claude-code, grok; copies identical in all three directories.
- Post-install discovery check matters: Codex listed all six skills, but Claude Code listed only blackfin-report and returned NOT FOUND for orca-operator because the user's `~/.claude/settings.json` `skillOverrides` marks Blackfin and Orca skills `user-invocable-only`. Skill trigger changes cannot reach Claude Code for those skills; changing the setting is the user's decision.

## Skill review — 2026-10-17

- Review only, no skill edits yet: report `.blackfin/reports/2026-10-17-skill-review.html` (checker PASS, rendered and checked at 390px). Inputs: fresh Codex read-only audit (14 findings, 9 verified by reproduction or source reading, 5 deferred), two research agents (20 curated findings, 11 proposed), and fresh-session trigger probes.
- Mistake: making orca-operator model-invocable did not make it fire. Fresh `claude -p` ×2 and `codex exec` ×1 in this Orca worktree did a small file task with no skill load and no card access, because the description's cue is an env var the model cannot see. A trigger must name something in the model's context; for Orca, use a SessionStart hook that checks `ORCA_WORKTREE_ID` (Claude and Codex both support SessionStart; Codex hooks need `/hooks` trust).
- orca-operator never names `--workspace-status`; guessing `--status` failed (`Unknown flag --status for command: worktree set`). Name exact flags in skills (arXiv 2610.04832: rules naming a command or path hold across model generations).
- blackfin-report fixes Korean prose to 합니다체, but the user's global style is now K-STE (reports in 한다체, UI text in 합니다체). User rules outrank the skill; the review proposes deferring to the user's writing rules with a K-STE-shaped fallback.
- Research to apply if approved: Anthropic's code-review post (2026-10-15) found ~59% of re-review findings were code present since the first pass; diff-only re-review plus a 3-round cap raised one-round pass from 65% to 78%, which matches the v0.6.0 four-round Vigil loop. Claude Code 2.1.302 enables fork subagents everywhere; a fork inherits the conversation, so Vigil must not be one.
- Codex CLI 0.160: `codex exec` has no `--full-auto`; use `-s workspace-write`. Its read-only sandbox blocks live `orca` queries (`runtime_access_denied`).
- Orca 1.4.224: `worktree set --comment` without `--unread` cleared an existing unread flag. Pass `--unread` in the same command as the note, as the orca-operator example does.

## v0.8.0 release — 2026-10-17

- User approved all three review decisions: SessionStart hook for Orca sessions, report wording deferred to the user's writing rules with a K-STE-shaped fallback, and the full fix set released as Blackfin v0.8.0 plus orca-operator v0.4.0.
- Hook probes: with `scripts/session-start.sh` registered, fresh `claude -p` loaded orca-operator, read the card, and updated it in 2/2 runs (0/2 before). Codex loaded the skill in 1/1 run in a copied CODEX_HOME. In the real `~/.codex`, stale `hooks.state` entries for `config.toml:session_start:0:0` and `:1:0` made Codex skip the new hook even with `--dangerously-bypass-hook-trust`; the user must trust it once in `/hooks`. `codex exec -c 'hooks.SessionStart=[...]'` is a quick way to prove a hook runs.
- Baseline comparison (1 run per arm): with a pre-existing `fmt_pct` defect outside the repair diff, old Vigil marked it blocking (Codex FAIL, Claude BLOCKED) and new Vigil marked it non-blocking in both CLIs; both Claude arms also caught an acceptance overlap the fixture introduced at `pct(-1, 0)`, which new Codex missed. Report wording in Codex without user rules: old skill wrote 14 body sentences in 합니다체; new skill wrote 8 in 한다체 with hints in 합니다체, and moved the undo path next to the commit.
- Mistake: the first repair fixed only the two strings Vigil quoted, and round 2 found the same class in script-written button text. When a finding names a class, sweep every instance (static markup and strings the script writes) and add a class-level test.
- Vigil rounds: Codex FAIL (decision-option register), Claude FAIL (button feedback `복사됨`), Codex PASS at a710f2b. Two repairs used. `codex exec -C <scratch>` needs `--skip-git-repo-check` outside a Git repository.

## v1.0.0 essence cut — 2026-11-27

- User request: make Blackfin work well on Fable 5.2 and newer by removing what is not needed. Decision basis was usage first, then ablation, then vendor guidance; details in `references/harness-evidence-2026-11.md`.
- Usage mining pattern (reusable): count `"name":"Skill","input":{"skill":"<name>"` in `~/.claude/projects/**/*.jsonl`, and include `*/subagents/*.jsonl`. The first count without subagent files showed Vigil at 0 runs; the real number was 34. Skill names also appear in every session's skill listing, so plain name matches are not usage. For Codex, count reads of `skills/<name>/SKILL.md` and exclude your own test directories.
- Findings: Vigil 34 subagent runs in one week (ticket workflow), report 11 sessions, orchestrator 1, Forge and Atlas 0, no structured artifact since 2026-09-12. 26 of 34 routine reviewers still read the structured evaluation card, so a pointer to unused machinery costs real reads.
- Ablation: Fable 5.2 and Opus 5.5 find planted defects without any skill; the skill's value is the contract (decision meaning, blocking definition, round scope, state identity, result form). On Haiku 5.5 the skill still improved detection.
- Mistake: the first v1.0.0 draft wrote "a difference in `git status --porcelain` makes the result BLOCKED". Fable 5.2 and Opus 5.5 obeyed it literally and returned BLOCKED on a passing change because a concurrent run created `__pycache__`. Write state rules about tracked files, with the reason, and leave the judgment to the reviewer. The test suite now rejects the word "never" in skill bodies.
- The v0.8.0 report skill forced an explanation page into the result order (status chip, unit bar, "undo: delete this HTML file"). A fixed page order needs a stated scope.
- Environment: Claude and Codex homes are now Orca-managed (`CLAUDE_CONFIG_DIR`, `CODEX_HOME` under `~/Library/Application Support/orca/...`); `skills` and `projects` there are symlinks to `~/.claude`. The Codex Orca hook now fires in real sessions (hook line seen in 8 of 34), so the October `/hooks` trust item is closed. `claude -p --disable-slash-commands` gives a clean no-skill arm; in zsh, `for e in "a 1"; set -- $e` does not split words.
- Codex was at its usage limit until 2026-11-29 and Grok was not signed in, so v1.0.0 is verified on Claude Code only.
- User decision (2026-11-27): no thin orchestrator. The user said an Orca bot ("0호", the control summary that watches the sessions) now does the coordination, so Blackfin keeps review and report only. Do not propose routing or coordination rules for Blackfin again without new evidence.
- Review rounds for this cut: PASS at cee574d, FAIL at c809957, FAIL at 06710ac, PASS at ff999a0; both repairs used. Mistake, third time since v0.8.0: a repair fixed only the instance the reviewer quoted (the PASS/FAIL overlap but not FAIL/BLOCKED; the current-policy section but not the undated sections). After a FAIL, list every instance of the class before editing, and add a test for the class. Open non-blocking finding: the project-memory test checks headings only.

## v1.1.0 Vigil rules from December use — 2026-12-20

- User decision (2026-12-20): release v1.0.0 (#13, tag `v1.0.0`) and add three Vigil rules as v1.1.0: effects stay inside the scratch copy and the reviewer's own processes, PASS covers the reviewed revision only (any later change, code or not, gets its end-to-end checks rerun), and each command has a time limit. Evidence is in `references/harness-evidence-2026-12.md`.
- Mistake: v1.0.0 passed review on 2026-11-27 and stayed on a local branch until 2026-12-20, so four weeks of reviews ran on v0.8.0 (evaluation-card reads, no repair limit). Merge, tag, and install a release in the session that gets its last PASS.
- Requesters handed over commands with output in 7 of 439 requests and earlier blocking findings in 12. One cause was the user's ticket workflow, which told the requester to give acceptance and the diff only; the user changed that rule on 2026-12-20 and now runs two reviewers of different vendors on each review. Reviewer choice stays in the user's workflow, not in this skill.
