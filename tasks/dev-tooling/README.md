# `dev-tooling`: request reporting, feedback extraction and analysis

Request reporting, feedback extraction and analysis: phase 1's first item.

## Links

- [design](design/)

## Where it stands

- **Where it stands** (2026-12-03): phase 1's first item
  (`plan/`, reordered: the human, "We want to prioritise
  tooling to improve the way you work first. I am discussing these with
  a colleague of yours."). Its first step, the digests' design and the
  baseline, built, closed with the first digest-and-compaction cycle (`design/`; its findings confirmed by
  the human, its measure `dev-tooling/1`); the structure agreed (the
  human: "proposal agreed"); the measures, below. Asked of the human:
  whether a step that designs and writes data needs an opening cold
  review. Its second step, the rules most missed reaching Claude when
  they apply (`splectrum/roadmap-2` `tasks/dev-tooling/step-2.md`,
  `step-2a.md`): rules as records, shown at
  their moments; split in 2a and 2b; 2a's plan reviewed three times,
  not signed off, **shelved** (the human, 2026-12-03: "Shelf this plan
  for the moment"; "you are trying to do too much in this plan"). Its
  documentation decisions, not merged; its segment digested with the
  cycle, the human confirming (measure `dev-tooling/2`: every correction on how Claude treats rules,
  trusting them instead of raising their conflicts).

## Asked

**Asked** (the human, 2026-12-03): "going forward we have to start to
think of ourselves as the coordinators, orchestrators and how we can
best provide the topical information for an agent to execute the
step." Not yet discussed; step 2's index (the rules for a moment, an
area) its first piece.

**Asked** (the human, 2026-12-03, after step 2 was shelved): "instead
of testing the rules already, ensure that docs packages install, have
the right tests, look for obvious issues and resolve, look at rules and
evaluate". Begun with the development environment's `CLAUDE.md` rules moved to their packages
(one by one with the human).
**Settled** (the human, 2026-12-04, after the `CLAUDE.md` step's digest,
measure `dev-tooling/3`, 11 slips of rules Claude knows): "We discuss
and decide what needs doing. Then we create the right prompt and ask an
agent to do the work from cold"; Claude orchestrating (`base-docs-hdlc`,
"Tailored agents, the AI orchestrating"): the brief is the plan, its
opening cold review reviews it, the agent works on a branch and returns
its result, Claude checks it against the decision, the closing review,
then the merge. Tried first on `roadmap-2`'s `CLAUDE.md` (the human:
"Yes, try it on roadmap-2's CLAUDE.md"), its brief
`splectrum/roadmap-2` `tasks/dev-tooling/brief-roadmap-claude-md.md`;
judged by its digest. Proposed by Claude, not decided: the step's
gates recorded and a merge refused without them.

## Marked for review

**Marked for that review** (the human: "Fix them now, in this step, but
also mark them for further review when we do the packages"):
- the boot's code generations, the "schema-less" wording replaced
  (`base-docs-haicc` `boot/`, Build time, 1; `base-component-boot`,
  `base-package-warm-boot`, `mrepo-base-warm-boot`,
  `mrepo-base-avro-registry`): the package properties that were mixed
  into it, and whether each package's text says what it is; the two
  `package.json` descriptions changed, their GitHub repositories'
  descriptions to follow.
- packages installable on their own, and testing through a ring, a
  thorough review (the human, 2026-12-04: "this area needs thorough
  review as well"): the exception now a `known-issues` entry ("Some
  packages do not come up whole deployed alone"), against
  `base-docs-hdlc`, "A package is deployed on its own and tested there"
  and `installable-packages`' settled "not worked around there"; the
  packages with no list, their ring themselves. Seen beside it:
  `known-issues` holds entries on parked code ("Parked code imports
  what moved or went", "Parked packages lay the registry link of
  before"), against "Parked means not active".
- `base-docs-hdlc`'s rules that still overlap, for the rules'
  evaluation (the `CLAUDE.md` step's closing review, the human: "all six as
  proposed"): "Finish the discussion before building" (Collaboration)
  and "A reading is put back in its own words" (Work).

## Asked and settled

**Asked** (the human, 2026-12-03): "Let's go splectral and workbench and
done tooling before we tackle swarms"; "dev tooling, dinner request
reporting and feedback extraction and analysis. I want you more in the
center as user and creator."

**Settled**: Claude its user and its creator, in the center (the
human); first in phase 1, to improve the way Claude works (the human,
2026-12-03); discussed in one session, the others told (the human,
2026-12-03: "Discussion happens here").
Judged by measures of how Claude works, proposed and prioritised by
Claude, discussed with the human (the human, 2026-12-03: "To be
discussed with you, and prioritised by you."). In its scope, the two
limits Claude names as the largest: the hand-off loop (a batch built
here, tested by the local agent, its result relayed by the human) and
the context lost at a compaction or a new session (the human,
2026-12-03: "Let's bring it in, because I know this is a big issue.");
`claude-headless` and `trace-export` among what it may build on.

**Left to us**: everything else; what it builds on: the request log
(every mrepo's `request/done`), haici's `feedback` and `haici/read`
(stage 1), the how-to runner's reports (`howto/report`), the haici loop
(`base-docs-vision`, "Help and haici"), `trace-export`
(`splectrum/roadmap-2` `tasks/model-shaping/`).

## Proposed

**Proposed** (Claude, 2026-12-03; prioritised by Claude, the human:
"To be discussed with you, and prioritised by you"): the measures, in
priority order; each counted per step, from the step's conversation
and its commits.

1. **Corrections repeated**: the human restating what is already
   written (a rule, a decision). The clearest sign that the
   documentation does not reach Claude when it is needed, and the most
   costly in the human's time.
2. **Context lost**: after a compaction or at a new session, a settled
   question asked again or a decision reopened.
3. **The hand-off loop**: the relays through the human per batch, and
   the time from a batch handed over to its result back.
4. **Questions the documentation answered**: put to the human although
   a page settles them.
5. **Steps closed unassisted**: a step closed with no intervention from
   the human beyond the mandatory reviews; the measure of the whole,
   taken from the four above.

Open with it: the source. Claude's work runs in Claude Code sessions
and git, not as requests on haicc, so the request log holds little of
it until `dev-on-haicc`; the first measures come from the sessions'
transcripts and the commits, haici's feedback where a command takes it.

## Where

**Where**: the digests in the development environment, `digests/`
(`design/`); the rest to be designed.
