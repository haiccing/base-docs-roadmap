# backlog/

The tasks outside the plan, a line each: asked, parked, deferred, or an open remainder of a task built.

Each line says what is open, in its task's own words; the task, its
discussion and its design, is read in `splectrum/roadmap-2`, kept for
consultation.

## On the backlog

- `browser-peer`: a local peer and a browser SPA, an idea, not designed, not built, waiting for the packages it rests on: the swarm side, SPLectral and the container package, all parked (`splectrum/roadmap-2` `tasks/browser-peer/`).
- `composite-actions`: not designed: an action resuming at a label after a child request; fan-out; a time limit for a child that never answers; dispatch to another node (`splectrum/roadmap-2` `tasks/composite-actions/`).
- `coverage`: a generic test of the test coverage, the bar put to the human, not answered (`splectrum/roadmap-2` `tasks/coverage/`).
- `crud-at-the-boot`: examples reading the request log with crud at the boot mrepo, where crud is not linked, found, not designed (`splectrum/roadmap-2` `tasks/crud-at-the-boot/`).
- `deployed-tests`: the tests that deploy floating test mrepos, to settle when the work reaches it (`splectrum/roadmap-2` `tasks/deployed-tests/`).
- `dev-env-poc`: a proof-of-concept development environment, design discussion first, with the human (`splectrum/roadmap-2` `tasks/dev-env-poc/`).
- `dev-on-haicc`: the development process on haicc, not designed, after `hdlc-protocol` (`splectrum/roadmap-2` `tasks/dev-on-haicc/`).
- `distributed-applications`: distributed applications on haicc, in discussion, its open questions waiting on the human (`splectrum/roadmap-2` `tasks/distributed-applications/`).
- `docs-engineering`: the documentation in line with the site's Engineering section, asked, not planned (`splectrum/roadmap-2` `tasks/docs-engineering/`).
- `docs-git-kafka`: git and Kafka, each a documentation package, agreed, after the registry step (`splectrum/roadmap-2` `tasks/docs-git-kafka/`).
- `execute-housekeeping`: a waiting request times out, the `execute` layer's housekeeping returning it failed, asked, not planned (`splectrum/roadmap-2` `tasks/execute-housekeeping/`).
- `execution-context`: every request carries the id of the request that started its work, on the backlog, waiting for its first reader (`splectrum/roadmap-2` `tasks/execution-context/`).
- `execution-plane`: the local execution plane, the runtime and the execution context, each with a message log of its own, asked, a design missing (`splectrum/roadmap-2` `tasks/execution-plane/`).
- `external-request-api`: what the outside may ask, designed, not hard-coded, to discuss (`splectrum/roadmap-2` `tasks/external-request-api/`).
- `headers`: a request's headers, to plan with the human (`splectrum/roadmap-2` `tasks/headers/`).
- `install-tests`: each package's tests and examples as transient installs, to build, later (`splectrum/roadmap-2` `tasks/install-tests/`).
- `json-attachments`: an attachment's content as a JSON physical type by default, asked, on the backlog (`splectrum/roadmap-2` `tasks/json-attachments/`).
- `log-viewer-replicated`: the log viewer on replicated data, and how a topic replicates, parked, written up to be done later (`splectrum/roadmap-2` `tasks/log-viewer-replicated/`).
- `modules-tool`: a mini tool for the modules kept, done by hand until then (`splectrum/roadmap-2` `tasks/modules-tool/`).
- `package-builder`: a package of its own, `base-package-builder`, planned: the tools a package is set up, created and maintained with (a new package from its criteria, the template kept, its modules assembled, its dispatcher, its bundle, its generic checks), today's `tools/` and `pkgm-base-manager`'s used part moved into it.
- `packages-and-modules`: which package a module belongs to (`principal`, `base-docs-package`), now that a module can be carried by an active package before its own package exists: `base-package-unpack` and `base-request-read-only`, carried by `base-runtime-minimal`, have none; raised by the closing review of `uri-deploy`'s step 1b-ii, a follow-on task with the human (2026-12-07).
- `physical-mode`: what the physical reading is, future work, its exact nature still to be discussed with the human (`splectrum/roadmap-2` `tasks/physical-mode/`).
- `pre-boot-check`: the sources checked before a cold boot, the download's safeguards, the image pull at the boundary, asked, for later (`splectrum/roadmap-2` `tasks/pre-boot-check/`).
- `release-signing`: bundles signed and the manifest checked against the publisher's key, deferred (`splectrum/roadmap-2` `tasks/release-signing/`).
- `request-history`: a request's own history in its document, when wanted (`splectrum/roadmap-2` `tasks/request-history/`).
- `ripples`: localised work, its ripples as a process, the ripples run in the background, asked, not planned (`splectrum/roadmap-2` `tasks/ripples/`).
- `rule-compliance`: tests related to the rules and patterns they enforce, so compliance can be checked, a note for future work (`splectrum/roadmap-2` `tasks/rule-compliance/`).
- `schema-viewer`: a viewer for schemas, by core type and variant, asked, proposed, not yet agreed (`splectrum/roadmap-2` `tasks/schema-viewer/`).
- `service-state-laying`: who lays an mrepo's first service state, asked, on the backlog, for review (`splectrum/roadmap-2` `tasks/service-state-laying/`).
- `structure-registration`: structure registered and read for every layer, not `main` alone, asked, on the backlog (`splectrum/roadmap-2` `tasks/structure-registration/`).
- `terminal-mrepo`: the terminal as a mini mrepo, its boxes, its requests done, not designed (`splectrum/roadmap-2` `tasks/terminal-mrepo/`).
- `test-reports`: a report checked where the package is deployed, to discuss (`splectrum/roadmap-2` `tasks/test-reports/`).
- `test-slowdown`: every long test 20 to 50 % slower since record-offset, found, not looked into (`splectrum/roadmap-2` `tasks/test-slowdown/`).
- `test-subjects`: every test named by what it tests, a note for future work, not designed, not scheduled (`splectrum/roadmap-2` `tasks/test-subjects/`).
- `topic-writes`: writing to a topic, `crud/append`, what a command may change there, Splectral's realm, parked, written up to be done later (`splectrum/roadmap-2` `tasks/topic-writes/`).
- `type-handlers`: the registry's mapping of types to their handlers, asked, on the backlog (`splectrum/roadmap-2` `tasks/type-handlers/`).
- `xpath-package`: XPath a package of its own, beside the runtime, noted, to take up with the handlers (`splectrum/roadmap-2` `tasks/xpath-package/`).
- `xpath-phase-2`: the union and the fan-out over shortcuts, in discussion (`splectrum/roadmap-2` `tasks/xpath-phase-2/`).
- `xpath-remainder`: the request loop's other reads through XPath, `xpath/log`, leftover wording, AVRO in XPath; parked, written up to be done later (`splectrum/roadmap-2` `tasks/xpath-remainder/`).

## Open remainders

- `avro-foundation`: the haicc logs at the master, a node's log topic writing each completed record with the value handler; documents validated against their kind where they enter, the new protocols' arguments and answers, AVRO RPC for dispatch, the object container file for sets that move between repositories (`splectrum/roadmap-2` `tasks/avro-foundation/`).
- `crud`: XPath across linked mrepos, internal use on other layers, `update` (`splectrum/roadmap-2` `tasks/crud/`).
- `haici`: the loop, the request log read, findings rooted in the package they belong to, proposals, each a design of its own, when the team takes it up (`splectrum/roadmap-2` `tasks/haici/`).
- `help`: stage 3 open, evolved positions, queries, links, layers (`splectrum/roadmap-2` `tasks/help/`).
- `howto`: stage 2 open, `runnable-howtos`' phase 2, each how-to an install of its own under its unique URI, run by its package's pre-release, its report beside it (`splectrum/roadmap-2` `tasks/howto/`).
- `logging`: the runtime's part after a request is completed, not logged; a log's size, not bounded (`splectrum/roadmap-2` `tasks/logging/`).
- `mrepo-registry`: the rest, for the next design round: who may deploy; a shortcut to an mrepo that was not deployed here; the visible state in `main`, the reverse index (`splectrum/roadmap-2` `tasks/mrepo-registry/`).
- `planes-scheduler`: the scheduler itself, later: where it runs, its policy, how it reads the planes' inboxes past their pointers (`splectrum/roadmap-2` `tasks/planes-scheduler/`).
- `platform-orgs`: the manifests' releases, each platform's own template, dependencies checked (`splectrum/roadmap-2` `tasks/platform-orgs/`).
- `relative-uris`: the prefix on what an answer returns, and the changeover, its last steps (`splectrum/roadmap-2` `tasks/relative-uris/`).
- `request-numbers`: the number's width and the offset-files structure, queries by number and by time, where the counter is kept (`splectrum/roadmap-2` `tasks/request-numbers/`).
- `request-train-repairs`: the later request run again, the objects a removed branch leaves, and `p2p-git`'s own two defects on refs (`splectrum/roadmap-2` `tasks/request-train-repairs/`).
- `review-code`: a runtime that stops taking its inbox in, the cause to find; a continuation's `--output` printing two documents and a page as JSON, a printing mode, to design (`splectrum/roadmap-2` `tasks/review-code/`).
- `runnable-howtos`: phase 2, each how-to an install of its own, run by its package's pre-release, its report beside it, `howto`'s stage 2 (`splectrum/roadmap-2` `tasks/runnable-howtos/`).
- `variants`: step 2's second part, the rest of an mrepo's data as records, planned, to its review (`splectrum/roadmap-2` `tasks/variants/`).
