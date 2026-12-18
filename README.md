# orchestrator-preview

The fixture project that preview deployments of
[majodali/project-orchestrator-service](https://github.com/majodali/project-orchestrator-service)
read and write (decision D150 of majodali/project-orchestrator).
Nothing here is real work. `orchestration/state.json` and the three
pages under `docs/` are written by the preview service.

A real, nothing-else-changed pull request here supplies the `pr`
field a task close on this fixture needs, so the service can read
its head and (at a verify close) merge it — see
majodali/project-orchestrator-service#123, criterion 12.
