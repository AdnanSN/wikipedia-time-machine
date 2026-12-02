# 2026-12-02, Adnan S, Claude Code: acting on the main-dish early feedback

**Tool:** Claude Code desktop app, model Claude Opus 5.5.

**The request, in summary** (the full session transcript is kept by Adnan): Adnan pasted MariaDB's feedback on the early main-dish submission (38 of 40). It asked for three things: add a licence file, because without one nothing in the repository can be reused; check whether our two-row reproduction in `upstream/` belongs on MDEV-29674 as a comment rather than in a new ticket, and whether it still happens on the current release; and search MariaDB's Jira for the starter project's "Division by 0" bug in a stored aggregate behind a `LEFT JOIN`, and file a ticket if there is none.

**What it found:** MariaDB's Jira, searched on 2 December 2026, already has the partition bug as MDEV-42485, filed by another team on 26 November 2026, confirmed by MariaDB on 10.11 to 13.1 and linked to MDEV-29674. Nothing on Jira matches the Division by 0 bug. With Adnan's go-ahead it pulled the official `mariadb:13.1` and `mariadb:12.3` Docker images and re-ran both reproductions on 13.1.2 and 12.3.4: both bugs are still there, with the same output as on 12.3.3.

**What it produced:**

- `LICENSE`: MIT, with the same holders as the starter project's licence
- `README.md`: a Licence section (MIT for our work; CC BY-SA 4.0 for the Wikipedia text; MariaDB/skills' MIT licence for the audited skill), and MDEV-42485 in "What we found for MariaDB"
- `upstream/README.md`: MDEV-42485 in the table and in section 1, with what a comment there can still add; the re-runs on 12.3.4 and 13.1.2
- `upstream/skill-audit/SKILL.proposed.md`: the date under the heading (MariaDB/skills asks for it on every edit) and MDEV-42485 next to MDEV-29674
- this file and its row in `docs/AI_USE.md`

**Second instruction, the same evening:** "do everything needed, dont wait for my permissions, do whatever you recommend is best and leave only things you couldn't do for me in the morning." The agent then re-ran the skill audit on 12.3.4 and 13.1.2 (5 / 5 checks, same output as on 12.3.3), confirmed that MariaDB/skills had not changed the audited file since June, prepared the pull request for MariaDB/skills as a local commit, committed this branch and pushed it. Opening pull requests, posting on Jira and forking on GitHub need Adnan's own sign-in, so those were left to Adnan.

**Checked by:** the scripts' own checks on three MariaDB versions; Adnan reviews the diff in the pull request, and a teammate approves it before it is merged.
