# The profile contract

Every consumer project MUST provide a **`profile.md`** vendored beside
this SPEC, answering the questions this law deliberately leaves open.
An adoption without a complete profile is visibly incomplete. REQUIRED
sections:

## Scope

Which parts of this SPEC the project narrows, adapts or adds to — one
row per part (a numbered rule, a named section of the constitution,
or a convention), with its status. A part the profile does not list is in
force whole. Every narrowing or adaptation MUST be Devon's ruling,
quoted with its date: a session's reading of the law changes nothing.
Where the SPEC is not loaded whole into sessions, each part in force
MUST be named here so a session knows to open it. The core
(constitution, "The core") MUST NOT be narrowed, nor adapted into
something weaker; a row MAY say how a core rule is enforced or
tightened in the project. A part that is
not in use is named with that status and nothing more — the profile
MUST NOT describe it, because a description of a rule that is not in
force is read as the rule. The project's own conventions (the ones
this SPEC does not contain) are listed here too, each marked as the
project's own.

## Gate

The command(s) an integration MUST pass, with explicit pass criteria
(e.g. Cold Harbor: `make test` — every assertion PASS, 0 FAIL). The
gate MUST be run on the exact merge candidate; nothing it covers
reaches the main branch or is published without it. The section says which changes each command
covers: every change that can alter what the project builds, runs or
ships MUST be covered, and a kind of change that has no gate
(documentation that is neither shipped nor loaded into sessions as
instructions, for instance) is named as such, not left to inference. It says where the gate runs (a lane, a
continuous-integration service) and which lanes cannot run it,
lacking a toolchain or a browser.

## Lanes

One entry per lane the project is worked on from. Each entry MUST name:

- **the boundary** — what stops a session mechanically (a cloud VM, a
  container with its own clone, a per-command sandbox on a host);
- **the reach** — what only this lane can do (credentials, a browser,
  publishing, another model);
- **how Rule 4 is enforced** there (a harness rule that prompts
  before push, a sandbox approval, the law alone, a forwarded
  credential that must not be used without the ask);
- **the harness profile** — the file the harness auto-loads this law
  from (`CLAUDE.md`, `AGENTS.md`, …), its hook file, and any sandbox
  grants the lane needs; plus the setting that branches Refiners from
  the local HEAD where the lane works on a local checkout;
- **the checkout** — whether the lane has a clone of its own or shares
  a working copy with another lane, and, where it shares one, how
  concurrent sessions are kept apart.

Lanes are declaration-only: profiles MUST name them by their technical
kind.

## Trees

Where the knowledge tree lives and which file is its entry point;
which note is the open-work register; whether the project keeps a
vision tree and a goal tree, and the path of each. For a goal tree, the section MUST say when a goal is opened
and how it is closed (where the goal is written, who builds it, what
is folded and when the tree is cleared). Any document `type` the
project adds to the ones the trees convention names MUST be listed
here with its voice.

## How work reaches the main branch

This law does not rule on how work is planned and built; the profile
does. The section MUST say: how a piece of work is asked for and
where its plan is written; on which branch it is built and by whom,
and, where several agents build in parallel, how their writes are
kept from colliding;
when a session may commit (Rule 4 governs the push in every case);
where the implementer's self-assessment is written (unless Scope
marks that rule not in use);
who integrates and how (a merge on the main branch, a pull request
Devon merges); and any project-specific preconditions a session must
probe before changing the tree, each with its failure action (STOP
and tell Devon).

## Reviewer

Whether work is reviewed before it reaches the main branch, and by
whom — a read-only Refiner, a second session, another model — and how
read-only is enforced for it (tool profile, plan mode, a deny rule).
A review is worth what its independence is worth: wherever work is
reviewed, the reviewer MUST be a fresh context given the request and
the diff and not the author's reasoning or conclusion, and the author
MUST check its citations before acting on them (Rule 6). For a
project that reviews, the section MUST say where the reviewer's
findings are written so that they reach the record (Rule 2), and when
a
cross-model review is called for instead of the default (e.g. changes
to conventions or the gate, a trace-note removal, Devon's call): a
same-model reviewer shares the author's blind spots.

## Implementation docs

Where the consumer's own machinery documentation lives (container
setup, environment notes, harness configuration). This law never links
consumer files; the profile is the indirection point.
