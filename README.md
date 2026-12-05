# base-docs-roadmap

The haicc platform's roadmap: the order of the work, and the current work, beside the vision.

The order of the work: the aim, the priorities, the phases and the
current one, the product. The direction it is taken from is the vision's
(`base-docs-vision`); the items it schedules are the tasks: the current
work, a folder a task (`tasks/`); the rest a line each in the plan or
the backlog, its task read in `splectrum/roadmap-2`, kept for
consultation.

## Links

- [plan](plan/)
- [product](product/)
- [backlog](backlog/)
- [tasks](tasks/)
- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## The aim

Full AI autonomy, from identifying a need, or being made aware of one,
up to having satisfied it with running software. KISS, consistent rules
and self-containment are what make it possible: an AI acts autonomously
within simple, consistent rules, on units that carry what they need.
Every phase is judged by how far it brings this, and a phase's
requirements may be amended to deliver on it better (roadmap-1).

## The priorities

The priorities: use mycelium, achieve the p2p swarm, improve
self-containment (help, the dev pipeline), to achieve efficient AI
autonomy.

What is still open of the list, in its order; where each stands is its
task's:

| | the priority | the task |
|---|---|---|
| P2, P3 | Creating node mrepos and their container version; then simple demos with a p2p swarm. | done for this phase; the nodes finding each other next: `swarm-cluster` |
| P4 | A review of the package repositories for full install tests. | `install-tests` |
| P6 | Proper how-tos and a proper help protocol. | `help-mvp`, `runnable-howtos` |
| P7 | Claude headless as soon as possible, using the tailored help and how-tos. | `claude-headless` |
| P8 | The development process on haicc. | `dev-on-haicc`, `hdlc-protocol` |

**The milestone**: ready to start using headless Claude (AI autonomy)
and tackling the D&I process using haicc: `claude-headless`, then
`dev-on-haicc`. D&I: design and development, which then becomes the
HDLC (the haicc (software) development lifecycle).

**Model shaping**: small open models tuned for specific tasks should
determine roadmap priorities (`base-docs-vision`, "Model shaping";
`splectrum/roadmap-2` `tasks/model-shaping/`): Track B of the plan.

**Home automation**: still the first application, but it sits behind
the local models now; it will be the first that all this will be
applied to (`product/`).

**The development platform**: the plan is to create the HDLC pipeline
functionality and then install a development platform to work in (as is
done now in the development environment) using all these packages:
`hdlc-protocol`, then `dev-on-haicc`.

## The phases

Each phase its own development environment.

| phase | what it brought |
|---|---|
| exploration | the ideas, the design phase; spl6's p2p primitives under Bare |
| scoping | the aim, the product, the principles, the capabilities by URI |
| 1 | the mycelium modules: uri, xpath, git over native, isomorphic-git and p2p-git |
| 2 | the p2p series, a swarm on one host, HAICC's first form, Splectral, the demos, single concern and the consistency rules |
| 3 | mycelium repositories on haicc: step 1, the review of phase 2's code; step 2, the rebuild: the mrepos and their layers, the protocols, the packages and their template, the `haicc` command, the docs mrepo, Splectral's proof of concept, help; the organisations |

**The current phase**: phase 3, step 2; its plan in phases (`plan/`):
first the workbench operational and the dev tooling (SPLectral, the
workbench, request reporting and feedback analysis), then the swarm,
then beyond one host.

**Next**: after those, `claude-headless` and `dev-on-haicc`: the work
moves onto haicc itself.
