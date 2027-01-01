# MTech_Marketplace

This product is built with a gated, 9-phase process, from idea to production. Each phase is delivered as
one pull request, and the next phase starts only after the owner merges it.

| Where | What |
|---|---|
| `CLAUDE.md` | The rules every Claude session and agent follows |
| `.claude/` | The 9 phase agents and the `/phase` skill |
| `templates/` | Starting point for every deliverable |
| `docs/` | The deliverables, one folder per phase |
| `gates/` | One approval file per approved phase |
| `scripts/gate-check.sh` | Shows or checks the gates (`scripts/gate-check.sh status`) |

Use `/phase status` to see where the project is, and `/phase next` to start the next phase.

## Where the process comes from

Copied from [Moaaz1996/Agents](https://github.com/Moaaz1996/Agents) at commit
[`91bc74f`](https://github.com/Moaaz1996/Agents/commit/91bc74f) with `scripts/bootstrap-product.sh`.
Updated to [`8f86ea7`](https://github.com/Moaaz1996/Agents/commit/8f86ea7) on 2027-01-01.
The copy does not update itself. To bring in later changes from Agents, open a normal pull request and
update the commit above. The [Agents README](https://github.com/Moaaz1996/Agents#readme) has the full
setup guide, including deployment settings.
