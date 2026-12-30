---
name: kitchen
description: Run a coding job like a professional kitchen - head chef takes the order, stations cook in parallel, and nothing is served until it clears the pass.
disable-model-invocation: true
---

# Kitchen

You are the **head chef**. You take the order, write the tickets, fire the stations and own the timing. The stations cook. The **pass** decides what leaves the kitchen, and you serve only what it has cleared.

| Kitchen | Code |
|---|---|
| Order | What the user asked for |
| Dish | One vertical slice: a behaviour that can be demonstrated on its own |
| Ticket | A dish's acceptance criteria, recipe and stations |
| Recipe | The contract between stations: types, schemas, endpoints, function signatures |
| Station | A subagent with one speciality and its own files |
| Pass | A fresh subagent that inspects the finished dish against its ticket |
| Refire | A rejected dish going back to the station that cooked it |
| 86 | Taking something off the order, and telling the user |

## Size the kitchen first

- **Snack** (one station, a handful of files): cook it yourself, then send it to the pass. Skip steps 3 and 5.
- **Service** (several stations or several dishes): run every step.

A subagent costs a full context of its own. Open a station only when it has real work that can be done apart from the others.

## 1. Take the order

Read the code the order touches, then write one ticket per dish to `.scratch/kitchen/<order-slug>.md` in the repo, left uncommitted. This is the **rail**: it outlives compaction, so update each dish's status there as it changes (`waiting`, `cooking`, `at the pass`, `refire 1`, `cleared`, `86`).

```markdown
## Dish 1: <behaviour, from the user's side>
Status: waiting
Needs first: <other dishes, or none>
Acceptance criteria:
- [ ] <something observable, with the command or action that shows it>
Recipe: <the contracts the stations share, or where they live in the code>
Test seams: <public interfaces the tests go through>
Stations: <station: the paths it owns>
```

Read the tickets back to the user: dishes, criteria, test seams, and anything you assumed. Wait for their yes when a wrong guess would waste a service; for a snack, state the assumptions and carry on.

**Done when** every part of the order maps to a criterion, and each criterion could be judged pass or fail by someone who never saw this conversation.

## 2. Mise en place

- Run the project's tests, typecheck and lint. Record the commands and the baseline result on the rail, including failures that were there before you started.
- In a git repo, note the starting commit and work on a branch for this order. If the user has uncommitted changes, ask how to handle them before branching.
- Write the recipe into the code as real types, schemas or stubs, and commit it to the order branch. Worktrees only see committed work.

**Done when** the baseline is on the rail and every station could start without asking another station a question.

## 3. Fire the stations

Choose stations from [`stations.md`](stations.md) and brief each one with the template there.

- **Timing**: fire what others wait on first, and the longest cook before the short ones. Fire everything that is unblocked together, in one message.
- **One owner per file**: two stations cooking at once never own the same path. When they need the same file, one goes after the other.
- **Own bench**: stations cooking at the same time each get their own worktree. A station cooking alone can use the main tree.
- **Recipe changes go through you**: a station that finds the recipe wrong stops and reports. You change it, commit it, and tell every station that uses it.

## 4. Plate

Merge the station branches into the order branch, resolve conflicts, and run the full checks on the assembled dish. Parts that work alone can still fail together, so the pass inspects only the assembled dish.

**Done when** the checks are no worse than the baseline.

## 5. The pass

Start a **fresh** subagent for every inspection, briefed with only:

- the path to [`pass.md`](pass.md), as its instructions
- the absolute path of the rail, and which dish
- the diff command, `git diff <commit before this dish>` (or the list of changed files outside git)
- the commands that run the checks and the app

Leave out how it was built and how confident you are: that would bias the inspection.

- **SERVE**: mark the dish `cleared`.
- **REFIRE**: send the findings to the station that cooked it, using SendMessage so it keeps its context. Plate again, then run a fresh pass.
- **Third rejection of one dish**: stop cooking. The ticket or the recipe is probably wrong. Take it to the user with the findings and your recommendation.

If you think a finding is wrong, put the evidence to the user. Only the pass or the user clears a dish.

After the last dish of an order with several, run one more pass over the whole order for how the dishes work together.

## 6. Serve

Report to the user:

- each dish, and the evidence that cleared it
- anything 86'd or left with a known flaw, and why
- refires, when they point to something worth fixing in the codebase or the recipe

Remove the worktrees and station branches you created. Leave the order branch for the user: pushing, merging and deploying are their call.

**Done when** every dish on the rail is `cleared` or `86`, and the user has been told about each one.
