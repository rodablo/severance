# The trees — knowledge, vision, the goal

A consumer's documentation lives in **trees**: directories of OKF notes
at the repo root, one per kind of statement. **The path says what a
statement is**: a reader, a search hit, or a session holding a single
sentence can tell from the path whether it is reading a fact, a
direction, or work in progress. The path is the first marker, not the
only one: the two trees whose sentences are not facts also carry a
notice in every note (below), for the reader who does not know what
the path means.

| Tree | Default path | A statement under it is | Kept |
|---|---|---|---|
| **knowledge** | `knowledge/` | true now — what is already done | always |
| **vision** | `vision/` | aspirational — where the project may go | when the consumer wants one |
| **the goal** | `the-goal/` | decided and not built yet — on its way to being true | when the consumer wants one |

Every consumer MUST keep a knowledge tree; the vision tree and the goal
tree are OPTIONAL. The consumer's profile names the path of each tree
it keeps (profile contract, "Trees"). The three kinds MUST NOT share a
directory, and a tree MUST NOT be nested inside another: the path is
the one marker a sentence still carries when it is read out of
context, away from its note's notice.

## The format (OKF)

Every note in every tree MUST be OKF: a markdown file headed by YAML
frontmatter that carries a `type`. Notes SHOULD also carry `title`,
`description`, `tags` and `timestamp`. The frontmatter MUST parse as
valid YAML: a value that contains `: ` or ` #`, or that begins with a
quote or another YAML indicator, MUST be written as one double-quoted
scalar with inner `"` escaped as `\"`. An unquoted `: ` reads as a
nested mapping and the note fails to render wherever it is read.

- **One concept per file; the path is its identity.** A note that
  grows a second concept is split.
- **`index.md` is reserved** in every directory: an overview that
  lists only notes that exist. A tree's root `index.md` is its entry
  point. An index in the vision or goal tree says which notes exist
  and carries its tree's notice (below); it makes no other claim.
- **Plain relative markdown links** between notes form the graph (the
  paths convention applies: no absolute or user-specific path).
- **Types.** The knowledge tree uses `Concept`, `Reference`, `Index`,
  `Convention` and `Register`; the vision tree uses `Vision`; the goal
  tree uses `Goal`. An `index.md` is `Index` in every tree. A goal
  tree's own rules MAY sit in it as one `Convention` note, the single
  exception to what the path means: it is in force, and says so at
  its top. Each type has its voice (epistemic-voice
  convention). A consumer MAY add types; its profile MUST name each
  one and the voice it takes.

## The knowledge tree — what is true now

The knowledge tree holds **what is currently true**: what is built,
what is in force, what was verified. It is always true because it
describes only what is already done.

- **A note is rewritten when the fact changes.** The change that makes
  a sentence in the tree false MUST correct that sentence. A stale
  note is worse than a missing one: it is read as fact.
- **History does not live in the notes.** What happened and what was
  learned go to dated `Register` notes, whose entries are not
  rewritten (an open item is the exception: it is kept current until
  it closes); a
  removed design goes to a trace note (trace-notes convention), which
  is a true statement about something that no longer exists.
- **Nothing unbuilt is stated as built.** Work that is known and not
  done appears in the tree only as an explicitly marked open item in
  the **open-work register** — a `Register` note the profile names
  (constitution, "Session memory hygiene"): a true statement that
  something is pending, never a description of it as if it existed.
- **Evidence travels with the claim.** A note says where a fact comes
  from (a file, a command and its output, a commit); what was not
  checked MUST be labeled *unverified* until a probe retires the label
  (Rule 6).

## The vision tree — where the project may go

The vision tree is **always aspirational**. No sentence in it states a
present reality, and none has to be grounded in a capacity that is
already implemented: it is the place where Devon steers the future.

- **A compass, not a specification.** A session SHOULD consult the
  vision when it recommends or weighs a trade-off, and say so when a
  choice would go against it or when something found in the repo
  suggests revising it.
- **It is never evidence.** A session MUST NOT cite a vision note as a
  statement of what is built; what is built is probed (Rule 3).
- **It authorizes nothing.** A session MUST NOT start work because the
  vision describes it. When Devon asks for something the vision
  describes, the prose there is a sketch: the session proposes a
  concrete design and confirms it before building.
- **Every note carries the notice.** Each note in the vision tree —
  its `index.md` included; an image or other asset is not a note —
  MUST open, directly under its title, with
  a prominent notice addressed to whoever lands on it by accident:
  the note is aspirational; nothing in it is a statement of what
  exists; nothing in it is an instruction to build. The path is not
  enough: a session reaches a note through a search hit or a link and
  reads it without having read this convention, and a notice in the
  tree's index does not travel with the file.
- **Built things are linked, not restated.** Where a vision note
  refers to something that is built, it links to the knowledge note.

## The goal tree — what is being made true

The goal tree holds **one goal** at a time in any one checkout: a
piece of work that is decided and not built — its purpose, its target outcome, the decisions taken with
their reasons, and what is still open. A goal is how an idea moves
from the vision into the truth of the knowledge tree: by being
implemented. Not every goal comes from the vision — day-to-day work
such as fixing a bug has no entry there and needs none — and not
every piece of work needs a goal tree: the profile says when one is
opened.

- **Decided, not true.** A session MUST NOT cite a goal note as a
  statement of what is built. Each note in the goal tree — filled or
  template, its `index.md` included, the tree's `Convention` note
  excepted — MUST open, directly under its
  title, with a prominent notice saying what it is: a goal being
  built, or a template that holds no goal; in either case not a
  record of what exists, with a pointer to the knowledge tree for
  what is true now.
- **A goal carries its trigger.** A goal MUST quote, with its date,
  Devon's instruction that asked for it, in the note that states its
  purpose; when a later instruction asks for it to be built, the
  session that receives it adds that quote. One instruction that asks
  for both is one quote. The quote is a record, not a licence: it
  shows that the goal was asked for and what was asked — an ask to
  open or discuss a goal is not an ask to build it — and a session
  that finds a goal in the clone still builds only on Devon's ask to
  it (Rule 1). A goal with no quoted ask MUST NOT be built from and
  MUST be shown to Devon. A spawned agent works from its spawner's
  prompt, and the spawner answers for the ask. A template holds no
  goal and needs no quote.
- **A goal is transient.** When it is built, or dropped on Devon's
  word, what became
  true MUST be folded into the knowledge tree — rulings, open items
  and lessons into their `Register` notes — and the goal MUST be
  removed from the tree. A finished goal MUST NOT stay behind as a
  standing specification; between goals the tree holds at most a
  template.
- **The vision follows.** When a goal realizes something the vision
  describes, the vision note SHOULD be updated so it no longer
  presents as an aspiration what is now a fact.
- **Provenance is kept apart.** A decision of Devon's is quoted with
  its date; anything else says whose reasoning it is.
- **The mechanics are the profile's.** How a goal is opened,
  discussed, built and closed — on which branch, by whom, behind which
  checks — is workflow, and this convention does not rule on it.
- **The default path is `the-goal/`**, written without a leading
  slash, so that it is not read as a harness's `/goal` command.

## How the trees relate

```
vision/ ── Devon picks an idea ──► the-goal/ ── built, then folded ──► knowledge/
           a fix, a chore, any other ask ──────────────────────────► knowledge/
```

- **One direction.** Statements move toward the knowledge tree, and
  only by being made true. Nothing is copied from the vision or from a
  goal into the knowledge tree ahead of the work.
- **Links.** A goal note MAY link into the knowledge and vision trees.
  Notes in the knowledge and vision trees MUST NOT link to a note a
  goal added: such a link presents the goal as something that exists,
  and it dies when the goal closes.
- **One home per statement.** A sentence lives in one tree; when its
  status changes it is rewritten in its new tree and removed from, or
  corrected in, the old one.

## Why

Sessions wake with no memory and read paragraphs out of context. A
description of something unbuilt, read as fact, produces work built on
a capacity that does not exist; a wish, read as an instruction,
produces work nobody asked for. Keeping the three kinds of statement
in three places makes the status of a sentence a property of its
path, which neither a reader nor a search can lose.
