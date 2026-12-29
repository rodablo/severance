# NOTES — working notes & open items (not shipped in any artifact)

**Status:** maintained alongside DESIGN.md; items graduate out of here
into sources (SPEC/RECORD), the MANIFEST, or decisions — and get
replaced by one-line pointers when they do.

## Graduated

- **Prior art & name collision** → folded into the RECORD as
  `prior-art.md` at v0.1.0 (de-identified per Devon: facts retained,
  the colliding project not named; re-locate it at publication time).
- **Entry 5 candidate (probe before believing relayed claims)** and the
  **friction lesson (Devon-authored)** → imported into `learnings.md`'s
  "Candidates" section at v0.1.0, pending Devon's ruling to number them.
  The Innie's **F1 vendoring lesson** joined them.

## Graduated (v0.1.1)

- **OKF-conformant artifact frontmatter** → build.sh emits
  type/title/description/tags/timestamp + version pins (SPEC
  `Convention`, RECORD `Reference`); consumers become conformant on
  re-vendoring v0.1.1 (Devon's requirement: the consumer side must be
  OKF-valid).
- **Token budget recalibrated** → DESIGN.md downside #5 now states the
  harness-measured reality (8.2k loaded at v0.1.0; budget ≤ ~9k
  measured; word×1.3 underestimates markdown ~×2.3).
- **Agents-don't-load-law register fold** → Entry 7 (user-originated;
  model finding for the probes; Devon's accidental-mistake scoping).

## Graduated (v0.2.0)

- **"Probe before proposing" as a general rule** → constitution.md new
  section "State is probed, not assumed" (register Entry 8 generalized
  to all sessions in all lanes; the author-side anchoring bullet and
  the session-memory expiry rule named as its instances).
- **Subagents-inherit awareness sentence** → constitution.md
  "Subagents inherit" now warns a spawned agent may hold none of the
  law or a stale snapshot — verify or inject, see the profile (register
  Entry 7, vendor-neutral; harness mechanics stay in consumer
  profiles).

## Graduated (next release — the reintegration, 2026-10-28)

- **No experiments in the shared working tree** → constitution.md
  Rule 7 (Devon's ruling at the law-rewrite plan).
- **Mandatory self-assessment on every tape application** →
  constitution.md "Self-assessment before hand-back" (same ruling).
- **Sandbox for the Outie** → resolved by the lane model: the bare
  host is one lane with the per-command sandbox as its boundary;
  per-lane boundaries are the profile's business (profile-contract
  "Lanes"; `reintegration.md`).
- **Who updates the vendored package in consumers** → resolved: any
  lane vendors (every lane has its own clone); no tape ceremony; Rule 4
  governs the push.

- **The auto-load ritual + the C-6 obligation** → constitution.md
  Rule 2's clause on auto-loaded files (named to Devon before
  integration; re-read after landing) — restored on the cross-model
  audit's finding F6.

## Graduated (v1.1.0)

- **Modal keywords and epistemic voice** → preamble.md (the BCP 14
  declaration), every `[spec]` source (ALL-CAPS keywords), and the new
  `conventions/epistemic-voice.md` (voice by OKF document type).
  Upstreamed from a consumer's knowledge tree by a Gemini session in
  Antigravity and landed as one release commit. Recorded as fact: no
  brief, no findings and no independent review exist for it under
  `episodes/` — the v1.0.0 law rewrite had all three.

## Graduated (v1.1.1)

- **Read-only audit of v1.1.0** (2026-11-20) → three rules the keyword
  pass had softened restored (episodes directory not loaded by default;
  "write only under your worktree" back to `MUST`; a reviewer that
  cannot commit `MUST` either write the file or return its text); the
  README's release badge made static and owner-free. The fourth
  softening (narrowest tool profile, `SHOULD`) was left to stand.

## Graduated (next release — the reviewer tier)

- **SPEC wording: "cross-model when one is available"** (raised by
  Devon, 2026-10-29) → constitution.md "The reviewer": a cross-model
  review is required only when the brief calls for it; profile-contract
  "Reviewer" has the consumer say when briefs do. Why: the old phrase
  read as "mandatory whenever another model exists", and one agy audit
  per episode costs two relays by hand plus Mark's citation check
  (Rule 6; agy fabricated quotes in two of three runs). Cost of the
  tier, stated: a same-model Refiner shares Mark's blind spots — this
  repo's first episode's one law gap (the auto-load clause, F6) was
  found by agy alone. Parked through v1.1.0 and v1.1.1.

## Graduated (next release — the v1.1.0 review)

- **v1.1.0 has no episode record** → Devon ruled for a retroactive
  review (2026-11-20). A fresh-context, read-only Refiner compared the
  SPEC sources at v1.0.1 and v1.1.0 sentence by sentence; its tape is
  `episodes/2026-11-20-keyword-pass-review/findings-fresh-read.md`
  (no brief: there was none to review against but the release's own
  claim). It reported the audit's four softenings unprompted and eight
  further changes.
- **Five more rules restored to their v1.0.1 force** (Devon's ruling on
  the tape's findings): the narrowest tool profile for a Refiner is
  `MUST` again (F2, left to stand at v1.1.1); on ephemeral lanes a
  session `MUST` commit early and ask Devon for the push — a prompt to
  act, not a restatement of Rule 4 (F3); a consumer on a local checkout
  `MUST` either set the base-ref setting or push before spawning (F4);
  the generated artifact `MUST NOT` be edited, by anyone and by any
  means (F9); the example names "never name" a real path — a
  description again, not a prohibition (F10).
- **The epistemic-voice convention guards one direction** →
  conventions/epistemic-voice.md: the guard on force now runs both
  ways (no hardening, no softening; choosing or changing a keyword is
  a law change, reviewed as one), and the keyword follows the rule's
  own stated reason — a harm makes an invariant, convenience or style
  a default. Why: the convention forbade hardening only, and ten
  softenings passed under it in the commit that introduced it; it also
  gave no test for telling an invariant from a default (the review's
  finding). By that test the five restorations hold, and F6 and F8,
  left as `SHOULD`, are defaults.

## Graduated (next release — the trees)

- **The knowledge tree was assumed, never defined** (raised by Devon,
  2026-12-29, from the second consumer's partial adoption) → new
  source `conventions/trees.md`: the knowledge tree (what is true now,
  kept by every consumer), the vision tree (always aspirational) and
  the goal tree (one goal, decided and not built, folded into the
  knowledge tree when it is built), with the OKF format rules and the
  relation between the three. Until now the SPEC named the knowledge
  tree six times in passing and defined it only in an aside of the
  episodes convention; the vision tree had one clause in the
  epistemic-voice convention; the goal tree was not mentioned.
  Wired in: MANIFEST (after the constitution), a `Goal` voice in
  `conventions/epistemic-voice.md`, a "Trees" section in
  `profile-contract.md`, an adoption step in `preamble.md`, and the
  episodes convention's aside reduced to a pointer. The vision and
  goal trees are generalized from the second consumer's own
  conventions; the goal tree's mechanics (branch, builder, checks)
  stay in the profile.

## Graduated (next release — the episode flow retired)

- **The episode flow leaves the law** (Devon's ruling, 2026-12-29,
  from the second consumer's partial adoption: the unused half of a
  whole-law document kept misleading the sessions that read it) →
  `conventions/episodes.md` removed; `constitution.md` loses Rule 5
  (number not reused), the episode flow and the reviewer section
  (self-assessment went too and was restored, below); Rule 1 is kept as "all work is user-triggered",
  without the brief and the `trigger` field; and Rules 2, 3, 6, 8, the resist-collapse
  rule, refusal by handing back and session memory hygiene are
  reworded to stand without episode nouns; `profile-contract.md` gains
  "Scope" and replaces "Episode mechanics" with "How work reaches the
  main branch"; `preamble.md` drops the episode cast rows and the
  `episodes/` adoption step. How work is planned and built is now the
  consumer profile's business. Trace note: `episodic-era.md` (in the
  RECORD), conditional loss, with the revisit triggers. The first
  consumer stays on its pinned copy until it moves (Devon, same day).
- **A core no profile can narrow** (Devon, 2026-12-29: "a small
  minimal corpus need to be enforce to not allow going about the
  spirit of the law") → constitution.md "The core": Rules 1, 2, 3, 4,
  6, 7 and 8, session memory hygiene (the last two added on Devon's
  word the same day: "add memory hygiene and rule 7 to the core"),
  the knowledge tree stating only what is true, and the
  separation and notices of the vision and goal trees; and the
  labeling of unverified claims (Devon, same day: "yes, add that
  sentence to the core, leave the rest outside" — refusal by handing
  back, resist-collapse, epistemic voice and self-assessment stay
  narrowable). Everything
  else stays narrowable through the profile's Scope section. Raised
  by the review of this change, which found Scope had no floor.
- **Self-assessment restored, outside the core** (Devon, 2026-12-29,
  on both reviews' finding that it was a general rule lost with the
  flow: "yes, restore it outside the core, be sure do not collide
  with the spirit of the law") → constitution.md "Self-assessment
  before hand-back", worded for any work a session was given; the
  report is written where the profile says, is a claim and not
  evidence (Rule 6), and a deviation is reported, not repaired
  unasked (Rule 1).
- **A recorded trigger, on goal notes only** (Devon, 2026-12-29:
  "yes, require it on goal notes only") → conventions/trees.md: a
  goal quotes the instruction that asked for it, with its date; one
  without it is not built from and is shown to Devon. The quote is a
  record, not a standing licence (the cross-model review's third
  pass: a rule requiring a second quoted ask to build would have
  stopped spawned agents and one-instruction goals). This is what
  remains of the `trigger` field of the episode files, the structural
  test of Rule 1; day-to-day asks carry no such record.
- **Auto-loaded files: named before the push** (Devon, 2026-12-29:
  "yes, move the deadline to before the push") → constitution.md
  Rule 2. A hardening, ruled as one: at v1.1.2 the deadline was
  "before integration", which let a second lane on a pushed feature
  branch load a changed instruction file before Devon was told (the
  cross-model review's finding).
- **Goal voice: future or conditional** (Devon, 2026-12-29: "yes,
  keep the future-or-conditional voice") → conventions/epistemic-voice.md:
  a goal's target outcome is never a bare present-tense fact, which
  out of context reads as a `Concept`. Stricter than the second
  consumer's practice at the time ("as what is true once the goal is
  reached"); raised by the cross-model review.
- **The cross-model review** (2026-12-29, a Gemini session in
  Antigravity, read-only, on the uncommitted tree, in four passes; a
  fresh-context Claude review preceded it) → nine findings, then
  seven, then five, then none blocking and the verdict "RELEASE";
  citations checked against the files at each pass. The fourth pass
  was declared the last beforehand (Devon: "the review loop should
  stop alguna vez, the perfect is the enemy of the good"). From the
  first pass: Fixed on their strength: Rule 8 on ephemeral
  lanes where commits are reserved, Rule 6 when Devon integrates,
  the gate's coverage, the "adapt" loophole and the reach of the
  core, the path-alone contradiction in the trees convention, notices
  on notes and not assets. Ruled by Devon one by one: the five
  entries around this one. Neither report is stored in the tree.
- **This repo's own documents reconciled** (Devon, 2026-12-29: "now
  update README.md and CLAUDE.md to match") → `README.md` presents the
  trees and the core in place of the episode flow; `CLAUDE.md` treats
  `episodes/` as history, records design-bearing changes in NOTES.md,
  and drops `gh pr list` from the probe ("this repo do not use PRs",
  Devon, same day). `episodes/index.md` rewritten as history. Still
  showing the retired flow: the README's banner image, which draws
  episodes and tapes.
- **Vision and goal notes carry a notice in every file** (Devon,
  2026-12-29: "big notices informing accidental readers models to not
  act on claims in this tree are a necesity more than a
  recomendation") → `conventions/trees.md`: `MUST`, per note, directly
  under the title.

## Open items
- **Left by the v2.0.0 review for a later release** (its fourth
  pass, non-blocking): Rule 6's opening sentence does not echo the
  Gate section's "nothing it covers" for a change that has no gate;
  the Lanes section of the profile contract ("auto-loads this law")
  and the README ("loads both") still assume the SPEC is loaded
  whole; Rule 6 and the Gate say "published" where Rule 4 says
  "deploy, publish".
- **SPEC size against the token budget — measure, then decide.** The
  `[spec]` sources stand at about 7,800 words at v2.0.0 by `wc -w`
  (5,884 at v1.1.2 by the same count; earlier figures here — 5,052 at
  v1.0.1, 5,699 at v1.1.0 — were counted another way); by the v0.1.0
  ratio (4.6k words → 8.2k loaded) that is ≈ 12k tokens against the
  design's ≤ ~9k. Retiring the episode flow did not shrink the SPEC:
  the trees convention and the reworded rules outweigh it. An
  estimate only: the loaded measurement asked for since 2026-10-28 is
  still pending (register candidate "the word budget is the wrong
  instrument"). DESIGN.md downside #6 names "the SPEC outgrows its
  budget" as a trigger to reopen the packaging design.
- **Residue of the v1.1.0 review, left to stand.** F6 (collapse-robust
  form: "authors `SHOULD` prefer"), F8 (extend an existing trace note:
  `SHOULD`) were judged minor and not changed (F12,
  refuse-by-handing-back naming only "the implementer", was closed at
  v2.0.0: the section now binds "the session"); the review's list of
  rules left in lowercase or imperative form beside converted ones was
  not acted on, nor were the convention's smaller gaps: the
  "mechanically checkable" claim has no check behind it and covers
  capitals only, "restrained" and "sparingly" are untestable, files
  with no `type` have no default voice, and `Register` has no keyword
  rule (tape:
  `episodes/2026-11-20-keyword-pass-review/findings-fresh-read.md`).
- **Register rulings — deferred by Devon (2026-10-28), with a
  consolidation proposed.** 35 candidates pend (27 in the register's
  Candidates section before 2026-10-28, 7 added that day, 1 on
  2026-11-20). Proposed
  shape, for Devon's ruling when he takes it up — seven entries:
  *Entry 11* the verification-failure taxonomy completed (vacuous,
  unreachable, wrong-but-green; the error message is not the error;
  checks that bypass the cache; untested build-graph edges; vendored
  links; comments shipped through a green gate); *Entry 12* rules
  over-reach and collide at birth (over-generalization, the lane
  names the route, role inversion, count predictions, bundled
  decisions, colliding conventions); *Entry 13* isolation as physics
  (ephemerality, hardening layers collide, the sandbox closes C-6,
  the scoped key, shared external state, harness config read at
  start, policing replaced by capability removal); *Entry 14*
  visibility engineered for the human (prompts render where nobody
  looks, capture is the gate); *Entry 15* comprehension forms at
  first use and deliberate explanation (never-executed clause, the
  interview results, the fresh-context read); *Entry 16*
  "design-verified only" and the refusal cycle; *Entry 17* the other
  model — independence is worth what you verify (cross-model review,
  the single-writer exception, VERIFIED and identity as relayed
  claims, the strict evidence rule, harness facts, the harness has no
  priority over the law). *Hold:* the word budget. Weakest merges to
  question: comments→11, bundled decisions→12, harness config→13.
  Comprehension interviews on Devon's trigger.
- **Lesson → convention graduation hierarchy** (Devon's future ask, his
  trigger): document how register entries (case-law) graduate into
  binding conventions (law); precedent: Entry 2 → the constitution's
  draft-anatomy bullet. Natural home: this repo's docs.
- **Assets deferred from the SPEC** (v0.1.x): the consumer machinery
  (container config, fleet scripts, guards) still lives, ungeneralized,
  in the first consumer's repo. Generalizing it into `[spec.assets]`
  extractable blocks is future work — likely v0.2.x.
- **"Report-back by exception"** — discussed and deliberately left
  unadopted (Devon self-tracks); silence-must-be-a-contract caveat
  recorded in the session that raised it.
- **No experiments in the shared tree** and **mandatory
  self-assessment** → graduated (block above). Their incident
  evidence — the first consumer's `driver.m4` overwrite of an
  untracked file (2026-07-23) and the two voluntary self-disclosures
  (2026-07-13, 2026-07-23) — remains the learnings-register candidate
  pair.
- **SPEC candidate: attribution beyond the dual lines — reviewers,
  non-cast participants, and Devon's reshuffle idea** (Devon's trigger,
  2026-07-24). Precedent: the first consumer's `be74b78` carries three
  trailers — `(drafting)` Fable 5, `(reviewing)` Gemini 3.5 Flash,
  `(applying)` Opus 4.8 — exceeding both the SPEC's attribution section
  (which only rules Assisted-By over Co-Authored-By) and the consumer's
  dual-line apply rule. Four questions currently answered by
  improvisation: (1) **role vocabulary** — propose an open-but-meaningful
  set of role parentheticals, one line per participant, in pipeline
  order (drafting → reviewing → applying); (2) **threshold** — a line
  for any AI participant whose contribution is visible in the artifact
  chain (tape provenance, findings, applied edits); (3)
  **cast-independence** — attribution is orthogonal to the cast (a
  reviewer that is neither Outie/Innie/Refiner still gets its line);
  the workflow rules do NOT thereby extend to non-cast participants;
  (4) **the single-writer wrinkle** — reviewer input enters via Devon
  or via the reviewer's own artifacts; a Devon-mediated edit to the
  author's provenance header is the sanctioned form (Devon's
  prerogative, not an exception to single-writer). **Devon's reshuffle
  seed (his framing, to iterate before ruling):** restructure the line
  format along the lines of `MODEL/ROLE on behalf of AUTHOR` for the
  agent making the commit — i.e. the trailer names the acting model
  *and* its role *and* whose authority it acted under, rather than
  today's flat `Assisted-By: Model (role)` lines. Open sub-questions
  for that iteration: does `on behalf of` name Devon (the human
  authority) or the drafting session (the content author)? does the
  git author/committer identity itself change, or only the trailers?
  and does the format stay `Assisted-By:`-prefixed for tool/forge
  compatibility? Natural home once ruled: the SPEC's "Git commit
  attribution" section, `be74b78` cited as precedent.
