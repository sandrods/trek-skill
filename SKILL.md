---
name: trek
description: Use when asked to start a program too large to finish in one brainstorm-plan-execute-merge cycle, or to build a single cycle of work through spec, plan, dispatched implementers and review — e.g. `/trek start` — or when a brainstorm reports the scope needs decomposing before designing, when a cycle has transitioned (spec committed, plan committed, execution started, MR opened, merged, superseded) and the trek's record is now stale, when a fact about an external system was learned mid-cycle and needs a durable place, when asked to continue or resume a program in a fresh session — e.g. `/trek continue` — or when about to clear or end a session with a program still in flight — e.g. `/trek handoff`.
---

# Trek

## Overview

A **trek** is one program walked in one or several cycles of brainstorm → plan →
execute → MR → merge. This skill keeps the trek's records: what the cut is, what each cycle is
and excludes, what the program has decided and learned, and where it stands. The
records are read to dispatch the next cycle and to resume in a fresh session.

A trek has one of two **shapes**, chosen at Start:

- **`program`** — several cycles, cut up front, on a trek line. Everything below
  applies as written.
- **`single`** — one cycle, the whole trek on that cycle's branch. It exists for the
  orchestration, not the record: a main session that specs, plans and keeps the
  ledger while fresh implementers build, so its context stays light. Where `single`
  differs, the section says so. A `single` trek whose brainstorm finds more than one
  cycle **grows** into a `program` (see Growth).

Two facts about the records govern everything below:

- **The record holds current state; the log holds history.** `trek.md` is replaced
  in place and is never appended to. `log.md` is appended to and never edited. Mixing
  the two in one file is how a pointer file grows to 13,000 words.
- **Only what outlives a cycle enters `trek.md`.** Cycle design lives in the cycle's
  own folder. A rule, a fact or an open question that later cycles must know comes up
  as one line pointing back at where it came from.

## When to Use

- Asked to start a program known to be multi-cycle (`/trek start`)
- Asked to build one cycle of work through this skill's orchestration (`/trek start`,
  shape `single`)
- A brainstorm concludes the scope exceeds one cycle — the safety net for a program
  nobody recognised up front
- A cycle transitioned and the records no longer reflect reality
- A fact about a system you do not own was learned while working a cycle
- Asked to continue or resume a program (`/trek continue`), typically in a fresh session
- About to clear or end a session with a program in flight (`/trek handoff`)

**Not for:** a change small enough to make in one session without a spec or a plan ·
task tracking within one plan · a roadmap of unrelated features.

## Altitude

A trek is a landing: it starts high, with much unknown, and descends one level at a
time, over sessions. Each level stays open while it is worked, and decides only what
belongs to it. Carrying unknowns is the point of a high level, not a gap in the work.

| Level | Where | Decides | Parks one level down |
|---|---|---|---|
| Program | Start | what and why; cycle boundaries, order, what blocks what | into the cycle's `Unknowns` |
| Cycle | Dispatching step 2 (brainstorm) | the behaviour and the shape of the design | into the spec's `Left to plan or build` |
| Plan | Dispatching step 4 | the tasks, their files, the behaviours to test | into the task, for the implementer |
| Build | Dispatching steps 5–7 | the code, the values, the details | — |

- **Before every question, check the level:** does the answer change something this
  level decides? If not, do not ask. Park it one level down, in that level's record,
  with a default when one is obvious, and keep going.
- **A value is never a gate.** IDs, names, units, settings, which environment talks to
  which: they change nothing above the build and can change after it. A question that
  only blocks going live does not block building.
- **Say what you parked.** A turn that parked something ends with one line:
  `Parked: <item> → <where>`. It lets your human partner catch a wrong parking (an
  item that does change this level) at a glance, instead of having to watch the whole
  conversation for drift. Spotting drift is the costliest thing this skill can ask of
  them.

## Layout

Every trek lives in one folder under the trek root. The root is `docs/treks/` unless
the project's CLAUDE.md states a different one (`Trek root: <path>`). It is a property
of the repository, never chosen per program.

```
docs/treks/<topic>/
  trek.md                        current state — the record
  log.md                         history — append-only
  cycles/
    1-<cycle-slug>/              created at dispatch, one per cycle
      1-<cycle-slug>-spec.md     the cycle's brainstorm output
      1-<cycle-slug>-plan.md     the plan, with the ledger table
      1-<cycle-slug>-findings.md facts learned while working the cycle
    2-<cycle-slug>/
```

- The record's own location is the trek folder, so paths inside it are relative to it:
  a cycle's spec is `cycles/1-<slug>/1-<slug>-spec.md`.
- Files inside a cycle folder carry the folder's name as a prefix, so a path names
  its cycle on its own.
- A cycle that splits gets `1a-<slug>/` and `1b-<slug>/`. Numbers are handles and
  are never reused or renumbered; a superseded cycle keeps its number and its folder.
- A cycle's spec and plan are written straight to its folder, never to wherever specs
  and plans usually go in the project.
- A brainstorm may start from a written input. The input is not part of the trek: it
  lives wherever it was written, the spec names it under its sources, and **nothing is
  ever written to it after the brainstorm consumed it.** An input outside the repo or
  in a gitignored path is copied into the trek folder first, so the citation resolves.

### Branches

Every branch of a trek lives under `treks/<topic>/`, mirroring its folder:

| Branch | What it is |
|---|---|
| `treks/<topic>/main` | the **trek line**: the records, and every cycle once merged |
| `treks/<topic>/<n>-<slug>` | one cycle's branch, named as its folder, cut from the trek line |
| `treks/<topic>/1-<slug>` (shape `single`) | the only branch: cut from the project's main line at Start, it holds the records, the cycle and its build; there is no trek line |

- Only branches under `treks/` are trek branches; no other name is ever read as one.
- One worktree per branch, so cycles run side by side. A new one goes at
  `.claude/worktrees/<branch>` (`.claude/worktrees/treks/<topic>/main`); an existing
  one is found with `git worktree list`, wherever it sits.
- **The session works in the branch's worktree.** Whenever this skill acts on a trek
  branch, it first moves the session there: find the worktree that has the branch
  checked out, create it if none does, then switch with EnterWorktree (`path`). Reaching
  into another folder by path leaves the session — and the status band — where it was.
- The trek line merges into the project's own main line as the project does it. A
  `single` trek's branch merges the same way, in one MR.

## `trek.md` — the record

Filled from `templates/trek.md`. Sections are fixed: header · why this cut · cycles ·
rules · facts · open questions. No maintenance instructions inside the file; this
skill holds them.

- **Header:** program status (`open` · `closed`), shape (`program` · `single`), start
  date, sources.
- **Why this cut:** 2–4 sentences on these boundaries and the alternatives rejected.
  A `single` trek has none, and no Rules or Facts either (`templates/trek-single.md`):
  its decisions live in its spec, its facts in its findings file. Growth adds them.
- **One entry per cycle, at cut resolution.** Status in the heading. Fields: goal in
  one sentence, scope, out, depends on, governing rules by handle, unknowns, done
  when, artifacts (cycle folder · branch · MR). An in-flight cycle may carry a `Next`
  paragraph — branch, immediate next action, what was deferred and by whose decision —
  which is removed at merge. Nothing else: no task rows, no narrative, no findings.
- **Rules, facts, open questions.** One line each, with a handle (`R1`, `F1`, `Q1`)
  and the cycle that produced it. A fact carries the date it was measured. An open
  question names its owner. Specs cite these by handle.
- **Statuses:** `not started` · `spec` · `plan` · `executing` · `in review` · `done`
  · `superseded`. A status carries one sentence of why only when it surprises;
  `superseded` always does, since without it a reader takes it for a mistake.
  `superseded` is terminal and means the premise was invalidated, not that the work
  failed. It never blocks anything; cycles that depended on it get their `Depends on`
  re-cut, and that amendment is a log event.
- **Replace, never append.** A status change replaces the old status and its why. A
  superseded rule keeps its handle and its body becomes one line: what superseded it,
  when, and where the old text lives. The specimen this skill was rebuilt from grew
  600-word cycle entries because every status change appended its reason.
- **Blocking is not a status.** Read it off `Depends on` plus the other cycles'
  statuses. Task progress is never copied in; it lives in the plan's ledger.

## `log.md` — the history

One line per event, newest first, from `templates/log.md`:
`<date> · <what moved, from what to what> · <where the reason lives>`.

Events: a status transition, a rule/fact/question added or superseded, a cut
amendment (split, re-cut dependency), a re-brainstorm, program close. A findings
entry is not an event; its promotion at merge is. Never edited retroactively; a wrong
line gets a correcting line above it. Always written in the same commit as the
`trek.md` change it records. The date is the date the line is written: a transition
recorded late says so in the line ("missed update, caught at handoff") rather than
carrying an invented earlier date.

## The status mod — the view

The question "where are we?" is answered by a Claude Code mod that ships in this
skill's folder (`.claude-plugin/`, `hooks/`) and draws from the records on disk of the
checkout the session runs in, and from the checked-out branch's name (see Branches): on a
trek branch, a band above the prompt for that trek, its cycle leading; on any other
branch, no band. `/trek-status` opens a pane for the branch's trek (off a trek branch,
every open one, to choose where to go), with every cycle, the lead cycle's ledger nested under it (from
`plan` on) and the open questions; `/trek-status --all` shows every trek, closed ones
included. There is nothing to publish or refresh: keeping the records current is
keeping the view current.

It parses these shapes, so they are kept exact:

- the header's `**Status:** <open|closed>`;
- cycle headings ``### <n>. <name> — `<status>` ``;
- `- **Q<n>** (<owner>) — …` lines under `## Open questions` (a line whose text starts
  `answered`, `closed`, `resolved` or `superseded` counts as closed);
- the lead cycle's plan (at `plan` and `executing`) at `cycles/<n>-<slug>/<n>-<slug>-plan.md` (or the `plan`
  path its `Artifacts` names when it has no folder), its table under `## Ledger`.

## `cycles/<n>-<slug>/` — the cycle folder

Cycle-scoped content never leaves it.

- **Spec.** Names its sources, including any written input. Cites governing rules by
  `trek.md` handle. Frozen once approved. A re-brainstorm replaces it; git keeps the
  old one and `log.md` records the event.
- **Plan.** Filled from `templates/plan.md`: a ledger table, then 3–5 coarse tasks,
  each a goal, the files, the behaviours to test and a done-when — no code, no test
  bodies, no steps. About a page. The tasks are frozen once approved; only the ledger
  table changes after that, and only the main session writes it.
- **Findings.** Created at dispatch from `templates/findings.md`, so the file exists
  before anyone has something to put in it. Holds facts about systems the project does
  not own — a legacy database's real shape, what a package actually does, a count that
  was expensive to obtain — at any stage, at any length, dated and appended. Every
  implementer brief names this file as the destination for such facts:
  a fact left in a subagent's report is lost when the report is. It is read at merge.
  A gotcha about the project's own code is not a finding; it belongs in the project's
  documentation or in a fix.

## Mode 1 — Start

Invoked with `start` (also `new` / `create`), or when a brainstorm's scope check finds
several cycles where one was expected. It is a brainstorm at the altitude of the cut:
it understands the problem just enough to cut it, and stops there. A `single` trek
does not stop: it goes on into its cycle.

1. **Read the sources** — the request, any written input, the repo. Copy an
   out-of-repo or gitignored input into the trek folder.
2. **Ask boundary questions, one at a time.** In, out, what blocks what: the Program
   level (see Altitude). Every field in `templates/trek.md` is answerable without
   knowing how anything gets built. A question about how a cycle works, or about a
   value, is parked in that cycle's `Unknowns` (or left to its build), never asked.
3. **Choose the shape.** If one cycle covers the work, say so and recommend `single`;
   on approval, follow **Start, shape `single`** below. Otherwise **present 2–3
   candidate cuts** with trade-offs and a recommendation. Where you cut is a design
   decision; get approval before writing.
4. **Cut the trek line** `treks/<topic>/main` from the project's main line, in its
   worktree, and move the session there (see Branches).
5. **Write `trek.md`** from the template, status `open`, and **`log.md`** with its
   first line, the cut.
6. **Commit** the folder on the trek line.
7. **STOP.** Do not dispatch cycle 1. Starting a cycle is a separate decision and a
   separate brainstorm.

### Start, shape `single`

After steps 1–3:

1. **Cut `treks/<topic>/1-<slug>`** from the project's main line, in its worktree, and
   move the session there (see Branches).
2. **Write `trek.md`** from `templates/trek-single.md`, status `open`, shape `single`,
   with the one cycle entry; **`log.md`** with its first line; and `cycles/1-<slug>/`
   with its findings file (Dispatching step 1).
3. **Commit** them on the branch.
4. **Go on into Dispatching step 2.** No stop: starting this cycle is what was asked.

## Dispatching a Cycle

Take the first cycle whose dependencies all read `done`. The brainstorm, the plan and
the build all follow this section.

1. Create `cycles/<n>-<slug>/` with `<n>-<slug>-findings.md` from the template.
2. **Brainstorm** the cycle into `<n>-<slug>-spec.md`. The entry is the scope
   statement; its `Scope` / `Out` / `Done when` are settled — this is one cycle because
   someone already cut it, so never re-scope or decompose here. Read the governing
   rules and facts it lists and the code it touches. Then:
   - **Ask the design questions, one at a time**, preferring multiple choice: the
     Cycle level (see Altitude). Start with the entry's `Unknowns`; one that turns out
     to be a value or a plan detail is parked, not asked.
   - **Propose 2–3 approaches** with trade-offs and a recommendation.
   - **Present the design in sections** sized to their complexity, getting approval on
     each before the next.
   - **Write the spec**: sources (including any written input), the design, governing
     rules cited by handle, what is out, and `Left to plan or build`: what was parked,
     each with its default if it has one. Facts about systems the project does not own
     go to the findings file, not the spec. Re-read it for placeholders, contradictions
     and anything outside the entry's `Scope`, and fix them.
   - **Commit it and ask your human partner to review the file.** Changes they ask
     for are made and committed before moving on.
3. When the spec is committed, run Mode 2 (status → `spec`).
4. **Plan.** Once the spec is approved, write `<n>-<slug>-plan.md` yourself from
   `templates/plan.md`. Commit it, run Mode 2 (status → `plan`), and ask your human
   partner to approve it.
5. **Build.** Once the plan is approved, cut `treks/<topic>/<n>-<slug>` from the trek
   line in a worktree of its own (a `single` trek is already on it), move the session
   there, run Mode 2 (→ `executing`), and work the ledger top to bottom:
   - Dispatch **one fresh implementer agent per task**, briefed from
     `templates/implementer-brief.md` (sonnet unless the project says otherwise).
     Never implement a task in the main session: keeping its context light is the
     point of dispatching.
   - Read the report and the commit's file list — not the diff. A deviation that
     contradicts the spec, or a `BLOCKED`, stops the build: bring it to your human
     partner.
   - In one commit, set the finished row to `done` with its commit and any reported
     deviation in its note, and the next row to `running`. Then dispatch the next
     implementer. Never commit while an implementer is working in the same
     worktree: the two commits collide.
6. **Final review.** When every task row is `done`, dispatch one review agent briefed
   from `templates/final-review-brief.md` (opus) over the whole branch. Decide the
   findings that have a clear answer yourself and say what you are fixing; bring your
   human partner only those that would change the spec's design, each with what
   breaks, the options and your recommendation. The fixes go to one implementer agent,
   briefed with those findings, and are recorded in the review row's note. Then set
   the review row to `done`.
7. MR or merge as the project does it: Mode 2 at MR (→ `in review`) and at merge
   (→ `done`). A `single` trek merges into the project's main line, so it records its
   end before merging: see Mode 2, `single` trek approved to merge.

### Growth

A `single` trek's brainstorm (Dispatching step 2) may find the work is more than one
cycle. That is the scope check firing: the brainstorm does not decompose it.

1. **Stop the brainstorm.** Commit the draft spec as it is; it is an input to the cut.
2. **Rename the branch** `treks/<topic>/1-<slug>` to `treks/<topic>/main`: it becomes
   the trek line, records included. The worktree may keep its path.
3. **Run Start from step 2** at the Program level, with what the brainstorm learned:
   boundary questions, candidate cuts, approval. The cycle that was being brainstormed
   becomes one of the new cycles, or is superseded by them.
4. **Rewrite `trek.md`** from `templates/trek.md`, shape `program`; keep every handle and
   cycle number already given. Log the growth and the cut.
5. **Commit, then STOP**, as Start does.

Growth is possible until Build starts. Once building, a cycle that turns out too big is
finished as specified and the rest goes into a new trek.

There is no review agent per task. A wrong turn early in the plan is caught by the
implementer's own tests, by your reading of each report, and finally by the review.

## Mode 2 — Update

Invoked at a transition. `trek.md` and `log.md` move together, **in the same
commit as the work that caused the transition**, never separately.

| Moment | `trek.md` | `log.md` |
|---|---|---|
| spec / plan committed | status; folder in `Artifacts` | one line |
| execution started · MR opened | status; branch / MR in `Artifacts` | one line |
| merged | status → `done`; remove `Next`; **read the findings file and promote** what outlives the cycle: each fact or rule as one line under Facts or Rules, pointing at the cycle; replace each `Unknowns` item the cycle answered with the handle that answers it | one line per transition and per item promoted |
| cycle superseded | status → `superseded` + why; re-cut dependents' `Depends on` | one line per change |
| rule / fact / question added or superseded outside a merge | the line, or the handle's body replaced with its pointer | one line |
| last cycle `done` or `superseded` | program status → `closed` | one line |
| `single` trek approved to merge | in the branch's last commit before the merge: status → `done`, program → `closed`, remove `Next` | one line, "closed at merge" |

A `single` trek has nothing to promote at merge: its findings file is the record of its
facts, and On close below reports what outlives it. If its MR is abandoned after the
closing commit, Handoff finds a `closed` record on an unmerged branch and reports it.

After a merge and after close, remove the worktree that is done (below).


**On close**, report — do not write — the rules and facts in `trek.md` that outlive
the program. They are the raw material for a permanent feature document in the
project's own documentation and language. Writing that document is a separate act,
done when your human partner judges the feature stable; when it exists, record its
path in the header. The trek folder stays as the archive. Nothing is deleted.

**Worktrees are removed where they were created.** This skill creates them (Branches)
and removes them; nothing else does either.

- **At merge**, once the merged transition is committed on the trek line: move the
  session to the trek line's worktree, then remove the cycle's worktree and delete the
  cycle branch, local and remote (the MR may already have deleted the remote one).
- **At close**, once `closed` is committed: move the session out to the project's main
  checkout, then remove the trek line's worktree (a `single` trek's branch worktree,
  once merged). The branch `treks/<topic>/main` stays
  until it has merged into the project's main line.
- Never remove a worktree with uncommitted changes or unpushed commits, nor one another
  session is working in: report it and stop.

## Mode 3 — Resume

Invoked with `continue` (also `resume` / `retomar`, or any ask to pick a program back
up in a fresh session). List the trek root; if more than one trek is `open`, ask
which. Read that trek's `trek.md` — only `trek.md`; open a cycle folder only for the
cycle you land on. Act on the **highest row of this table that any cycle matches** —
an in-flight cycle always outranks starting a new one — and **move the session first**
(see Branches): to the executing cycle's branch for `executing`, to the trek line for
every other row (a `single` trek: to its one branch for every row):

| Highest cycle status found | Next action |
|---|---|
| `executing` | `Artifacts` names the branch; find its worktree and read the plan's ledger. A `running` row means a session died mid-task: check the branch's `git log` for its commit and fix the row first. Resume Dispatching step 5 at the first row not `done` (step 6 if only the review remains). |
| `in review` | Check the MR: merged → run Mode 2's merged transition, then re-enter this table; still open → report what the review waits on and stop. |
| `plan` | The plan awaits approval — ask for it; once approved, continue Dispatching from step 5. |
| `spec` | The spec awaits your human partner's review — ask for it; once approved, continue Dispatching from step 4. |
| only `not started` remain, dependencies `done` | Dispatch the next cycle. |
| everything `done`, `superseded` or externally gated | Report the end state and what gates the rest; nothing to dispatch. |

A session can die between the work and the record: before resuming, glance at `git
log` and branch state for a transition the record missed — if one exists, fix the
record first (Mode 2), then resume. A `single` trek found `in review` with its MR
merged missed its closing commit: record it on the project's main line, as the project
lands small changes.

## Mode 4 — Handoff

Invoked with `handoff` (also `finalize` / `checkpoint`), or by any ask to wrap up
before clearing. It makes what the session learned durable, so the next
`/trek continue` resumes cheaply.

**It reconciles records with facts. It never decides transitions.** Do not move a
status on your own judgment. A branch merged while the cycle's `Done when` is unmet
is still in flight — report the discrepancy and ask.

1. **Reconcile against git.** Commits since `trek.md` was last touched; branch and
   merge state per cycle; files in cycle folders that `Artifacts` does not name; the
   executing cycle's ledger against the branch's commits. Anything missed is a
   **missed Mode 2 update** — say so.
2. **Update `trek.md` and `log.md`** for what is genuinely stale, in Mode 2's format.
3. **Sweep for session-only state.** A fact that lives only in the conversation goes
   to the in-flight cycle's findings file. A pointer to a path outside the repo is
   dangling: copy the file into the trek folder, or state plainly why it is expendable.
4. **Refresh the in-flight cycle's `Next` paragraph.** This is what makes resume
   fast; the terminal summary in step 6 is not durable.
5. **Commit** the trek folder. **Verify** the tree is clean.
6. **Report** what a fresh `/trek continue` will land on, and why.

This is a safety net. Transitions are recorded when they happen (Mode 2); if handoff
routinely finds drift, the in-the-moment discipline is what needs fixing.

## Rules

- **Brainstorming detects; this skill cuts.** Never decompose inside a brainstorm; in a
  `single` trek, detecting is what triggers Growth.
- **One trek per program, always flat.** A cycle too large for its own brainstorm
  splits its entry in place. Never a second `trek.md`, never nested. Depth is 1.
- **`trek.md` is replaced, `log.md` is appended.** No section of the record is
  append-only; no line of the log is ever edited.
- **Only what outlives a cycle enters `trek.md`**, and it enters as one line pointing
  at its cycle. The long version stays in the cycle folder.
- **Handles are permanent.** Cycle numbers and `R`/`F`/`Q` handles are never reused,
  renumbered or removed. Superseded keeps the handle and shrinks the body.
- **A consumed input is frozen.**
- **Always write in English**, including in projects whose permanent documentation is
  another language. Trek files are transient working artifacts; domain nouns keep
  their original form.

## Red Flags — STOP

- "I'm already in the brainstorm, I'll just decompose it here"
- "This cycle deserves its own record file"
- "The record is written and cycle 1 is obvious, I'll start it"
- "Adding the task rows would make `trek.md` more informative"
- "I'll note the new reason under the old status so nothing is lost"
- "This finding is worth a paragraph in `trek.md`"
- "I'll put the fact in my report; the orchestrator will pick it up"
- "This task is small, I'll implement it here instead of dispatching"
- "The plan would be clearer with the code written out"
- "The cycle is superseded, I'll remove the entry to keep the file clean"
- "Specs usually go in docs/specs, I'll save it there"
- "The input doc is the natural place for this new decision"
- "It's a little stale, I'll bring it up to date at the end"
- "The session is ending, but it's all in the transcript"
- "While we're here, let me settle…"
- "We need this answer before we can go on"
- "It's only one cycle, I'll build it here without the skill"
- "The single cycle grew, I'll just make the spec bigger"

In order: hand off to this skill · split in place · stop · keep it coarse · replace ·
one line, pointer to the findings file · write the findings file · dispatch it ·
the spec holds the decisions, the implementer the code · keep the handle ·
write it in the cycle folder · the input is frozen, this goes in `trek.md` · update now · a
transcript is not a record, run Mode 4 · check the level, park it and say so · check
the level: a value or a go-live dependency never blocks this one · start a `single`
trek · stop the brainstorm and grow.

## Common Mistakes

| Mistake | Consequence |
|---|---|
| Session cleared without a handoff | Next session resumes from stale records and redoes settled work |
| Handoff moved a status on its own judgment | The record announces a cycle finished when it has not |
| Reason appended under a status instead of replacing it | Entry size tracks how often the cycle was re-decided, not what it is |
| Cycle design written into `trek.md` | A pointer file nobody can afford to read on resume |
| New decisions written into the brainstorm input | A frozen source becomes the only place the rules live, and rots |
| Fact left in an implementer's report | Lost when the report is; the next cycle pays to rediscover it |
| Plan written with code and test bodies | The plan becomes the build, costs more context than the build, and freezes choices the implementer should make |
| Ledger row not updated after a task | Resume redoes a finished task, and the band shows the wrong progress |
| Superseded cycle removed from the record | Numbers stop being handles; every citation of it dangles |
| `superseded` without its why sentence | Reads as a mistake |
| Transition committed without `log.md` | History has a hole |
| Spec or plan saved to the single-cycle default paths | The trek's work is scattered; resume cannot find the cycle's files |
| Bare `plan.md` in every cycle folder | Paths stop naming their cycle, and the mod cannot find the ledger |
| `Out` left empty | Cycle 1 quietly absorbs cycle 2 halfway through |
| A question asked below the current level | Your human partner spends their attention pulling the work back up; at Start, you design cycle 3 before building cycle 1 |
| A value recorded as an Open question or a `Depends on` | A cycle waits on a setting that could have been filled in and changed later |
| One-cycle work built without the skill | The main session builds, its context blows, and nothing on disk lets a fresh session resume |
| A `single` trek's spec grown to hold several cycles | One MR nobody can review, and no record of what was deferred |
