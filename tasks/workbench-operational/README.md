# `workbench-operational`: the workbench running again, its packages brought to schemas

The workbench running again, its packages brought to schemas.

## Links

- [design](design/)

## Where it stands

- **Where it stands** (2026-12-04): the runtime ring's first five
  steps built, each documented in its packages: the `XPathRequest` and
  `exec.xpath` (`base-docs-xpath`, "Single access point"); `topic-hops`,
  a topic recognised by its variant, flat or bucketed; `readers`, every
  action's read of a topic's latest through `exec.xpath`, the runtime's
  own hardcoded; `links`, the shortcut in the `avro` layer beside the
  variant `link`; `node-structure`, a node's kind a variant, a position
  a folder kept by `.keep`. Open from their reviews: `design/`, "Left
  from review". Next: the next readers with an execution (the hooks,
  the active protocols, the registry's store); the runtime's own
  readings, hardcoded where it knows its storage; a walk with two
  transitions; links and child `XPathRequest`s; the other hidden files;
  then the cache, a step of its own. The handlers' design under
  discussion (`type-handlers`).

## Asked and settled

**Asked** (the human, 2026-11-30): "and the route to have workbench
operational again, is that already laid out?"

**Settled** (the human, 2026-11-30): "xpath development is a runtime
concern, isn't it?"; "but there is its 'implementation package'. I think
it is runtime, but what that actually means is that the active packages
are runtime plus its dependencies": XPath's implementation package is
`base-package-runtime`; a running mrepo's active packages are the
runtime and its dependencies. A package reaches a runtime concern
through the execution, not by running its own copy; so a package is
brought over once, asking by URI, and XPath develops inside the runtime
without touching it.

## What it needs

**What the workbench needs** (from the packages' lists): help, haici,
crud, container and swarm (parked) in its own list; its commission's
components, the docs mrepo (decided 2026-12-02: the runtime ring and
the component, documenting what the sources hold; `splectrum/roadmap-2`
`tasks/docs-mrepo/`)
and SPLectral (`base-package-splectral`, the help and log
viewers, `splectral-server`).

## The runtime ring

**The runtime ring** (the human, 2026-11-30: "ok, that means that when
doing xpath initial development we can limit it to the runtime ring
(let's call them that way) and once it is signed off there we can
expand it"): the runtime package and its dependencies (info, help,
protocol, service); deployed on its own, the runtime package is the
ring. Help is in it, linked and activated wherever `info` is
(2026-12-02, after the docs mrepo was built; the human, on "Help is not in the runtime ring and reads from the docs mrepo": "does that make sense?"; "yes", to help where `info` is): `--flags help` is answered where the command would run, so in
every mrepo, its pages that mrepo's own info. Not in the runtime
package's list yet: brought over as the ring's next step.

**Settled, the first step's object** (the human, 2026-12-01: "Here we
do the single XPathRequest object (input and output)"): the runtime
ring's first step builds the `XPathRequest`, one object from the query
to the last extraction, its history in it, reached by `exec.xpath(uri)`
(`base-docs-xpath`, "Single access point"); the general pattern is
`base-docs-vision`'s, "One object, from its input to its output".
Without the cache (the human, 2026-12-01: "and I agree, start without
cache"), a step of its own later; no reader switched over in it (the
human, 2026-12-01: "don't worry about service state, nothing to do with
xpath"), `exec.xpath` proven by its tests; the completed `XPathRequest` kept in
`xpath/log` with it.

## The route

**Proposed, the route** (the ring first, then outward):
1. The runtime ring: XPath behind the execution (`exec.xpath(uri)`),
   help brought to schemas, the ring signed off.
2. Outward, a package at a time, each switching to `exec.xpath` as it
   is brought over: the rest of the working set (boot, haicc, the
   components, the app); then haici and crud, the docs mrepo
   (`base-component-docs`), container and swarm, the workbench and its
   commission (`splectral.sh`), SPLectral with its viewers and
   `splectral-server`. Each with its pre-release and its end-to-end
   scripts back as its packages are.
3. XPath's further development (the logical reading of variants, the
   handler mapping, caching; `main` and `.layer.json`): each started in
   the ring and expanded the same way.

## Where

**Where**: `mrepo-base-execute` (the execution's interface),
`mrepo-base-xpath`, the parked packages and their modules,
`base-solution-workbench`, `base-linux-haicc` (`splectral.sh`,
`run.sh`), `base-docs-xpath`, `base-docs-hdlc` ("Schema migration").
