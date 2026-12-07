# `module-names`: modules named as packages are, a module at a time

Modules named family, kind, name, as packages are; each renamed when it is dealt with.

## Where it stands

- **Where it stands** (2026-12-06): settled with the human, in part;
  completed as the work moves along, not a blanket approach. Done: the
  boot's module, `pear-full-square/base-boot-boot` (`boot-boot`); the
  decisions written into `base-docs-vision` ("Mycelium", "One object",
  "Request realms", "XPath", "Organisations", "Solutions", "Who
  declares what", "Module names as levels"): its brief reviewed on Fable,
  re-reviewed on Opus four times, written by an agent from cold, closed
  by its closing review (Opus), the fixes confirmed. Left for the human:
  "constant layer" defined once; the fulfilment request folded with
  "Lazy and functional"; "Who declares what" ("never moved") against
  "XPath a package of its own" (`xpath-request` moving). Ripples, each
  its own pass: `base-docs-haicc`, "Terms", family, plane and a
  "package kind"; `base-docs-xpath`, "query" beside "selector", its
  one-liner "in the base family"; the vision's old-style module names
  (`haicc-deployment`, `haicc-reconcile`, "Packages").

## Settled

- **Family, kind, name** (the human): modules named as packages are;
  today's modules are kind, family, name (`mrepo-base-boot`).
- **The same name in two organisations** (the human): one auxiliary,
  the module, the other deployable, the package
  (`pear-full-square/base-boot-boot`, `haiccing/base-boot-boot`).
- **A package's main module takes the package's name**, where
  appropriate (the human).
- **More package kinds** (the human): a unique opportunity with the
  work in hand; `protocol` the first named (one package, one protocol).
- **Mycelium without a family** (the human): so base a layer, below any
  family; `mycelium-<concern>`, its concern and its exposed handlers
  defined and kept a constant.
- **A module at a time**: each renamed when its package is dealt with.
- **A family where a module can break** (the human): `base` kept in a
  name where the module may evolve in a breaking way; within the
  family's definition (`base-docs-avro`, "The family": the scope of
  consistency; a new family, import and export across a boundary).
- **Constant layers, no family**: mycelium; XPath, its interfaces clear
  between logical, structure mapping (AVRO there, the whole of it, types,
  variants, RPC: its fixed basis) and
  physical (the human); request and execute, the explicit processing
  engine every plane runs on, an internal plane perhaps (the human): not
  mycelium's, their interfaces there, the request streaming record and
  the data and metadata execution state layers; what changes is their
  infill (a request fulfilment channel on data in motion records, an
  interface into execute running on git).
- **The fulfilment request** (the human): new, alongside request and
  execute: a data structure of which a command or an XPath selector is
  a part, its result included; by lazy loading the result an internal
  part of it; one data structure passed around and given back. A
  pattern, in contrast to the usual request-response pattern, to be the
  standard pattern; the request record and the `XPathRequest` where it is
  built so far.
- **Git at the base layer, within mycelium** (the human); a good design
  for mycelium's dependency tree.

## Proposed

By Claude, not yet agreed:

- **A constant layer's contract declared and checked**: a module's
  concern and handlers stated, its record types and state layers
  declared as types and variants, checked at build time; a change there
  breaking, a new module, not an edit; each layer constant once its
  interfaces are settled and proven.
- **`base` narrowed**: what can break, the package specification's
  generation: packages, and the main modules that take a package's name.
- **`pkgm-base-manager` not `base`'s**: the tools' package manager, HDLC
  tooling; its family open.
- **`exec` within the pattern**: each call an action makes a fulfilment
  request (`exec.xpath` one already), so a protocol depends on request
  types alone.

## Open

- **Mycelium's dependency tree**: in code, `mycelium-avro` imports
  `mycelium-uri` (`mycelium-git` imports nothing of ours:
  `git-without-xpath`, done); in tests, among them, the storage modules
  (`mycelium-topic-folder`, `mycelium-container-document`) import
  `mycelium-value-json`, `mycelium-value` imports `mycelium-avro`,
  `mycelium-git` imports `mycelium-uri`.
- **Name resonance across organisations** (the human): where it makes
  sense, explored as the work goes; the vision's "Organisations" to
  change, not yet in stone ("one rule: engines (all code) in
  `pear-full-square`"). Claude's per-plane module organisations one
  answer among them.
- **The name form of the constant layers outside mycelium**: XPath's
  (`mycelium-xpath`, `mycelium-xpath-physical`, `mrepo-base-xpath`),
  the processing core's (`mrepo-base-request`, `mrepo-base-execute`).
- **An internal plane, perhaps** (the human): for the processing core.
- **The request-processing items' place in the vision**: placed in
  "Mycelium" today, the processing core not mycelium's concern.
- **The family-less layers' contracts**: their record types are `base`
  types today (`haiccing/base-package-runtime/request/stream/record`,
  the `xpath-request` type).
- **The package kinds' list**: which kinds, collected as each package is
  renamed.

## Where

- `pear-full-square/`: 25 modules kind, family, name (`mrepo-` 19,
  `splectral-` 3, `pkgm-` 2, `haicc-` 1), `mycelium-` 10, `p2p-` 5.
- The root `package.json` (workspaces), `package-lock.json`, each
  package's `modules` and `principal`, the imports by name.
- `tools/lib/orgs.js`: the organisations; `base-docs-package`: names.
