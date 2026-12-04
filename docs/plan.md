# The project plan

Generated from `orchestration/state.json` by `plan-state render`. Do not edit by hand: edit the state file, or use the service's tools, and run `plan-state render --write`. `plan-state check` fails when this file differs from the rendering.

Reader: the owner, and any session working on the project. The reader
knows the README. Each node is shown as its title, its identifier,
its stage and its outcome. The state file holds the rest.

## Waiting on the owner

Gated nodes:

- Fixture leaf for a write (P1-N002) [majodali/project-orchestrator-service]: T003: Scope changed during T003: the node's title, outcome, parent, repository, dependencies or documents differ from its base commit. Given status closed: Dirtying exercise for P2-N196 criterion 13 (D293 reproduction).

## Ready, starting automatically when the loop runs

- Fixture node to be broken down (P1-N003) [specified]
- Fixture node with its work in another repository (P1-N004) [majodali/project-orchestrator-service] [identified]

## In flight

- Verification of Fixture node to be executed (P1-N006) [specified] — T002

## In progress, children carry the work

- Fixture line of work (P1-N001) [broken-down]
- Fixture node to be executed (P1-N005) [verifying]

## Waiting on a dependency

None.

## Blocked

None.

## The plan

### Fixture line of work (P1-N001)

Stage: broken-down, in progress, its children carry the work.

A preview deployment has a plan to read and write that is not a real project's.

Note: Fixture for previews of majodali/project-orchestrator-service (D150). Nothing here is real work. Reset 2026-12-01 at the owner's instruction (D293), with nodes for P2-N111's criterion 12.

- **Fixture leaf for a write** (P1-N002, identified, gated: T003: Scope changed during T003: the node's title, outcome, parent, repository, dependencies or documents differ from its base commit. Given status closed: Dirtying exercise for P2-N196 criterion 13 (D293 reproduction).) [majodali/project-orchestrator-service]
  A preview run has a node it can claim, update and close.
- **Fixture node to be broken down** (P1-N003, specified)
  A specified node whose next step is a break down.
- **Fixture node with its work in another repository** (P1-N004, identified) [majodali/project-orchestrator-service]
  A node at a planning stage whose work is in another repository than the coordinating one.
- **Fixture node to be executed** (P1-N005, verifying)
  A specified node whose next step is execute.
  - check: **Verification of Fixture node to be executed** (P1-N006, specified)
    P1-N005 is verified against its outcome.

## Decisions taken

None.
