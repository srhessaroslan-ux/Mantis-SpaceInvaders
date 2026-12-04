# Instructions for AI coding agents

Read this before you create a branch, commit, or open a pull request in this repository.
The full human rules are in [CONTRIBUTING.md](CONTRIBUTING.md); this file is the short version an
agent must follow every time.

## Jira is linked to this repo

Our Jira site is https://mantis-spaceinvaders.atlassian.net (project key `SCRUM`). GitHub is linked to it
through the **GitHub for Atlassian** app (connection pending, see SCRUM-113). Jira attaches a branch,
commit or pull request to a ticket **only if the ticket key (`SCRUM-<n>`) is written in it**. No key = the work is invisible
on the Jira card, so always put the key in all three:

| What | Format | Example |
|---|---|---|
| Branch | `mantis/SCRUM-<n>-short-name` | `mantis/SCRUM-123-eclipse-prime` |
| Commit | `<type>(<epic>): SCRUM-<n> <subject>` | `feat(gameplay): SCRUM-123 add heal nodes` |
| PR title | `<type>(<epic>): SCRUM-<n> <subject>` | `feat(gameplay): SCRUM-123 Lv20 ECLIPSE PRIME boss` |

- One PR → several keys is fine: `fix(visuals): SCRUM-43 SCRUM-50 overlapping text`.
- If you don't know the ticket number, **ask the user** before creating the branch. Don't invent one.
- Smart commits work too: `SCRUM-123 #comment heal nodes done` adds a Jira comment, but only if the
  commit's author email matches a Jira account.

## Naming rules

- `type`: `feat` `fix` `docs` `refactor` `test` `ci` `chore` `style`
- `epic` (lowercase): `optimization` `visuals` `sound` `display` `gacha` `gameplay` `cardsystem`
  (table in CONTRIBUTING). A bug takes the epic of the feature it breaks.
  No epic → leave out the brackets: `docs: SCRUM-67 update PR template`.
- PR title: 50 characters or less, imperative ("add", not "added"), no full stop.
- `.github/workflows/pr-title.yml` fails a PR whose title isn't `type(epic): subject` or ends with a
  full stop, and warns when it's over 50 characters. It does not check the epic name or the
  `SCRUM-<n>` key, so those are on you.

## Pull requests

- `main` is protected: never push to it. Branch from the latest `main`, one Jira story per PR.
- Fill in `.github/pull_request_template.md`, including the Jira link
  `https://mantis-spaceinvaders.atlassian.net/browse/SCRUM-<n>` and "Shared files touched".
- Changes to `engine/DrawManager.java`, `engine/Core.java` or `screen/GameScreen.java` must be
  called out in the PR description; every team uses these files.
- Merge method is squash and merge. The squash commit takes the PR title, which is why the title
  needs the key.

## Build and test

- Build and run (Windows PowerShell):
  `javac -d bin (Get-ChildItem -Recurse src -Filter *.java).FullName; java -cp "bin;res" engine.Core`
- Build and run (macOS / Linux): `javac -d bin $(find src -name "*.java") && java -cp bin:res engine.Core`
- Tests: `bash scripts/test.sh` (on Windows, from Git Bash). It runs every suite in `tests/` (JUnit 5
  and older test programs) and is the same script as the required `test` check in CI.
- Add or update a test in `tests/` when you change behaviour, and add a new test file to the list in
  `scripts/test.sh`, or CI won't run it.
