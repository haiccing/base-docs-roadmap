# `boot-boot`: the minimal boot, a package segregated from the rest

The boot program a package of its own, `base-boot-boot`: a minimal deploy environment.

## Where it stands

- **Where it stands** (2026-12-06): its first step built and closed:
  `base-boot-boot` (`haiccing`, the program) and its module
  `base-boot-boot` (`pear-full-square`), proven on stand-in packages
  (its plan reviewed on Fable, re-reviewed on Opus; built by an agent
  from cold; closed by its closing review on Opus, signed off). Its
  second, step 1b-i of the deployment of `base-docs-uri` (2026-12-06):
  the boot calls a package's `/deploy` (the dispatcher runs its
  `deploy.js`, `/deploy` reserved), takes `<org>/<package> [<name>]`,
  and links the deployment from its own folder, `boot/boot/<name>/`.
  Each package is brought to its `/deploy` one at a time, vertically,
  as the single package deployments (`minimal-installs`) go: the first,
  `base-runtime-minimal` (step 1b-ii), unpacks itself and starts its
  runtime last (below, "Settled"). Left as ripples: `base-docs-haicc`, "Terms",
  namespace (a `boot` namespace beside `local`) and sources
  (`<work>/sources/` beside `sources.list`).

## Settled

- **The boot install has far too many packages** (the human): nine in
  the boot mrepo's list, the schema registry deployed by its `boot`
  hook. The fixtures up front not a good idea.
- **A minimal deploy environment**: the boot restructured to one, used
  for the single package deploy work.
- **The boot phases self-contained units**: work on the post-boot
  packages has no impact whatsoever on the boot packages.
- **`base-component-boot` has two faces, split**: the program
  (`run.js`) and the boot mrepo (its list, its hooks). The program is
  `base-boot-boot`, a package completely segregated from the rest; the
  boot mrepo stays `base-component-boot`, the high functionality boot.
- **A PC's initial boot**: `base-boot-boot` installs and runs several
  operating systems; more than one active at a time.
- **A named OS**: a package given, deployed under a name, given at
  deploy or else the package's name (`haiccing/base-runtime-minimal`
  gives `base-runtime-minimal`).
- **Cascading namespaces, each level separate**: `boot` the top
  namespace; what `base-boot-boot` deploys `boot/<name>` (a package
  deployment `boot/uri`; `boot/boot` the minimal boot's own folder, no
  mrepo, no git, not a name: refused); a fully
  functional deployment acts as an OS, a namespace for the mrepos it
  deploys, `<name>/<mrepo>`, and so on down; a solution the same way.
  The folders by unique URI: `<work>/mrepos/boot/boot/`,
  `<work>/mrepos/boot/uri/`; `<work>/mrepos/boot/` the namespace's, no
  mrepo in it.
- **No git, folder operations only**: the minimal boot installs an mrepo
  with simple folder operations; its program imports none of the
  platform's modules.
- **The template's tests the same everywhere**: its bundle carries the
  template's test modules as every package's does.
- **Each package unpacks itself into a deployment** (self-containment):
  a package provides the functionality, behind its `/deploy` entry (its
  dispatcher calling its `deploy.js`: a package needs no program to be
  deployed); the minimal boot invokes it, `bare <placed bundle> /deploy
  <deployment folder>`, refusing a package with no `deploy` in its
  entries.
- **Reached through `boot/boot`, by folders**: once the package's deploy
  has exited 0, the boot's last step, `link`, makes the position
  `boot/boot/<name>/` holding `link.json`, `{ "uri": "boot/<name>" }`;
  a deploy that fails makes no link, a rerun repairs one. Nothing reads
  it yet (the sender comes with the haicc plane): an mrepo's link in its
  folder form.
- **The boot places the given package, then invokes it there**: the
  deployment's `packages/` made, the given bundle put in, its addons
  linked (from its entry in the sources' manifest), its deploy invoked
  on that copy.
- **The given package's deploy does the rest**: it places its list's
  packages, invokes each for its own unpacking, and as its last action
  invokes the runtime, from the runtime package.
- **No boot runtime**: the minimal boot is a program, run and ended; it
  deploys packages whenever it is invoked.
- **The `haicc` command**: `haicc boot/deploy <org>/<package> [<name>]`,
  at the machine level; in this task's first step the app unchanged, the boot
  run with Bare.
- **Sourcing apart from the sources** (air-gapped): sourcing the
  packages (a download, a development build) is the boundary, outside;
  the sources structure presented to the platform is inside, one
  location, a fixed structure, at a fixed position, `<work>/sources/`,
  found there by everything: the boot, every deployment. Nothing passed,
  nothing recorded.
- **The `avro` layer filled at deploy**: a later step
  (`minimal-installs`, "Open").
- **The runtime package's part, invoked last** (built, 1b-ii): the
  package's own unpacking (`base-package-unpack`) makes the repository
  from the folders, then starts the runtime, `base-runtime-minimal`, as
  its own process, detached; ready once its `runtime/start` record is
  committed on the runtime plane's `done`, bounded; no boot hook. Its
  deploy answers deployed, or why not.
- **Its repositories**, `haiccing/base-boot-boot` and
  `pear-full-square/base-boot-boot`, created by the human.
- **Modules named as packages are** (the human): family, kind, name;
  the module `pear-full-square/base-boot-boot` and the package
  `haiccing/base-boot-boot` the same name in two organisations, one
  auxiliary, the other deployable.
- **The other boot packages**: the boot protocol (`base-package-boot`),
  the high functionality boot component (`base-component-boot`), the
  warm boot (`base-package-warm-boot`, its `mrepos` alone). Not changed
  now: dealt with as the single package deployments go.
- **Vertical, not horizontal**: only what the work in hand needs is
  changed and tested; another package's issue is picked up when it is
  dealt with.

## Proposed

By Claude, not yet agreed:

- **A listed package invoked imported**: its `deploy.js` (the
  `/deploy` entry, imported, as the runtime takes `/protocol`), from its
  placed bundle; only the given package as a program, `bare <bundle>
  /deploy <folder>`.
- **Its own record**: each action of the minimal boot recorded as a
  plain record in its folder, its execution data.
- **The fixtures** to `base-solution-boot`, the solution wrapping the
  boot mrepo with its fixtures (`base-docs-vision`, "Solutions").

## Pending required changes

Each taken up when what it is in is dealt with:

- **The `haicc` app**: `boot/deploy` taking a package and a name, run
  with `base-boot-boot`; a named OS reached by its unique URI; its
  sourcing writing into `<work>/sources/`, `sources.list` gone.
- **The packages deployed**: each with its `deploy.js`, behind
  `/deploy`; the runtime package's entry making its repository from the
  folder and starting the runtime; the recorded source folders gone
  from the packages manifest.
- **Validation's principal ring** (`base-docs-package`, `principal`;
  `base-docs-hdlc`, "Validation", "A step's inputs from its change"):
  horizontal, against the vertical approach.
- **`mycelium-git`**: its name, substrate under mycelium, and
  the vision's "Mycelium" layers with it; the storage modules
  (`mycelium-topic-folder`, `mycelium-container-document`) importing an
  encoding, `mycelium-value-json`.
- **The other modules' names**: kind, family, name today
  (`mrepo-base-boot`), turned to family, kind, name, each when it is
  dealt with; `mycelium-*` and `p2p-*`, no family, their rule to settle.
- **`base-component-boot`'s Design**: one runtime, upgraded in place, no
  frozen one, no hand-over.
- **The store** (`<work>/packages/`, `mrepo-base-boot`'s `fetch`): a
  second copy of the sources, with the sources one location inside; the
  minimal boot links from `<work>/sources/`.
- **Pinning by hard link**: a bundle rewritten in place in the sources
  (`tools/package-bundle.js`) changes in every deployment linking it.

## Open

- **Uniqueness across levels**: two OSes each deploying a child of the
  same name, both namespaces of that name; settled with the first OS
  that deploys.
- **One work folder, one scheme**: `local/boot` is at
  `<work>/mrepos/boot/`, the `boot` namespace's folder;
  `base-boot-boot` works in a work folder of its own until
  `base-component-boot` and the app are brought to it.
- **The kind `boot`** in a package's name, beside `package`,
  `component`, `docs`, `app`, `linux`, `solution`.

## Where

- `base-component-boot`: `run.js` (`TARGET`, `NAME`, `URI` fixed); its
  `mrepo/` list and hooks; its Design.
- `base-app-haicc`, `haicc-base-app`: `internal/boot/` (`haicc
  boot/deploy`: the boot component's bundle, `--work`, a
  `--sources=folder:` each), `internal/sources/` (`sources.list`,
  `external.list`).
- `base-linux-haicc`: `haicc sources download` into haicc's own
  `sources/`.
- The dispatcher, `tools/lib/dispatcher.js`: a bundle's entries, `/run`
  and `/deploy` the ones executed with their arguments.
- `base-docs-haicc`: "Terms", unique URI, namespace, sources; `boot/`.
