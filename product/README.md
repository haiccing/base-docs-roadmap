# The product: capabilities for applications

The product, its capabilities and what is built of each.

## The product

From roadmap-1: the near-term product is a set of capabilities on which
applications can be built. Home automation is the first application: it
is used to find the capabilities needed, not as the goal itself;
assembled from them, it is the check that none is missing. Keep it
simple.

Home automation stays the first application, after model shaping in the
order: the first that the platform and the local models are applied to.

What is built of each is said briefly, with the package that documents
it; the tasks that take it further are named.

## The six capabilities

1. **Nodes on several devices**, the phone included; each device runs a
   full peer.
   Built: an install on a Linux machine (`base-linux-haicc`), its
   nodes as mrepos below the boot mrepo (`base-docs-haicc`, "Levels").
   Parked, not built on today's runtime: the host
   (`base-component-haicc`), a node in a container
   (`base-package-container`).
   Next: `arm64` (a Raspberry Pi), `windows-wsl` (`splectrum/roadmap-2`
   `tasks/arm64/`, `tasks/windows-wsl/`). Not started: a phone
   (Bare in an app, or Termux).
2. **P2P between the nodes**: discovery, connection, replication.
   Built: an mrepo's layers in a Corestore under `p2p` storage, replicated
   (`base-docs-package`, `mrepo/`, "Modes and storage"; `p2p-store`,
   `p2p-replicate`, `p2p-mrepo`). Phase 2 had discovery and connection on
   one host, on a private DHT (the p2p series, archived). Next:
   `swarm-cluster` (`splectrum/roadmap-2` `tasks/swarm-cluster/`), the
   nodes of a swarm on different machines finding each other. Open: a phone on mobile data, the hard case
   (`base-docs-vision`, "Connectivity").
3. **State in git, queried with XPath**, on every node.
   Built: every mrepo, its layers git branches (`base-docs-package`,
   "mrepo"), read and written with `crud` and XPath (`base-docs-xpath`,
   `base-package-crud`), named by URI (`base-docs-uri`). Next:
   `xpath-phase-2`, `crud` (`backlog/`).
4. **Software units**: self-contained components running on a node;
   managing IoT devices is one thing units do.
   Built: packages, self-contained and sealed, each a protocol, deployed
   as mrepos and service managed (`base-docs-package`,
   `base-package-boot`, `base-package-service`); the three platforms for
   the component types (`base-docs-haicc`, "Platforms"). Not started:
   IoT.
5. **Minimal UI**: every node serves a browser UI locally, never
   depending on reaching another node; p2p carries the rest.
   Parked, not built on today's runtime: Splectral beside the host, its
   components served in a browser, the help viewer the first
   (`base-package-splectral`, `base-component-help-viewer`). Next: `splectral`
   (`tasks/splectral/`). Not yet: on every node, on a phone.
6. **Private data**: private instance repositories replicated only
   between the owner's paired devices, encrypted, with an always-on blind
   peer for availability. Every application needs it.
   Not started (`base-docs-vision`, "Private data").

## Prerequisites

- **Environment sensing**: a node knows what it runs on. Not built as
  such: the installer puts Bare in place on Linux, choosing x64 or
  arm64 by machine (`base-linux-haicc`).
- **Deploy, run, teardown**: built, the boot protocol
  (`base-package-boot`); containers parked, not built on today's
  runtime (`base-package-container`).
- **A real phone in the test loop**: not started.

## Later

- The mycelium base layer: Hypercore, mycelium-git, AVRO, Kafka
  (`base-docs-vision`, "Mycelium").
- Translation between natural language and a unit's internals: begun as
  model shaping, `hc` as haicc's operator (`splectrum/roadmap-2`
  `tasks/model-shaping/`).
- The working practice moves onto node components: `dev-on-haicc`.

## Horizon

Multi-paradigm mycelium · AVRO · Hypercore streams · one owner on
several devices · real networks and relays · circles · interop at the
edges.
