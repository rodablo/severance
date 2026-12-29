---
type: Index
title: Episodes
description: The briefs and findings of the two changes to this repo that were reviewed while the episode flow was law (v1.0.0 to v1.1.2). History — the flow was retired on 2026-12-29 and nothing is added here. Consulted on demand ("why did X change?").
timestamp: 2026-12-29
---

# Episodes

This directory is history. From v1.0.0 to v1.1.2 the law prescribed
that every unit of asked work was an **episode**: a brief (Devon's
approved plan, in frontmatter) → the work → the gate → a review →
Devon's authorization → integration, with each episode in its own
`<date>-<topic>/` directory holding `brief.md` and one findings file
per author. The episode flow was retired from the law on 2026-12-29;
its mechanics, the reason it lost and what would justify bringing it
back are in the trace note `episodic-era.md`, and the full text of the
convention is in this repo's history at tag `v1.1.2`
(`conventions/episodes.md`). The rationale for the flow is in
`reintegration.md`.

Nothing is added here. Later design-bearing changes to this repo are
recorded in `NOTES.md`.

## Merged

- [2026-10-28 — law rewrite](2026-10-28-law-rewrite/brief.md) — step
  2 of the Severance → Unsevered migration: the SPEC's sources
  rewritten to the episode flow. Ran on `master` by Devon's ruling;
  eight commits, `90f94f9` … the closing commit; reviewed by a
  fresh-context Refiner and by agy
  ([findings-fresh-read](2026-10-28-law-rewrite/findings-fresh-read.md),
  [findings-agy](2026-10-28-law-rewrite/findings-agy.md),
  [findings-self](2026-10-28-law-rewrite/findings-self.md)).

## Reviews without a brief

- [2026-11-20 — retroactive review of the v1.1.0 keyword pass](2026-11-20-keyword-pass-review/findings-fresh-read.md)
  — release v1.1.0 shipped with no brief, findings or independent
  review; a fresh-context Refiner compared the SPEC sources at v1.0.1
  and v1.1.0 sentence by sentence a day later. Twelve findings on the
  conversion: three fixed at v1.1.1, five more restored on Devon's
  ruling, the rest left to stand.
