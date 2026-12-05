# The project plan

Generated from `orchestration/state.json` by `plan-state render`. Do not edit by hand: edit the state file, or use the service's tools, and run `plan-state render --write`. `plan-state check` fails when this file differs from the rendering.

Reader: the owner, and any session working on the project. The reader
knows the README. Each node is shown as its title, its identifier,
its stage and its outcome. The state file holds the rest.

## Waiting on the owner

Nothing.

## Ready, starting automatically when the loop runs

- Fixture leaf offering break down (P1-N003) [specified]
- Fixture leaf claimed in another repository (P1-N004) [majodali/project-orchestrator-service] [identified]
- Fixture leaf offering execute (P1-N005) [specified]

## In flight

- Fixture leaf for a write (P1-N002) [identified] — T001

## In progress, children carry the work

- The fixture plan this preview exercises (P1-N001) [broken-down]

## Waiting on a dependency

None.

## Blocked

None.

## The plan

### The fixture plan this preview exercises (P1-N001)

Stage: broken-down, in progress, its children carry the work.

The fixture carries one leaf offering each step a preview exercise needs, reset by every preview deploy (P2-N196).

Note: The fixture's own root (D293's reset state). Carries a budget so this project's own run exists for P6-N011's criterion 2 to read (D526: that criterion is read against a run of this fixture project, not of majodali/project-orchestrator); the far `until` date means the run is never ended by the budget itself.

- **Fixture leaf for a write** (P1-N002, identified)
  Note: Offers plan, to a planner exercise (docs/runbook.md, O-prev-7).
- **Fixture leaf offering break down** (P1-N003, specified)
  A fixture leaf a planner takes break down on.
- **Fixture leaf claimed in another repository** (P1-N004, identified) [majodali/project-orchestrator-service]
- **Fixture leaf offering execute** (P1-N005, specified)
  A fixture leaf an implementer takes execute on.

## Decisions taken

None.
