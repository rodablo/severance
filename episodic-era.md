# The episodic era — trace note for the retired episode flow

**Trace note** (per the trace-notes-on-removal convention): the
mechanics of what the law no longer contains, concrete enough to
resurrect, with why it lost and what would justify revisiting it. The
full text of the retired law is in the vendor repo's history at tag
`v1.1.2` (`constitution.md`, `conventions/episodes.md`, `preamble.md`,
`profile-contract.md`). Retired 2026-12-29 on Devon's ruling.

## What was retired, and why

From v1.0.0 to v1.1.2 the law prescribed **how work is built**: every
unit of asked work was an **episode**, recorded in a directory of
single-author files and integrated by a plain merge. The first
consumer ran it through 2026-10-31. The second consumer adopted the
law on 2026-11-10 for its knowledge-preserving half only and, a week
later, replaced the episode flow with a workflow of its own (one chat
per iteration, role-separated test-driven builds by another model,
pull requests the user merges).

That partial adoption is why the flow lost. The law was one document
adopted whole, and the half that was not in use kept acting on the
sessions that read it:

- loaded whole, the document read as binding for the unused half too,
  so the second consumer stopped auto-loading it at all (its ruling of
  2026-11-10);
- the profile contract required a section named "Episode mechanics";
  the consumer's live rules on branches and pull requests accumulated
  under that heading, and on 2026-12-28 a session and Devon were both
  stopped by it — "episode mechanics is not in use, that profile need
  to be updated" (Devon, 2026-12-28);
- several of the rules the consumer did keep (Rules 2, 3 and 8,
  session memory hygiene) were worded in episode nouns — "a tape", "the pending
  episodes", "the episode branch" — and had to be re-read through the
  profile each time.

Devon's ruling, 2026-12-29: "the user is considering prunning the
episodic way out of the doc, he experiment firt hand how the non
adopting part sometimes confuses the models"; and, on the first
consumer, which still runs the flow from its own pinned copy:
"teppan has it own severance pinned for now and will be moved to the
new ways as soon as posible, no need to be too attach to it".

**The loss is conditional**, not on the merits: nothing here found the
episode flow wrong as a way to build. It lost because a law that
prescribes one build workflow cannot be adopted by a project that
builds another way without the unused text misleading its sessions.
What the law keeps is what both consumers used: the record in tracked
files, probing, evidence, authorization of the irreversible, and the
trees. How work is built is now each consumer's profile.

## The mechanics, as they stood at v1.1.2

### The flow

Plan (Mark and Devon, in the harness's planning mode; Devon approves)
→ **brief** (the approved plan wrapped in frontmatter, the branch's
first commit) → implement (Refiners in isolated worktrees on the
episode branch, briefed verbatim; work partitioned by disjoint file
sets) → gate (Mark, on the merge candidate) → review (a fresh
context given the brief and the diff, not Mark's conclusions) → fix
and gate again → Devon authorizes → integrate with a **plain merge
commit, no squash, no fast-forward**, its message carrying the gate
result and the authorization. `git log --first-parent` then read one
line per episode and plain `git log` every commit. A consumer that
integrated on its main branch directly (a *plain lane*) still
produced the files, and its closing commit carried what the merge
message would.

### Rule 1 — every episode is user-triggered

A brief existed only because Devon approved a plan; one approval
authorized one episode; integration and push each needed their own
authorization. A session could not open, draft, schedule or automate
an episode on its own initiative. The structural test: every file of
an episode carried a `trigger` quoting the authorizing instruction
and its date, and one without it was not acted on and was surfaced to
Devon. What survives: Rule 1 as "all work is user-triggered", and
Rule 4's separate authorizations for integration and push; the
`trigger` field is gone; what survives of it is a quoted, dated ask
in a goal's own text (trees convention).

### Rule 5 — one Mark per checkout at a time

Two sessions on one working copy share one HEAD; a second concurrent
session worked in a worktree or its own clone. What survives: the
profile contract's Lanes section asks how concurrent sessions are kept
apart where a checkout is shared.

### The record: `episodes/<date>-<topic>/`

At the repo root, beside the knowledge tree and never inside it, with
its own `index.md` (draft, pending, merged); not loaded into sessions
by default. Each directory held **tapes** — OKF files with `type:
Brief | Findings`, and the fields `session`, `model`, `trigger`,
`branch`, `status` (briefs: `draft | pending | merged`) and `reviewer`
(findings). Single writer: one author per tape, a reply was a new
tape. `brief.md` stated requirements, constraints, decisions and
acceptance checks, not the solution. Findings were one tape per
author: `findings-self.md` for the implementer's self-assessment,
`findings-<reviewer>.md` for each reviewer, committed on the branch;
a reviewer that could not commit wrote the file or returned its text
for Mark to commit, both named in the attribution. The last commit on
the branch flipped the brief to `merged` and moved the index entry.

### Self-assessment before hand-back

After implementing a brief the implementer re-walked the steps it
actually took against the law, the profile and the consumer's
conventions, and reported every deviation, judgment call and latitude
in a findings tape of its own — "no deviations" stated, never
implied. What survives: the rule itself, in the constitution, with
the report written where the profile says in place of the tape.

### The reviewer

A fresh context — a read-only Refiner, a second session, another
model — given the brief and the diff and not Mark's reasoning. A
cross-model review was required only when the brief called for it.
Findings were committed as data; Mark verified their citations before
acting. What survives: Rule 6 still requires a reviewer's citations
to be checked, and the profile contract's Reviewer section asks each
consumer who reviews and how independence is kept.

### What moved instead of being retired

The quoting rule for frontmatter moved to the trees convention, and
the worktree base-ref fact moved from the episodes convention into
the constitution's "Refiners inherit". The resist-collapse rule,
"Refiners inherit", refusal by handing back, and the rule that state
is written before stopping stayed in the constitution, reworded to
stand without the episode nouns. Rule 8 changed in substance as
well: state is written into the trees and then committed, or — where
a profile reserves commits for Devon's ask — reported as uncommitted.

## What would justify revisiting

- A consumer that wants the episode flow as its build workflow: it
  can be restored as that consumer's own convention, cited from its
  profile under "How work reaches the main branch", from the text at
  `v1.1.2`. That costs nothing in the shared law.
- Two or more consumers building the same way: the flow could return
  as a **separate artifact** beside the SPEC, vendored only by the
  consumers that use it. Putting it back inside the SPEC would bring
  back the failure recorded above.
- Evidence that work built without a per-unit record loses the
  "why did this change?" trail the tapes kept. The second consumer
  answers that question with its ruling log, its registers and pull
  requests folded into the tree before merge; if that proves thinner
  than the tapes, the record half of the convention (not the flow) is
  the part to bring back.
