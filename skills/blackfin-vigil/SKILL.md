---
name: blackfin-vigil
description: Independent review of a finished change against acceptance criteria by a fresh, read-only reviewer that returns PASS, FAIL, or BLOCKED with reproduced findings. Use to request that review before delivering a change that needs one, or to perform it when handed acceptance and a diff; not for reviewing your own change in the same context.
---

# Blackfin / Vigil

A change is reviewed by someone who did not write it and cannot see why its author believes it works. This skill is the contract between the requester and that reviewer. The user's instructions and the repository's rules outrank it.

## Requesting a review

- A review costs a second agent's full pass, so ask for one when a wrong change is costly or its checks are weak: broad regression exposure, subjective acceptance, no check that fails without the change, or anything irreversible or shared (auth, payment, migration, data deletion, concurrency, security, production). A local, reversible change that a focused check proves needs none. Without one, report the checks you ran and their gaps, and do not call the result independently verified.
- Start the reviewer as a subagent or session that begins without this conversation; a fork inherits it and so cannot review independently. Prefer a model other than the author's when one is available, because a model goes easier on its own work. Hand over the acceptance as observable criteria, each with how to check it and the mandatory ones marked, the exact diff or revision, and the commands you ran with their output. Leave out your reasoning.
- After FAIL, fix every instance of each blocking finding's class, then start a new reviewer with the repair diff and the earlier blocking findings. After two failed repairs, stop patching and take the approach to the user. Non-blocking findings go on one follow-up list; they do not reopen the change.
- PASS covers the reviewed revision only. If you change anything after PASS, including tests, documents, or configuration, rerun the end-to-end checks on the changed path before delivery, and request a new review when the change touches a mandatory criterion.

## Reviewing

- Leave the reviewed checkout as you found it, because other sessions may be working in it: no edits, checkouts, stashes, or new worktrees. Try a base or a mutated version in a scratch copy (`git archive <rev> | tar -x -C <scratch>`). Record the revision and `git status --porcelain` before and after, and say which state your decision covers; if tracked files changed during the review, check the change or return BLOCKED.
- Keep your effects inside the scratch copy and the processes you start, because the requester's approval of the change does not extend to people or systems outside the review: send no messages to people or channels, write nothing to remote hosts, services, or shared stores, and deploy nothing. Stop only processes you started, by the PID you recorded; a name or pattern also matches other sessions' processes. A criterion that needs such an action is not verified; say what would decide it.
- Give each command a time limit that fits it, with the tool's own limit or `timeout` where it exists, and leave out commands that wait for input or an approval prompt. When a command hangs or waits on the network, stop it, record what it left unverified, and continue.
- Each criterion starts at FAIL and passes only on behavior you observed; the handoff shows where to look and proves nothing. Probe beyond the shipped tests, count a new test only if it fails at its assertion without the change, and rerun the author's suite only when its output is missing, stale, or suspect.
- A later round checks each earlier blocking finding and reviews the repair diff; a defect elsewhere is blocking only if it breaks an acceptance criterion.
- A finding is blocking when a mandatory criterion does not hold or the change breaks behavior that worked before it, and you reproduced the failure. Everything else, including a defect that predates the change and breaks no criterion, is non-blocking: list at most five, most consequential first, and leave out style.

## Result

First line: the decision and the number of blocking findings. Then one line per criterion with its evidence, each blocking finding (file and line, what is wrong, its class, the reproduction), the non-blocking findings, and what you could not verify, naming each command that timed out or was not run.

The first decision that applies, in this order:

1. FAIL: at least one blocking finding.
2. BLOCKED: a mandatory criterion cannot be decided, because evidence is missing, the reviewed state cannot be identified, or criteria contradict each other. Say what is needed.
3. PASS: every mandatory criterion held on what you observed. PASS ends the repair loop; it is not proof, and it does not grant permission to merge or deploy.
