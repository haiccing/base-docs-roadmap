# `workbench-operational`: the design

What is left open of the design: the points of the closing review of `topic-hops`, 2026-12-01.

The rest of the design, the steps built and their plans:
`splectrum/roadmap-2` `tasks/workbench-operational/design.md`.

## Left from review

- **`scope.js --changed` and a module-only change**: resolved
  (2026-12-01): every module has its principal package, registered in
  it (`principal`, chosen with the human by function), and a changed
  module brings its principal into the inputs.
- **The variants index**: walked whole once an execution; to evaluate
  with the cache (only the positions along a walked path are needed).
- **`ensure`**: makes a bare `avro` layer, no `.layer.json`, where there
  is none; and a stop between its config's commit and its variant's
  leaves the variant unwritten (the runtime keeps the stream by its
  name all the same).
- **The registry's ring and the service state's variant**:
  `installable-packages`.
