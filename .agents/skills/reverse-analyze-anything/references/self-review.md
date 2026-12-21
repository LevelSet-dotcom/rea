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

| Version | Date       | Learned from                                                                                                                                                                        | Change                                                                                                                                                                                                       |
| ------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 4       | 2026-12-21 | Dossiers in the project's shared files: Amazon KDP marketing and sales (its self-review signal), story payoff, winners, cartoon studio pipeline gaps; Suno S2 and S5 from version 3 | `external-testimony` asks to note when the source earns from its claim; the template opens with an "RAA dossier, <date>" line so reviews can find dossiers in any folder.                                    |
| 3       | 2026-12-14 | Dossiers: [Suno and music](https://github.com/levelset-dotcom/rea/pull/2) (S1, S2, S3), Romy Gray music system, Romy lyric writer, hybrid cartoon band (strains 1, 6)               | Software route split for owned source and hosted services; subject identity carries a date; `external-testimony` names vendors and litigants; template gains design-or-fix and self-review-signals sections. |
| 2       | 2026-12-14 | Person's request: the method must learn from its own use                                                                                                                            | Added this self-review practice and log.                                                                                                                                                                     |
| 1       | 2026-12-14 | [REA run against REA](rea-self-analysis.md), findings F1 to F17                                                                                                                     | First version: REA's software-independent method generalized to any subject.                                                                                                                                 |

## Open items to watch

- U2 from the self-analysis: are seven authority classes the right set?
- U3 from the self-analysis: is "how a concept performs when applied" a fair
  analog of runtime observation?
- Eight dossiers so far. Where they should live is still not settled (Suno
  S5): by 2026-12-21 they sat in the repo's `dossiers/raa/` and in three
  shared folders (`dossiers/`, `story-payoff/`, `engine-merge/`), one copied
  from a live doc and titled "REA dossier". Version 4 makes them findable;
  choosing one home is the person's call.
- Route gaps seen once each, waiting for a second case: human-in-the-loop
  production systems (Romy system), a persona as a configuration input (Romy
  system), rights and licences as a constraint (hybrid band), the person's own
  tools as instruments (hybrid band).
- Check the person's premise against the data before analysing why it holds
  (story payoff: "successful so far" was false for one of two channels). One
  case; the unknown register handled it.
- Taste: three dossiers (Suno S6, Romy system U7, lyric writer U1) left "does
  it sound good" to the person's ear. No error came from it, so no label yet.
- Superseded claims: a source that changed its story (Suno S4) and a "not
  found" left standing after its unknown was settled (hybrid band, subject
  identity vs U3). Different causes; watch for a second of either.
- Cost: multi-subject dossiers run long (Suno S7). The KDP (30 KB) and
  studio pipeline (26 KB) dossiers were long too, but each answered numbered
  questions the person asked, so no rule yet.
