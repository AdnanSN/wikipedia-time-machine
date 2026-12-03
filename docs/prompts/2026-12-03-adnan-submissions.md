# 2026-12-03, Adnan S, Claude Code: submitting the findings for MariaDB

**Tool:** Claude Code desktop app, model Claude Opus 5.5. The same session as [2026-12-02-adnan-licence-and-feedback.md](2026-12-02-adnan-licence-and-feedback.md).

**The request, in summary:** the morning after the overnight work, Adnan sent screenshots step by step and asked what to do next: resolving the conflict in `docs/AI_USE.md` on pull request #6 (Rahmath's row and ours: keep both), filling in the Jira form, posting the comment, forking MariaDB/skills ("fork created, push it"), opening the pull request, and finally the link https://github.com/MariaDB/skills/pull/35.

**What it did:** said which value goes into each Jira field; put the ticket description, the comment and the pull-request description on the clipboard straight from the prepared files, after copying from a rendered view had lost the line breaks of the SQL; checked the posted comment against `upstream/README.md`; pushed the branch `system-versioned-tables-tested` to Adnan's fork. Adnan filed MDEV-42788, posted the comment on MDEV-42485 and opened MariaDB/skills#35, each under Adnan's own account.

**What it produced:**

- `upstream/README.md`: the status line, the "Submitted" column for items 1 and 2, and "Submitted" in place of "To submit" in sections 1 and 2
- `README.md`: the same in "What we found for MariaDB"
- this file and its row in `docs/AI_USE.md`
- in the starter project, outside this repository: the MDEV-42788 link in its README, on branch `adnan/link-mdev-42788`

**Later the same day, item 3:** Adnan asked for the documentation notes next. The covering mail was not in Gmail, so the agent took the channel MariaDB names in its documentation repository's CONTRIBUTING.md (mariadb-corporation/mariadb-docs on GitHub; an issue, which needs no contributor agreement). It read the live page first: MariaDB had changed it on 2 December and added a page "Loading Existing History", which cover two of our six notes. It re-ran the other four on MariaDB 13.1.2 (all still hold), drafted the issue and put it on the clipboard; Adnan opened it as [mariadb-docs#1775](https://github.com/mariadb-corporation/mariadb-docs/issues/1775). Then it updated section 3 of `upstream/README.md`, its table and status line, and `README.md`, on branch `adnan/docs-notes-submitted`.

**Checked by:** Adnan reviews the diff in the pull request, and a teammate approves it before it is merged.
