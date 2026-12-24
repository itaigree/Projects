# Projects

One page, for a phone, that says what waits for the owner and where each project stands: https://itaigree.github.io/Projects/ (with a capital P: the lowercase address is a 404)

`index.html` is the whole page. It has no build and no server: it reads GitHub's public API when it opens (one search for the pull requests, one for the open issues) and keeps the last answer in the browser for when there is no connection.

## Where the text comes from

A project's pull requests start with four Hebrew lines: `מצב`, `ממך`, `החלטה`, `הצעד הבא`. The project's `pr-status` check fails without them, and the project's ruleset (Settings > Rules > Rulesets) makes that block the merge. A project whose pull requests don't have the lines yet shows only its last change, and the top of the page says so.

- A project shows `מצב` and `הצעד הבא` from its last merged pull request that has the lines.
- The top of the page lists everything still open in **all** pull requests, merged or not. A later pull request doesn't close an earlier task, so nothing disappears by itself:
  - a task (`- [ ]` under `ממך`) leaves the list when its box is ticked in that pull request's description
  - a decision leaves the list when its line is changed to `**החלטה:** הוחלט: ...` (or `אין`)
- A pull request closed without merging doesn't count.
- Only pull requests and issues opened by the owner's account are shown, because anyone can open one in a public repo.

`readStatus` follows the same rules as `.github/workflows/pr-status.yml` in each project. Change them together.

## Adding a project

Add a line to `PROJECTS` in `index.html`, copy the check, the pull request template and the `CLAUDE.md` section from SmartLearn, and make `pr-status` a required check in the new project's ruleset.

## Limits

- GitHub allows 10 searches a minute without signing in; the page uses two or three each time it opens. If GitHub refuses, the page says so and tries again by itself.
- It reads the 300 most recently updated pull requests.
- Everything here is public. No keys or private details in the lines or in issues.

The Rubik font is served from `fonts/` under the OFL.
