# `splectral`, stage 1: the platform (the plan, revised after its opening review and its re-review; designed and approved, parked)

Stage 1, the platform: the plan, designed and approved, parked.

**Parked** (the human, 2026-12-03: "Please park the implementation on
this once the design is done and approved"; "Yes, apply, merge"):
designed and approved, nothing built; built after the dev tooling
(`plan/`), from this plan and the pages it names.

## Mode

**Mode**: design, then implementation. What is decided is written into
the documentation as it was decided: `base-package-splectral` README
("Decided": the redesign, the four stages, stage 1's own),
`base-docs-haicc` ("plane"), `base-package-service` ("The door"),
`mrepo-base-haicc` `external/mrepos/README.md` (the typed list),
`base-docs-vision` ("Request realms"). The task: `tasks/splectral/`. The
earlier design (the proof of concept's, 2026-11-17 to 11-20):
`splectrum/roadmap-2` `tasks/splectral/design.md`.

## Decided

Decided (the human, 2026-12-03).

1. **Ask, do not fold**: SPLectral's own page is the install's tree,
   asked through the boot mrepo as the terminal asks, a command a view;
   not folded from the boot outbox's records.
2. **Two planes, the other a package's, behind the service's door**:
   stage 2's; nothing of it in stage 1.
3. **A component one package**: stages 3 and 4; `splectral/install`
   goes in stage 1 (no component yet).
4. **Four stages**: the platform; planes in the runtime; the help
   viewer; the log viewer.
5. **Stage 1's own**: (a) the words of `haicc/mrepos` read as written,
   each mrepo's service state added to them (a typed list first
   decided, reversed on the opening review); (b) the server a runtime
   program, started by `runtime/start`, its own launcher gone, on 4400
   (a free one when taken; a settings record first decided, reversed); (c) no commands list on its own page (a request
   log, the log viewer's); (d) `mycelium-value-avro` out of SPLectral;
   (e) tested by a `deployed` test, `splectral.sh` rewritten, the how-to
   `platform` for today.
6. **As it was**: the site, its tabs, the URI chopped, a page a
   command's answer, like for like with the command line.

## What documentation settles

- `base-docs-vision`, "Request realms": a platform's traffic in its own
  plane over the one processing core, no loop of its own (stage 2).
- `base-docs-haicc`, "app platform": an mrepo that deploys its
  components with the boot protocol and adds only what is its own.
- `base-docs-avro`, "Structure or language": structure where something
  acts on it, its reader named.
- `mrepo-base-runtime` `external/start`: a program is a package's `/run`
  entry, `bare <bundle> --dir --runtime --state`, its state written by
  it once up, ended with the runtime.
- `base-docs-package`, an mrepo definition (`mrepo/`): its list, its
  hooks, its laid records (a service state's first, the registry link,
  the links index), as `base-package-service`'s `mrepo/`.

## The opening review

From the opening review (Fable; the human, 2026-12-03: "I agree").

- **The words, not a typed list**: a reader that is no mrepo holds no
  type but AVRO's own (`mrepo-base-request` `lib/printed.js`,
  `lib/attachment.js`); the terminal would print an attachment under
  every `haicc/mrepos` (`core.sh` exact); "A fact once"
  (`base-docs-avro`); `haicc/mrepos` would need the registry. The
  server reads the words exact, as the how-to runner does
  (`mrepo-base-howto` `internal/scene`, `LISTED`); the service state
  added to each line (`, its service <state>.`, `, no service.`), read
  in `mrepos` as the identity is (`latest`); the runner's regex,
  `core.sh` and the how-to expects with it. A typed reader for a
  program that is no mrepo: a step of its own, later.
- **No settings record in stage 1**: 4400, a free one when taken (as
  `serve` does); the URL in the program's state and `splectral/status`;
  a platform's config its plane's (stage 2).
- **Asking**: at the boot mrepo (asked at SPLectral's own, the boot
  mrepo and the registry are not reached), its folder from the work
  folder's setting, the work folder from `--dir` (`whereOf`); `from`
  `local/splectral`, reply `/haicc/terminal` (written in
  `base-docs-haicc`, "plane"); `drop` and `completed` directly.
- **The program's contract kept**: its state written whole with its
  pid and URL, removed at its end; SIGTERM; ended when the runtime's
  pid or its folder is gone (`splectral-server` `internal/process`'s
  `program` half kept, its launcher gone); `status` through
  `programAt` and `programState` (`mrepo-base-runtime`).
- **SPLectral's mrepo**: `splectral` activated at `boot` (the old
  activate and deactivate in `start` and `stop` gone); `start` and
  `stop` the program's (`runtime/start`, `runtime/stop`); `boot` and
  `haicc` kept in its list (the how-to `platform` deploys through it).
- **Two parts written out now**: `base-docs-haicc` ("SPLectral", "app
  platform"), the vision, `base-package-service`'s `mrepo/`, the
  commission how-to (done in design); `pkgm-base-check`'s patterns
  (`platform` "a dual install", `<org>-component`) in the build.
- **Removed, nothing using them**: `splectral-server`'s `cli.js`,
  `schemas/`, the paths `/records`, `/record/<key>`, `/structure`,
  `/stream`; `mrepo-base-request`'s `queueOf`, `keyed`;
  `mycelium-value-avro` (workspaces, lock, link; its archiving asked;
  the development environment's `CLAUDE.md`, "Retiring now"; the local agent's "Removed").
- **The how-tos**: `program` on SPLectral itself (`service/stop`,
  `service/start`, `splectral/status`), `watch` folded into it;
  `platform` deploying a plain service mrepo through SPLectral and
  tearing it down.
- **More tests**: the door (stop ends the server, start brings it
  back); an mrepo not running, not reached, with no service; the boot
  mrepo not answering (an error page, not a hang); the port taken; the
  page from the words.
- **Pages and known issues**: `mrepo-base-runtime` `external/start`,
  `external/stop`, `internal/program` (a component's renderer as the
  example); `base-docs-haicc` "Platforms"; known-issues: SPLectral's
  service state and registry link, "Parked code imports what moved or
  went", "`documents` is misnamed" (their `splectral-server` part), a
  new entry if any.

## The re-review

From the re-review (Opus; the human, 2026-12-03: "Yes, apply").

- **Two more removals**: `mycelium-container-document` (its last active
  user the side queues; out of the runtime package's modules; its
  known issue settled) and `runtime/lay` (its one user
  `splectral/install`), with their pages (C).
- **The service state in the lines**: the recorded one, its topic's
  latest, not a live one; `…, running, its service started.`, `…, no
  service.`; filtered as the other fields (`[service='started']`, the
  query's document); the readers with it (A): `core.sh`,
  `base-component-boot`'s `boot.test.js`, the runner's stand-ins
  (`base-package-howto` `test/mounted/execution.js`,
  `mrepo-base-howto` `test/howto.test.js`), the how-to expects
  (`base-package-runtime` `own-install`, `base-component-boot`
  `registry`).
- **How the server asks**: its `from` its identity's latest URI, its
  `to` the boot mrepo's identity (read from its folder), made with
  `asked`, waited for 10 s, then an error page; a page view a request in
  the boot mrepo's log (a known issue, F).
- **`boot` and `haicc` activated at `boot`** (management, the
  always-open plane); the server alone behind the door.
- **`splectral/status` in words**: `The server runs at
  http://127.0.0.1:4400, pid <pid>.`, `The server does not run.`
- **The teardown race**: a test waits, bounded, for the server's end.
- **Tests placed once**: the door and the mrepo states (not running, not
  reached, no service) in the `deployed` test; the boot mrepo not
  answering and the port taken in `splectral-server`'s tests;
  `deployed` in the package's `full` and `validate` sets.
- **Pages marked "decided, not built"** while parked (done in design):
  `base-docs-haicc` (SPLectral, plane), the how-to `platform`'s page,
  `base-linux-haicc` `test/README.md`, `runtime/lay`'s pages, the pages
  naming `mycelium-value-avro` (the vision, `base-docs-avro`, the
  schemas how-to), the development environment's `CLAUDE.md`, "Retiring now", known-issues.

## Actions by file

- **A. `mrepo-base-haicc`**: `mrepos`'s lines with the service state;
  its page and tests; `mrepo-base-howto`'s `LISTED` regex; `core.sh`'s
  expects and its page; the how-to expects that name a line. Commit.
- **B. `splectral-server`**: `run.js` the program (its state with its
  URL, its contract, its end); `page` the install's tree from
  `haicc/mrepos`'s words, asked per view at the boot mrepo (`drop`,
  `completed`); `site` with its own tab; `status`; removed: `records`,
  `structure`, `typed`, `components`, `install`, `start`, `stop`,
  `cli.js`, `schemas/`, the launcher half of `process`, the old paths;
  its pages and tests (the page from a stand-in answer, an mrepo not
  running / not reached / no service, the boot not answering, the
  port taken, the program's state). Commit.
- **C. `mrepo-base-request`, `mrepo-base-runtime`, the retiring
  modules**: `queueOf` and `keyed` removed (their tests and pages);
  `runtime/lay` removed (its page, its config, its tests);
  `mycelium-container-document` and `mycelium-value-avro` out of the
  workspace (`package.json`, the lock, `node_modules` links; the
  runtime package's `modules`), the development environment's `CLAUDE.md`, "Retiring now", the
  local agent's "Removed", their archiving asked. Commit.
- **D. `base-package-splectral`**: `mrepo/` on today's forms (its list
  with `haici`, its laid records as the service package's, its hooks);
  `protocol.js` (`status`); `principal`; out of `parked.js`; `mounted`
  rewritten; a `deployed` test (deployed from the boot mrepo, its
  commission starting the server, `GET /` the install's tree, each its
  state; `splectral/status` its URL; `service/stop` and `service/start`
  the door; torn down, the server ended); the how-tos `program` (on
  itself) and `platform` (`base-docs-package`), `watch` gone; its pages;
  `pkgm-base-check`'s patterns. Commit.
- **E. Tests where it runs**: `splectral.sh` rewritten (the platform:
  deploy, the page asked, status, the door, teardown; the workbench
  half out). Commit.
- **F. Documentation**: the pages and known issues named above,
  `base-linux-haicc` `test/README.md`, the development environment's `CLAUDE.md` (`splectral.sh`), the
  handover. Commit.
- **G.** The rig on the inputs `scope.js --changed` names; the boot's
  test three times; `release.js`, `core.sh`, `howtos.sh`,
  `splectral.sh`; the closing review (Opus), gone through with the
  human; merged.

## The test surface

- **In**: `mrepo-base-haicc`'s, `mrepo-base-howto`'s,
  `mrepo-base-request`'s, `mrepo-base-runtime`'s and
  `splectral-server`'s tests; `base-package-haicc`'s,
  `base-package-howto`'s, `base-component-boot`'s and
  `base-package-splectral`'s pre-releases (the `deployed` test in the
  latter); `code-check.js` and `info-extract.js` (the package out of
  the parked list); the rig on the inputs; the
  boot's test three times; `core.sh` (run after A); `howtos.sh` (the
  how-tos `platform` and `program` back); `splectral.sh`.
- **Out, and why**: components (stages 3 and 4), the plane (stage 2);
  the workbench (parked); the commands list (the log viewer's); a
  typed reader for a program (later); a settings record (stage 2);
  `--dependents`.
- **Passing**: every stage ok; the page served shows the install's
  mrepos as `haicc/mrepos` lists them, each its state; `splectral.sh`
  and `howtos.sh` all `ok`; nothing left running, no server left on its
  port.

## Left to builder

- The page's markup and words, within "as it was".
- How long the server waits for the boot mrepo before its error page.
