# `base-solution-workbench`: the workbench, a development and testing environment as a solution

The workbench, a development and testing environment as a solution.

## Where it stands

- **Plan**: Track A, week 1; done when one command installs host, docs and Splectral on a fresh machine, from the releases
- **Where it stands** (2026-11-22): rebuilt on `commission` and
  validated (`service-every-mrepo`, closed 2026-11-23, in git's history,
  "Built"): `haicc . boot/deploy workbench
  haiccing/base-solution-workbench`, its components below it
  (`workbench/docs`, `workbench/splectral`), in service in about 90 s;
  torn down with them. Left: its product repository (the human creates
  `haiccing/base-solution-workbench`), then a release, and the command
  tried from the releases; the review (`splectrum/roadmap-2` `tasks/review/`,
  item 3).

## Built first

**Built first** (2026-11-21, replaced 2026-11-22 where it differs: no `solution` kind, no script at the deployer, its components below it)

- **The solution kind, declared by a file**: a package with a list and
  `scripts/solution.haicc` is a solution (the pattern `solution`, read
  from its files as every pattern is; its how-to in `base-docs-package`).
  The boot's `boot/deploy` answers every deploy of it with that script as
  its continuation, unasked, for the deployer's own position (`.`), not
  the deployed mrepo's: the `haicc` command sends it on, `haicc/script .`.
  A continuation flag besides, or `--flags container`, is refused.
- **Where its mrepos land: beside it, at the deployer**: `haicc .
  boot/deploy workbench haiccing/base-solution-workbench` gives
  `local/workbench`, then `local/docs`, `local/host`, `local/splectral`,
  the host and Splectral in service: the install as it always was,
  `haicc host`, `haicc docs`, `haicc splectral` unchanged. Inside the
  workbench they would be `workbench/host` and the rest, the commands of
  every how-to changed, and `local/host` taken twice.
- **What its list holds**: the boot mrepo's protocols (runtime, info,
  help, haici, protocol, boot, haicc, crud), the solution last; its boot
  hook activates them, extracts its info, makes its own `registry` and
  the node `howtos`, `{"kind":"howtos"}`: it deploys and keeps the
  how-tos' mrepos itself, in its own registry.
- **Validated**: its own tests (`configured`; `workbench`: deployed on a
  fresh boot, an mrepo below `howtos` by its path, torn down through the
  registry by the how-to's key); `base-linux-haicc`'s `splectral.sh`,
  the workbench on a fresh install, host, docs and Splectral in service
  (about 46 s).
- **Not done** (from the open list below): the cascade, a teardown of
  the workbench tearing down what its script deployed; the solution's
  list naming what the docs mrepo documents.

## Settled

The human (2026-11-17): "Afterwards we need to start creating the
base-solution-haicc package that kicks in with a haicc boot installing
host, docs and splectral." Not built.

**Settled** (the human, 2026-11-17)

- A solution, a new kind beside package and component: the mrepos an
  install is made of (the host, the docs mrepo, Splectral), deployed and
  started by a script; `haicc boot/deploy` with it a whole install. How
  the boot names it: to settle then.
- Base runs on one boot component, in three versions (host, node,
  container node); a component carries a script library, its custom
  versions of functionality. Base operations are protocols, custom
  versions scripts; scripts will be able to replace protocols. Not on
  `boot/deploy`: `service/initialise`, say, run differently for each
  type.
- Parked for the solution: `swarms/` and the cluster; the registry's
  logic and the cascade (a child's children torn down with it) in the
  component's script library.

**Settled** (the human, 2026-11-21): "The solution is named by the name
of the URI segment (like host is)": deployed as any mrepo is,
`haicc . boot/deploy <segment> haiccing/base-solution-workbench`, its name
the segment it is deployed at, as `host` is `local/host`.

**Asked** (the human, 2026-11-21): "the solution wouldn't be haicc,
probabaly more something like a work bench as we want a development and
testing environment." **Settled** (the human, 2026-11-21: "yes,
base-solution-workbench, go ahead"): renamed
`base-solution-workbench`, deployed at `local/workbench`; host, docs and
Splectral first, the HDLC and the work after the hdlc design session
(`dev-on-haicc`); the night runs driven from it. The how-tos are
installed on it (`splectrum/roadmap-2`
`tasks/runnable-howtos/design.md`).

**Settled** (the human, 2026-11-21, with the coordinating session;
`service-every-mrepo`, closed 2026-11-23, in git's history): the workbench is a service like every
mrepo, its setup (`info/extract`, its `registry`, `howtos`) in its
`initialise` hook, not in its `boot` hook; its script stays a
post-deploy script run at the deployer (a generic name), the install's
mrepos deployed by the boot mrepo into the install's registry. The
human: "workbench is then the host haicc manager deploying workbench
applications. I think that is sound for where we are in our
development."

**Settled** (the human, 2026-11-22; `service-every-mrepo`, closed 2026-11-23, in git's history,
"commission and decommission"): the workbench fulfils the host's role,
the local manager; no `solution` kind and no post-deploy script: its
`commission` hook initialises it, deploys its components below itself
(`workbench/docs`, `workbench/splectral`, in its own registry), each
commissioned by its own hook, then starts it; its `decommission` tears
them down. Replaces the two settlements above where they differ.

## Open with it

**Open with it**

- **`base-linux-haicc` documented**: it has no bundle; a
  documentation-only form of it with the solution, the solution's list
  naming what the docs mrepo documents in place of `documents: sources`.
- **Scripts**: positional arguments (`$1`...) in a script (the human:
  "yes, record it and build it after the validation"; to check); a
  package's scripts installed into `<home>/scripts/<org>/<package>/`.
- **Requests tagged by trigger**, internal or external, the access
  restrictions lifted for base; the different routes (an internal inbox)
  later. To check.
- **A cheaper request**: a request costs about 1 s, every command alike
  (the inbox, pending, execute, done, the outbox, each a commit): fewer
  commits a request. Moved back (the human: "probably won't be done
  within this base iteration of packages, or maybe near the end").
- **The how-tos of two patterns** (ours, put to the human; to check): a
  module's config moved into its package, a package brought to the new
  form.
