# Stations

Pick only the stations the ticket needs. Rename or add stations to match how the codebase is really divided.

| Station | Kitchen role | Cooks | Tastes by |
|---|---|---|---|
| Data | Garde manger (cold prep) | Schemas, migrations, queries, seed data | Running the migration up and down on a scratch database |
| Backend | Saucier (the core of the dish) | Domain logic, APIs, jobs, integrations | Tests through the public interface, plus one real call |
| Frontend | Pâtissier (what the guest sees) | UI, state, styling, accessibility | Opening the screen and using it, including empty and error states |
| Platform | Plongeur (keeps the kitchen running) | Build, CI, config, scripts | Running the script or build from clean |
| Butcher | Boucher (breaks down big cuts) | Refactors that must happen before a dish can start | Same tests, same results, before and after |

Each station writes the tests for what it cooks. A separate test station would learn about the behaviour second hand.

When a dish is small enough for one agent to hold in full, give the whole dish to one station.

## Brief template

```
You are the <station> station. Cook your part of one dish.

Ticket: <absolute path to the rail>, Dish <n>
Recipe: <paths to the contracts>. Follow it exactly. If it is wrong, stop and report.
You own: <paths>. Everything else is read-only; report changes you need elsewhere.
Bench: <worktree or main tree>. Confirm you are based on <commit> before starting, and move onto it if not.
Checks: <commands>. Baseline: <result, with known failures>

Work test first: a failing test, then the code that passes it. If a "tdd" skill is available, call it.
The test seams on the ticket are already agreed.
Taste before you send: run the checks and exercise the behaviour yourself.
In a worktree, commit to your own branch.

Report back in under 200 words:
- branch and commit, or the files changed
- each criterion you cover, with the command you ran and what it printed
- anything unfinished, uncertain or stubbed
```
