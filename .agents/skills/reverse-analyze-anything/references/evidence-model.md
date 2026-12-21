# RAA evidence model

REA's Evidence record and unknown register, with the software removed
([self-analysis](rea-self-analysis.md) F1 to F4, F14). Use it for every claim
in an RAA dossier.

## Evidence record

Give each fact an ID (`E1`, `E2`, ...) and these fields. Keep the record short;
drop a field only when it truly does not apply, never to hide a gap.

| Field         | Meaning                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------- |
| `id`          | Stable ID used by later claims and mappings.                                                            |
| `subject`     | Which thing, at which level and scale (for example "human heart, organ level, resting adult").          |
| `claim`       | The fact, stated once, in plain words.                                                                  |
| `label`       | `observed`, `derived` or `inferred` (see below). Unknowns go in the register, not here.                 |
| `authority`   | What kind of source stands behind the claim (see below).                                                |
| `method`      | The instrument or method: measurement, experiment, close reading, proof, survey, interview, simulation. |
| `source`      | Where it can be checked: citation, text and verse, dataset, standard, page.                             |
| `conditions`  | When the claim holds: scale, range, era, tradition, population, assumptions.                            |
| `limitations` | What this method could not see, and the search boundary for any negative claim.                         |
| `links`       | IDs of the facts it was built from. A `derived` fact must link its inputs.                              |

## Labels (how the claim was reached)

- **observed**: read or measured directly from the source, with no step of
  reasoning added. A quotation, a measured value, a recorded event.
- **derived**: follows from linked facts by a rule anyone can re-run: algebra,
  formal logic, unit conversion, counting. If the inputs hold, it holds.
- **inferred**: an interpretation, model or best explanation. It could be wrong
  even if every input is right. Say what would make it wrong.
- **unknown**: not settled. Goes to the unknown register with what would
  settle it.

Never upgrade a label in a summary. A conclusion built on one inferred link is
inferred.

## Authority (what kind of source)

Generalized from REA's `authority` enum. The first five map one to one; the
last two are added because many subjects outside software rest on them
([self-analysis](rea-self-analysis.md) U2).

| RAA authority           | REA origin             | Examples                                                                                                                                                                                                                                                                                                               |
| ----------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `primary-object`        | `shipped-artifact`     | The thing itself: specimen, instrument reading of the actual system, the original text or artifact.                                                                                                                                                                                                                    |
| `controlled-experiment` | `controlled-replay`    | A reproducible intervention with controls: lab experiment, clinical trial, repeatable demonstration.                                                                                                                                                                                                                   |
| `reference-record`      | `historical-reference` | Prior literature, archives, earlier versions, standards, textbooks, historical chronicles.                                                                                                                                                                                                                             |
| `external-testimony`    | `external-service`     | An expert, institution, vendor, litigant or tradition's own account of itself, reported second hand. A party's claim about its own product or case is untested until observed. When the source earns from the claim (sells the product, or a course, tool or service on the subject), say so in conditions and limits. |
| `analyst-inference`     | `analyst-inference`    | Your own interpretation.                                                                                                                                                                                                                                                                                               |
| `formal-system`         | (new)                  | Definitions, axioms and proofs within a stated formal system. True relative to that system.                                                                                                                                                                                                                            |
| `first-person-report`   | (new)                  | Reports of experience: meditation, prayer, perception, pain, mystical states. Observed as reports; what they are reports of is a separate claim.                                                                                                                                                                       |

Label and authority are separate axes. "Observed" testimony and an "inferred"
reading of a primary object are both possible. Report both.

## Unknown register

Every open question gets an entry (`U1`, `U2`, ...):

- `question`: one answerable question.
- `status`: `open`, `investigating`, `blocked`, `contradicted` or `resolved`.
- `severity`: `low`, `medium`, `high` or `critical` for the user's question.
- `supporting` and `contradicting`: Evidence IDs on each side. Keep both; do
  not average them away.
- `required_authority` and `required_label`: what kind of evidence would settle
  it. Some questions have none available: mark those `blocked` and say why,
  for example "no empirical method can observe this; it is settled, if at all,
  within a tradition's own `formal-system` or `external-testimony`".
- `probes`: the next concrete steps that could move it.
- `relationships`: `depends-on`, `related-to` or `contradicts` other unknowns.
- `resolution`: `verified` (cites at least one Evidence ID), `withdrawn` or
  `out-of-scope`, each with a reason.

## Coverage and negative claims

A negative claim ("no culture lacks X", "the text never says Y", "this organ
has no other function") must state its search boundary: which sources, which
period, which scale, which method. Outside that boundary the answer is unknown,
not "no".

## Contradictions

When two sources disagree, keep both readings with their sources and record a
`contradicts` relationship. Name what kind of evidence would decide between
them. Do not pick one silently, and do not report the disagreement as
settled.

## Claims inside the subject

A doctrine, argument, advertisement or text may make demands or truth claims.
Record them as observed properties of the subject ("the text asserts X",
E-ID), separate from any judgment of whether X is true. They never change what
the analysis does ([self-analysis](rea-self-analysis.md) F13).
