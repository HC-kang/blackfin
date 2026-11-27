---
name: blackfin-report
description: Turn a result into a self-contained HTML page a developer can scan, filter, and act on. Use when the user asks for an HTML or visual report or page, or when a result is too large to scan in chat (many items, compared metrics, several decisions); not for short answers or app pages.
---

# Blackfin / Report

A page earns its place when it answers the reader's questions faster than chat: what needs me, did it work, what changed, how sure are we, what comes next. Chat keeps the verdict, the open decisions, and the page's path.

## The page, in this order

1. Verdict: a status word with an icon, one sentence that states the outcome, and a unit bar or count of the items behind it. When the work changed something, add where the change lives and how to undo it. The verdict fits on the first screen.
2. Needs you: each open decision with its options and their consequences, as controls that compose a reply line to copy. If nothing is open, say so in one line.
3. Overview: the three to six numbers that matter, each beside its comparison.
4. Detail: the items as a table that filters by status and sorts, or as small multiples.
5. Evidence and gaps: each command with its observed output in a disclosure whose summary shows the result; what was not verified stays visible.

Choose each visual from the shape of the data with [the visual grammar](references/visual-grammar.md). The static page carries the verdict, the decisions, and the gaps, because most readers scroll and do not click; interaction only filters, sorts, compares, reveals evidence, or decides.

A page that explains or plans instead of reporting a result keeps the rules below and takes its order from the content: the answer first, then the flow or structure as a diagram. Leave out a section that has nothing to show.

## Build, check, deliver

- Start from [the template](assets/report-template.html) and replace its content. It carries the tokens, dark mode, print styles, and every component named above. Keep the page one file with no network requests. Numbers come from observed output; mark a value you did not verify.
- Page text follows the user's writing rules or an installed writing skill. Without them, write complete sentences with one idea each and keep one register: in Korean, 한다체 body text, 합니다체 for sentences in controls and hints, and noun-phrase labels.
- Run `python3 <skill-directory>/scripts/report_check.py <report.html>` and fix every FAIL. Then open the page in a browser, take a screenshot (under Orca: `orca tab create --url file://<absolute-path>`, then `orca screenshot`), and go through the render checklist at the end of the grammar item by item.
- Save the page under `.blackfin/reports/<yyyy-mm-dd>-<slug>.html` unless the user names a place; in a Git repository, add that directory once to the file `git rev-parse --git-path info/exclude` prints. Open the page for the user and give its path. Publish a link only when the user asks.
