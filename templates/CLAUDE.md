# CLAUDE.md

<!-- Keep this file at most 120 lines. Move long material to docs/ and link it. -->

## Project

<!-- One paragraph: what this product is, who uses it, and what matters most (for example correctness over speed). -->

## Commands

Agents and the verifier run exactly these commands to decide whether work is done.
Rows with `yes` in **Check?** are checks; the verifier runs every check and nothing else.

| Purpose | Command | Check? |
|---|---|---|
| <!-- Run backend --> | <!-- uvicorn app.main:app --reload --> | no |
| <!-- Backend tests --> | <!-- pytest --> | yes |
| <!-- Lint --> | <!-- ruff check . --> | yes |
| <!-- Type check --> | <!-- mypy . --> | yes |
| <!-- Format --> | <!-- ruff format . --> | no |

<!-- Write commands exactly as they are typed, with the folder to run them from if not the repo root. -->

## UI

<!-- Only if the product has a UI. qc-ui reads this section. Leave the e2e command empty if there is none. -->

- App URL: <!-- http://localhost:5173 -->
- E2E command: <!-- npm run e2e, run from the folder it needs; it must save screenshots -->
- Screenshot folder: <!-- e2e/screenshots -->
- Viewport: <!-- 1280x800 -->

## Layout

<!-- Top-level folders and what lives in each, one line per folder. -->

## Conventions

<!-- Rules an agent cannot infer from the code: naming, error handling, where config lives,
     what never to edit (generated files, migrations already applied), language of code and comments. -->

## Workflow

- Every change starts as an OpenSpec change: `/opsx:propose` -> review -> `/opsx:apply`.
- Work only on tasks in `openspec/changes/<change>/tasks.md`; mark a task `[x]` only when its check passes.
- A behavior the specs do not describe is new scope: update the change's artifacts first.
- After the dev agents finish a change, always run e2e: `qc-e2e` writes and runs Playwright tests from the change's specs. Send each failure back to the dev agent that owns the area, then run `qc-e2e` again; repeat until the suite passes. A change is not done, committed or archived while e2e fails.
- Checks also run as hook gates from `.sdlc/gates.json` (written by `/ai-sdlc-kit:gates`): commit gates before `git commit`, push gates (e2e) before `git push`. A denied commit is a failed check: fix it, never bypass it. Passed or `(cached)` gates need no rerun.
- `SDLC_HOOKS=off` turns the kit's hooks off; it is for humans only, never for agents.
- A hook that asks for confirmation (hard reset, deleting tracked files, changing `.sdlc/gates.json` or `.claude/settings*.json`) is a human decision: never look for another command that does the same thing.
- Before a PR, run the verifier subagent on the change and paste its report into the PR.
- Never weaken or delete a test to make it pass.

## Agent team

<!-- Run by /ai-sdlc-kit:orchestrate. Edit the lines to match what this repo uses. -->

- `scout` (haiku): read-only lookups with file:line answers.
- `implementer` (sonnet): does one task from `tasks.md`, runs the checks.
- `verifier` (sonnet): runs the checks and compares the change with its specs.
- `qc-ui` (sonnet): runs the e2e command and inspects screenshots (needs `## UI`).
- `qc-e2e` (sonnet): writes black-box Playwright tests from the change's specs; runs after every dev round until the suite passes (needs an e2e command).
- `brainstormer` (sonnet): adds in-scope ideas to `ideas/BACKLOG.md` (needs `docs/VISION.md`).
- Opus or the main session: specs, design, security, migrations, blocked tasks, final review.
- One cycle: `/ai-sdlc-kit:orchestrate [change]`. Loop it: `/loop 30m /ai-sdlc-kit:orchestrate`.
- Ideas: `/loop 12h /ai-sdlc-kit:brainstorm`.

## Definition of done

- [ ] Every command marked as a check in Commands passes.
- [ ] The tasks for this work are checked in the change's `tasks.md`.
- [ ] Every spec scenario touched by this work has a test.
- [ ] `qc-e2e` ran on the change after the last dev fix, and the e2e suite passes.
- [ ] The verifier report is attached to the PR.

## Known mistakes

<!-- One line per mistake an agent really made here: date - mistake - rule that prevents it.
     Add a line when the same mistake happens a second time. Example:
     2026-01-15 - edited an applied migration - create a new migration instead. -->
