# Subject routes

REA routes a target by what it demonstrably is, then hands it to the reader
that owns that format ([self-analysis](rea-self-analysis.md) F7). RAA does the
same with subjects. Classify the subject by its parsed facts, not by its name
or by what it resembles. A subject can take several routes; run each as a
separate lens and keep their evidence apart until the cross-domain step.

Each route lists: the **owning methods** (the field's own instruments, which
own interpretation of their data), the **structural reading** (REA's static
analysis), the **behavioral observation** (REA's runtime), the usual **layers**,
and the **traps** that most often produce wrong claims.

## Software, binaries, apps and websites

Hand off shipped artifacts to REA (`reverse-engineer-anything`). It owns them.
RAA can still frame the question, map the result onto other domains, and hold
the unknown register. Two cases do not fit that handoff:

- **Source the person owns.** When the code and docs can be read directly,
  read them as `primary-object` and use RAA's evidence rules; there is nothing
  to reverse-engineer. Where a model does the work, the decisive evidence is
  the input it was actually given compared with what it returned.
- **Hosted services.** Only the client is shipped. Observe the client and the
  service's contract (inputs, outputs, terms, limits). What the server does is
  `external-testimony` until a probe within the person's authority tests it;
  otherwise it stays in the unknown register.

## Physical systems and laws (physics, energy, mechanics, chemistry)

- Owning methods: measurement with stated uncertainty, controlled experiment,
  mathematical modeling, dimensional analysis.
- Structural reading: the governing equations, their variables and units,
  conserved quantities, symmetries, boundary and initial conditions.
- Behavioral observation: measured trajectories, responses to perturbation,
  experimental results.
- Layers: phenomenon, effective law, underlying mechanism, more fundamental
  theory. Name the scale and the regime (for example "Newtonian mechanics,
  speeds far below c").
- Traps: applying a law outside its regime; treating a model's variable as
  directly observed; confusing a conservation law (always) with an empirical
  law (within range). Check units on every derived claim.

## Energy and flows

- Track each stock (what is stored), flow (rate, with units), transformation
  and loss. Close the budget: inputs minus outputs equals the change in
  storage. An unclosed budget is an unknown, not a rounding error.
- State which conservation law applies and what the efficiency limits are (for
  example the second law of thermodynamics bounds every heat engine).

## Living systems (physiology, anatomy, ecology)

- Owning methods: anatomy and histology, physiology experiments, clinical
  measurement, genetics, comparative and evolutionary methods.
- Structural reading: anatomy at each level (molecule, cell, tissue, organ,
  system, organism, population).
- Behavioral observation: physiology, responses to load and disease.
- Find the control loops: sensor, set point, comparator, effector, feedback
  sign. Most physiology is regulation.
- Traps: reading purpose into structure ("designed to") where the evidence
  supports only function and evolutionary history; treating a population
  average as true of every individual. Do not give individual medical advice
  from a dossier; send the person to a clinician for decisions about their
  own health.

## Measurement systems (metrology)

Metrology is the closest relative of REA's evidence model: a traceability chain
is provenance, and an uncertainty budget is coverage.

- Owning methods: the SI and its definitions, calibration hierarchies,
  uncertainty analysis (the GUM approach), interlaboratory comparison.
- Structural reading: the definition of the unit, the realization that
  produces it, the chain of calibrations down to the working instrument.
- Behavioral observation: repeatability, reproducibility, drift.
- Traps: reporting a value without uncertainty; confusing a unit's definition
  with its realization; treating resolution as accuracy.

## Formal systems (mathematics, logic, computation theory)

- Owning methods: definitions, axioms, proof, counterexample.
- Every claim is `formal-system` authority and true relative to its stated
  axioms. Name them.
- Decompose a proof into lemmas with dependencies (a graph, like a call
  graph). An unproven step is an unknown, however plausible.
- Traps: smuggling an assumption; treating a conjecture backed by many cases as
  proven (cases are observations; the general claim stays unknown).

## Concepts, arguments and philosophy

- Owning methods: close reading, argument reconstruction, conceptual analysis,
  thought experiment, history of ideas.
- Structural reading: reconstruct the argument as numbered premises and
  inference steps. Mark each premise as observed (stated in the text), inferred
  (a charitable reconstruction) or hidden (required but unstated).
- Behavioral observation: how the concept performs when applied: its cases,
  consequences, counterexamples and the work it does in other theories
  ([self-analysis](rea-self-analysis.md) U3).
- Layers: claim, argument, framework, presuppositions.
- Traps: attacking a weaker version than the text states; treating validity
  (the steps follow) as soundness (the premises are true).

## Belief systems and religion

Analyze a tradition the way REA analyzes a target: describe what is there,
cite it, and keep claims about the tradition apart from claims the tradition
makes.

- Owning methods: textual and historical criticism, comparative religion,
  anthropology and sociology of religion, philosophy of religion, and the
  tradition's own interpretive methods (its theology, jurisprudence or
  commentary), each recorded with its authority.
- Structural reading: texts, doctrines, practices and rituals, institutions,
  ethics, symbols, calendar, and their history. Many traditions have several
  schools: record which one each claim belongs to.
- Behavioral observation: lived practice, surveys, ethnography,
  `first-person-report` evidence of experience.
- Layers: practice, doctrine, scripture, foundational claims, and the
  community that carries them.
- Traps: presenting one school as the whole tradition; turning a metaphysical
  claim into an empirical one or the reverse. Many foundational claims cannot
  be settled by any method RAA has; record them in the unknown register as
  `blocked`, with what the tradition itself counts as authority. Describe with
  respect and accuracy; the analysis neither endorses nor ridicules.

## Social, economic and institutional systems

- Owning methods: data and statistics, institutional and legal documents,
  history, field research, models.
- Structural reading: rules, roles, incentives, flows of money, goods and
  information.
- Behavioral observation: what actually happens, which often differs from the
  rules. Record both and the gap.
- Traps: correlation reported as cause; a model's assumption reported as a
  finding.

## Engineered physical artifacts (machines, devices, buildings)

- Owning methods: teardown, schematics and drawings, standards, testing.
- Follow REA's layering habit literally: enclosure, assemblies, components,
  materials; and for each, function, energy and signal paths.
- Stay within the person's authority over the object, and do not produce
  instructions that defeat safety interlocks or security protections (the RAA
  counterpart of REA's contribution scope).

## When no route fits

Use the unrecognized-subject protocol in [SKILL.md](../SKILL.md#when-no-route-fits-the-subject).
