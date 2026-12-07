# `minimal-installs`: each package tackled made a self-contained unit

Each package tackled a minimal install: deployed, complete in documentation and types, self-contained.

## Where it stands

- **Where it stands** (2026-12-06): started. Its first minimal
  install, `base-runtime-minimal` deployed alone by the minimal boot
  (`base-boot-boot`): it unpacks itself and starts its runtime last,
  every step a record in the runtime plane's done; a host with no
  engine, taking no requests yet. Next, `base-docs-uri` deployed with
  it. Before that (2026-12-05): settled with the human. Taken up from
  `dev-tooling`'s ask, the documentation
  packages installing and their rules evaluated; the packages listed by
  their documentation's complexity, and the references between them
  analysed (423 in prose: the functional packages almost clean, the
  documentation packages carrying the web). The documentation packages
  first (below). Before the split, the design left behind in the
  earlier roadmap brought into the packages: type handlers and XPath
  into `base-docs-vision` (done); the rest a step each.

## Settled

- **A minimal install a package**: the unit of the work is an install,
  not a package; for each package tackled, the smallest install that
  makes it a self-contained unit: deployed, complete in documentation,
  in types and the rest.
- **Self-contained learnt by doing**: not defined ahead; each minimal
  install made shows what it is, and that is written as it is learnt.
- **Build time and runtime apart**: a package exists only before
  deploy, a distinct ingredient of the recipe. Its contents are a
  runtime concern; their structure a build-time concern. This task is
  the runtime side, the install; the build-time side is the package
  documentation's.
- **No references between packages**: at runtime there are no
  packages; with the packages an install needs included, a search on its
  documentation finds a term without a package named.
- **Taken in**: `installable-packages`, from the backlog.
- **The documentation packages first**, `base-docs-uri` standalone.
- **Enough packages to force self-containment**: a package boundary a
  physical barrier against mixing concerns; one concern a package makes
  it simple, short and self-contained to write.
- **XPath split, logical and physical**: `base-docs-xpath` pure XPath,
  logical, on URI only, no tie to AVRO; `base-docs-xpath-physical`, a
  documentation package of its own, selection over the stored structure,
  coupled to AVRO, which expresses that structure. XPath as the physical
  selection language is an implementation decision; other media may map
  to other languages (SQL).

## Proposed

- **Phase 1's second item**, after `dev-tooling`, whose ask it takes
  up: placed by Claude, to be confirmed.

## Open

Discussed, not settled.

- **A deployment's documentation, its `info` layer** (the human): the
  scope the deployment; the `info` layer as built used, perhaps
  amended. Its pages kept split on package, which keeps the packages'
  internal differences apart (a module's copies, a keyword's meaning);
  packages abstracted away by what they contribute to the install. The
  existing prose not merged: prose is generated per instance.
  Claude, as its primary reader, would like: one entry page, what the
  deployment is; entries by what is needed to act (what can be asked,
  what is here, what happens when); each term once; only what is
  deployed and works; typed records stored, prose generated from them,
  each carrying its package; small enough to read whole. Judged by
  roles, made for it.
- **A deployment's schema registry** (the human): the same for the
  types. Today one registry, a fixture, on all the sources, the `avro`
  layer loaded from it lazily; instead a schema registry layer at the
  deployment, the smallest runtime context, as the start. In parallel
  with the `info` layer: the `avro` layer prepopulated with the types
  its package list defines, self-contained at deploy time; added to at
  runtime as new structures are created and new types used, a type
  defined elsewhere from another registry (the platform registry, for
  instance).
