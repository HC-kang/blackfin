# Blackfin

Blackfin is two skills for coding agents. They keep the judgment of a change outside its author's hands and make a large result fast to read.

| Skill | What it does |
| --- | --- |
| `blackfin-vigil` | Independent review of a finished change against acceptance criteria. It tells the requester when a review is worth its cost, what to hand over, and how to handle the result. It tells the reviewer how to stay read-only, what counts as blocking, and how to return PASS, FAIL, or BLOCKED. |
| `blackfin-report` | A self-contained HTML page for a result that is too large to scan in chat: verdict first, open decisions as a picker that composes a reply, numbers beside their comparisons, a filterable table, and evidence on demand. It ships a template, a visual grammar, and a stdlib checker. |

Both skills state only what a current model does not do by default. The user's instructions and repository rules outrank them.

## Install

Node.js/npm is required for the installer. The report checker needs Python 3.

```bash
npx --yes skills@latest add https://github.com/HC-kang/blackfin/tree/v1.0.0 \
  --skill blackfin-vigil --skill blackfin-report \
  --agent codex claude-code --global --yes
npx --yes skills@latest list --global
```

The example targets Codex and Claude Code; replace `--agent` with the clients you use. Rerun the command to update. Use the repository URL without `/tree/v1.0.0` only to follow development on `main`.

Upgrading from 0.x: 1.0 removes `blackfin-orchestrator`, `blackfin-atlas`, and `blackfin-forge`. Remove their installed copies with `npx --yes skills@latest remove blackfin-orchestrator blackfin-atlas blackfin-forge --global`, or keep installing a 0.x tag if you still run structured JSON artifacts.

## Use

```text
Get a blackfin-vigil review of this change before the merge request.
Use blackfin-report to show this result as an HTML page.
```

A requester starts the reviewer as a subagent or session that begins without the requester's conversation and gives it the acceptance criteria, the diff or revision, and the commands that were run with their output. The reviewer starts each criterion at FAIL, probes beyond the shipped tests, and reports the decision with the number of blocking findings on the first line. A later round reviews the repair diff and the earlier blocking findings.

## What 1.0 removed, and why

Six weeks of local transcripts (2026-10-14 to 2026-11-27) showed which parts were in use: reviewers loaded `blackfin-vigil` in 34 subagent runs, 11 sessions loaded `blackfin-report`, one session loaded the orchestrator, and none loaded Forge or Atlas. No structured JSON artifact was written after 2026-09-12. Baseline runs on Claude Fable 5.2 and Opus 5.5 found every planted defect without any skill, so the review skill now carries the contract between requester and reviewer rather than instructions on how to review. The measurements and the vendor guidance behind each cut are in [November evidence](references/harness-evidence-2026-11.md); earlier passes are in the other files under `references/`.

## Development

`python3 -m unittest discover -s tests` checks the skill entrypoints (portable frontmatter, size, resolvable links, no absolute `never` rules) and the report checker. Skill changes are behavioral releases: record them in [CHANGELOG.md](CHANGELOG.md), update `VERSION`, merge reviewed changes to `main`, and tag the tested merge commit. A published tag stays where it is.
