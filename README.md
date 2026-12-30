# Kitchen

A Claude Code skill that runs a coding job like a professional kitchen. A head chef takes the order, specialist stations cook, and nothing reaches the customer until it clears the pass.

## The pattern

AI agents write code quickly, and they tend to approve their own work. A restaurant kitchen has the same problem of many cooks, tight timing and one standard to meet. It solves it by separating three jobs: deciding, cooking and inspecting.

```mermaid
flowchart LR
    U[Customer] -->|order| H[Head chef]
    H -->|tickets and recipe| S[Stations]
    S -->|parts| P[Plate]
    P --> Q{The pass}
    Q -->|refire| S
    Q -->|serve| U
    Q -->|third rejection| U
```

| Kitchen | Code |
|---|---|
| Head chef | The main session. Writes the tickets, sets the timing, assembles the result |
| Ticket | Acceptance criteria that someone outside the conversation could judge |
| Recipe | The contract between stations, committed as real types or schemas before cooking starts |
| Stations | Subagents for data, backend, frontend, platform and refactoring, each owning its own files |
| The pass (chef de passe) | A fresh agent that sees only the ticket and the finished dish |
| Refire | A rejected dish going back to the station that cooked it |
| 86 | Something taken off the order, always reported to the user |

### Rules that make it work

1. **The cook never clears the dish.** Every inspection uses a fresh agent that isn't told how the code was built.
2. **The pass never fixes.** If it patched the code, nobody would have checked the patch.
3. **The recipe comes before the cooking.** Shared interfaces are agreed first, so parts made separately fit together.
4. **A dish is something the customer can taste.** Work is split into behaviours, and stations contribute parts to them.
5. **Three rejections stop the line.** Repeated failure usually means the ticket is wrong, so it goes back to the user.

## Install

As a plugin, in Claude Code:

```
/plugin marketplace add mchcnw/kitchen-skill
/plugin install kitchen@kitchen-skill
```

Then run it with `/kitchen:kitchen`.

As a personal skill, from a clone of this repo:

```bash
cp -R skills/kitchen ~/.claude/skills/kitchen
```

Then run it with `/kitchen`.

## Use

```
/kitchen Add discount codes to the cart, with an admin screen to manage them
```

You see the tickets before anything is cooked. Small jobs are cooked by the head chef alone and still go through the pass. The work ends on a branch: pushing, merging and deploying stay with you.

The skill runs only when you call it, because several agents at once use a lot of tokens.

## Files

- [`SKILL.md`](skills/kitchen/SKILL.md): the head chef's workflow
- [`stations.md`](skills/kitchen/stations.md): the stations and their brief
- [`pass.md`](skills/kitchen/pass.md): the inspection rules. Edit this to raise or lower the bar

## Status

Version 0.1.0, early.

- **Tried once:** the pass, on a small Python change with planted faults and a green test suite. It rejected the change and found every planted fault.
- **Not yet tried:** a full service with several stations, merging and a refire.

## Licence

[MIT](LICENSE)
