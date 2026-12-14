# Self-review: run RAA against RAA

RAA was built by running REA against REA. It keeps improving the same way: the
method is periodically turned on itself, checked against what recent analyses
taught, and changed only where evidence shows it should be.

## When to run it

- After every fifth completed RAA dossier, or sooner when a person asks.
- Immediately when an analysis hits one of these signals: a claim that would
  not fit any label or authority class, a subject that matched no route, a
  mapping whose strength could not be graded, a correction from the person, or
  a conclusion that later turned out wrong.
- When REA's own method changes upstream (its skill, `AGENTS.md`,
  `tool-design.md`, or the Evidence and unknown schemas in `src/domain/`), rerun
  [rea-self-analysis.md](rea-self-analysis.md) against the new version and
  carry the differences into RAA.

## What to review

The subject is RAA itself: `SKILL.md` and its references. The evidence is the
recent dossiers, the person's corrections, and the signals above. Run the
normal method with these questions:

1. **Labels and authority.** Which claims were hard to label, or were forced
   into an authority class that did not fit? (Tracks self-analysis U2.)
2. **Routes.** Which subjects needed the unrecognized-subject fallback, or two
   routes that disagreed? Is a new route warranted, or an existing one wrong?
3. **Mappings.** Which cross-domain mappings were graded `identity` or
   `analogy` and later failed a prediction? Which skeletons recurred often
   enough to add to the list?
4. **Unknowns.** Which unknowns stayed `open` or `blocked` across analyses, and
   is the reason the method or the world?
5. **Errors.** Every conclusion that turned out wrong: which step let it
   through (label upgraded in a summary, missing search boundary, mapping used
   as proof, structure presented as behavior)?
6. **Cost.** Which steps produced material the person did not need? Summary
   first means cutting those.
7. **REA drift.** What changed in REA since the last review, and does it carry
   over?

## How to change RAA

- Each proposed change is an Evidence-backed finding: what happened (observed,
  with the dossier or correction it came from), what step allowed it, and the
  smallest change to the method that would have caught it.
- Change the owning section only. Do not add a second rule that repeats or
  patches another; fix the first one.
- Prefer removing a rule that caused errors or waste over adding one.
- Do not generalize from a single case unless the error was serious; record it
  as an unknown and wait for a second instance.
- Bump `metadata.version` in `SKILL.md` and add a row to the log below.
- Changes go through a pull request so the person can review them.

## Improvement log

Newest first. Each row cites what it was learned from.

| Version | Date       | Learned from                                                    | Change                                                                       |
| ------- | ---------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 2       | 2026-12-14 | Person's request: the method must learn from its own use        | Added this self-review practice and log.                                     |
| 1       | 2026-12-14 | [REA run against REA](rea-self-analysis.md), findings F1 to F17 | First version: REA's software-independent method generalized to any subject. |

## Open items to watch

- U2 from the self-analysis: are seven authority classes the right set?
- U3 from the self-analysis: is "how a concept performs when applied" a fair
  analog of runtime observation?
- RAA has not yet been used on a real subject; the first five dossiers are the
  first real evidence about the method.
