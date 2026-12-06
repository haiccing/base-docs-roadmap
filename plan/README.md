# The plan: in phases

The plan in phases.

## Agreed

SPLectral, the workbench and the dev tooling before the swarms, then a
plan in phases; the dev tooling being request reporting and feedback
extraction and analysis, with Claude more in the center, as its user and
creator. Each item is a task (`tasks/<label>/`), where it stands said
there only. Phase 1's tasks are here, `tasks/<label>/`; the later
phases' and those beside the phases are read in `splectrum/roadmap-2`
`tasks/<label>/` (`rns` and `dispatch`: `rns-dispatch-design`).

## Phase 1

The dev tooling first, the minimal installs, then the workbench operational.

Reordered: SPLectral's stage 1 designed and approved, its
implementation then parked; the dev tooling first, to improve the way
Claude works.

| | label | done when |
|---|---|---|
| 1 | [`dev-tooling`](../tasks/dev-tooling/) | the dev tooling, request reporting and feedback extraction and analysis: an install's requests reported, the feedback recorded on them extracted and analysed; Claude in the center, its user and its creator; to improve the way Claude works, by measures Claude proposes and prioritises, the hand-off loop and the context lost at compaction among them |
| 2 | [`minimal-installs`](../tasks/minimal-installs/), [`boot-boot`](../tasks/boot-boot/) | each package tackled a minimal install: deployed, complete in documentation and types, a self-contained unit; no references between packages |
| 3 | [`splectral`](../tasks/splectral/) | its stage 1 designed and approved, then parked; built after the dev tooling: SPLectral on today's runtime, an app platform deploying its components; the help viewer and the log viewer after it |
| 4 | [`base-solution-workbench`](../tasks/base-solution-workbench/), [`workbench-operational`](../tasks/workbench-operational/) | one command on a fresh install deploys the workbench; its commission deploys the docs mrepo and SPLectral below it, each in service (container and swarm out of its list until they are built) |

Done when one command installs the workbench, the docs mrepo and
SPLectral in service, every test of the active packages passing, and
the requests and their feedback reported and analysed by the tooling.

## Phase 2

The swarm.

| | label | done when |
|---|---|---|
| 1 | `swarm-cluster` | the swarm protocol: a swarm deployed from a settings document, a template a kind of member (master, host peer) |
| 2 | `rns`, `dispatch` | a peer's membership (the lookup db) and a peer reached by its unique URI |
| 3 | `container` | the host-container pair, a node on the host and one in a container: one more template (deferred, its direction settled) |

Done when one host runs a swarm from its settings document: its master
and its peers, registered and reached.

## Phase 3

Beyond one host.

`multi-host`, `arm64`, `windows-wsl`, the home swarms (`night-runs`,
`home-rehearsal`).

## Beside the phases

Model shaping (`splectrum/roadmap-2` `tasks/model-shaping/`: `trace-export`,
`claude-headless`, `model-node`), as the team decides; `trace-export`
meets phase 1's dev tooling. `hdlc-protocol`, a sideline.
