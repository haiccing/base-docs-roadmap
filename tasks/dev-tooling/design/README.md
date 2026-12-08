# `dev-tooling`: the design

The transcripts' digests and the measures taken from them.

The task: `tasks/dev-tooling/`. Its rules are `base-docs-avro`'s:
typed topics, data change records in the record envelope, a topic named
by its type and indexed by offset; structured where something acts on it exactly, said
where it is read; a fact once; large data pointed to.

## Settled

- **The segment the unit** (the human, 2026-12-03: "Agree on
  segments"): a session's span between two compactions (its start and
  end the others); a compaction is what the measure "context lost"
  watches.
- **Kept in `engineering-cpi`'s digest layers** (the human,
  2026-12-07): public ("I am happy with it being public"); set up "such
  that they can be easily truncated and out of history": "a digest
  layer for the persistent data and then digest-... for housekept
  data", `digests` (the measures, the types, its README, kept) and
  `digest-<yyyy-mm>` (a month's findings and session-digests,
  housekept; the month the unit, the human: "yes"), orphan branches
  merged nowhere. Housekeeping drops findings and session-digests
  only; a measure is kept, no longer recomputable once its findings
  are gone (the human: "right").
- **A structure of its own** (the human, 2026-12-03: "What about
  setting up a new structure for it, rather than mixing it with
  existing data?"; Claude agreeing): a folder per topic, a record a
  file under its 13-digit offset, the types as `.avsc` beside them;
  the platform's own layout: the records move into the dev tooling's
  mrepo as they are, each topic's variant laid there,
  the types into its package.

## The structure

Settled: proposed by Claude, the human, 2026-12-03: "proposal agreed".

- **The transcripts**: pointed to, never copied; addressed by session
  id and event uuid, in the session service.
- **`finding`**, one an observation, the unit that scales; one
  observation, one finding (an act the human then corrects is the
  correction). Structured: `kind` (a name, a string: `correction`,
  `context-lost`, `relay`, `question`, `slip`; aggregated on), `session`, `segment`,
  `event` (the evidence's address: read), `timestamp`, `task` (the
  roadmap label: aggregated per step), `concerns` (the rule: a path,
  its section and the rule's bold title,
  `haiccing/base-docs-hdlc/README.md#Work/Signed off by the reviewer`,
  the repository first when not the development environment, `#/` for
  a rule under no section; the path alone, or with its section, where no rule is titled:
  aggregated, which rules do not reach Claude), `written` (whether it
  was documented at the time: a repeated correction told from a new
  decision), `by` (who found it, an array of names: `claude`, `fresh-agent`,
  `human`; a finding both digests hold names both; aggregated, how much
  the working agent undercounts: the findings without `claude`). Said: what
  happened, a short quote. Keyed `<event>/<kind>/<n>`: one message can
  hold two observations of a kind.
- **`session-digest`**, one a segment, keyed by session and segment.
  Structured: start, end, the tasks worked on, the last event digested
  (where the next digest resumes). Said: the segment's summary, no
  times or counts.
- **`measure`**, a snapshot over a span of segments: derived,
  recomputable while its findings are kept; kept to compare over time;
  its span its segments'; the five measures, the slips and the findings counted, what they say in
  words, not the numbers again. Times in the records ISO text (`base-docs-avro`, "Data shapes").
- **Scales**: the latest record of a key supersedes, so a segment is
  digested from its last event on; append-only once the types are
  settled (a recount while they are drafts replaces), single partition (tens
  of thousands of records); five kinds, the rest said until something
  acts on it. The types drafts until the dev tooling's package holds
  them: changed in place, a change of definition recounting the topics
  it touches.

## The definitions

The human, 2026-12-03: "Yes", to the four Claude proposed from the
baseline:

- **`context-lost` disjoint from the rest**: a matter settled only in
  the conversation, not yet written anywhere, asked again, reopened or
  acted against after a compaction or at a session start; a written one
  lost is a correction or a question, `written` true. It measures the
  decisions left unwritten.
- **A go-ahead on an agreed route is a question**, `written` true
  against `base-docs-hdlc`, "Autonomy first".
- **`slip`**: a rule broken that no one reacted to; what the fresh
  agent's digest is there to catch.
- **`concerns` the rule**, not the section: its bold title.

## The cycle

The rule: `base-docs-hdlc`, "Work", "A step ends in a digest and a
compaction". Its first run, this task's first step's close
(2026-12-03).

## The baseline

By hand, before any tooling (the human: "start the baseline"): the main
stream's recent segments digested by an agent into this structure, to
test whether the measures can be counted consistently, and to give the
first numbers. Done (2026-12-03): segments 3 to 6 of the main session
(2026-12-01 to 12-03), 4 digests and 38 findings, the types `dev-env/digests/<type>` until the dev tooling's package holds them; segments 1 and 2
and the older sessions not read (the transcripts paged at about 100 events, subagents' among them).
Recounted under the definitions settled: 36 findings; 12 of 17
corrections restated what was written, 10 of 11 questions the
documentation answered, 6 relays, 2 slips, no context lost (every
settled matter behind a repeat was written: what is lost is the
documentation not reaching Claude, not decisions left unwritten). The
rules most concerned: `base-docs-xpath`, "A query says where, never how
many", and `base-docs-hdlc`, "Autonomy first" (4 each); "Signed off by
the reviewer" (3); "An exception path never holds the work up" (2).
The first `measure`, `baseline`.
