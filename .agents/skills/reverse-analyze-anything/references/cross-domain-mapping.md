# Cross-domain mapping and fractal levels

Concepts overlap and patterns recur at many scales. RAA treats each recurrence
as a mapping that has to earn its strength, the way REA treats a match between
static code and runtime behavior as "a hypothesis, not causality"
([self-analysis](rea-self-analysis.md) F6).

## Universal primitives

Decompose every subject, in any domain, into the same small vocabulary. Using
one vocabulary is what makes mappings between domains checkable.

| Primitive  | Question it answers                                                                       |
| ---------- | ----------------------------------------------------------------------------------------- |
| Boundary   | What is inside the subject, and what is environment?                                      |
| Part       | What are the components at this level?                                                    |
| Relation   | How are parts connected (contains, depends on, acts on, means)?                           |
| Store      | What accumulates (energy, mass, charge, money, memory, belief)?                           |
| Flow       | What moves between stores, at what rate, driven by what difference?                       |
| Transform  | What changes form (energy conversion, translation, metabolism)?                           |
| Constraint | What limits or rules apply (laws, norms, structure)?                                      |
| Invariant  | What stays the same through change (conserved quantity, identity, doctrine)?              |
| Feedback   | Which outputs return as inputs, with which sign (stabilizing or amplifying)?              |
| Scale      | At what size, time or level does this description hold?                                   |
| Observer   | Who or what measures, and how does measuring affect what is seen?                         |
| Purpose    | What function does it serve, and for whom (record as inferred unless a source states it)? |

## Level stack (the fractal axis)

REA decomposes container, member, module, function, instruction, and finds the
layer where the asked-about behavior lives
([self-analysis](rea-self-analysis.md) F8). RAA builds the same stack for any
subject: whole, subsystems, parts, mechanisms, elements, and one level up, the
larger system the subject belongs to.

For each level, record the primitives above. Then check for recurrence: does
the same primitive pattern (for example a negative feedback loop, a branching
network, a potential driving a flow) appear at several levels? If it does,
record it as a **recurrence**, with each level's Evidence IDs.

Recurrence is a claim, not a decoration. State the **break scale**: the level
where the pattern stops holding (for example the continuum description of a
fluid fails at molecular scale). A pattern with no stated break scale has not
been checked.

## Mapping ledger

Each cross-domain mapping gets an entry (`M1`, `M2`, ...):

- **Source and target**: subject and level on each side, with Evidence IDs.
- **Correspondence table**: element to element (for example voltage to
  temperature difference, current to heat flow, resistance to thermal
  resistance).
- **Preserved relations**: which equations, orderings or dynamics carry over.
- **Breaks**: where the correspondence fails. Every honest mapping has some.
- **Strength**, one of:
  - `identity`: the same mathematics with corresponding variables, checked by
    deriving one law from the other's form. The mapping can make quantitative
    predictions.
  - `analogy`: shared structure (the same primitives and relations) but a
    different mechanism, or the math matches only qualitatively. Useful for
    generating hypotheses.
  - `metaphor`: shared language or imagery only. Fine for teaching; carries no
    evidential weight.
- **Label**: an `identity` checked by derivation is `derived`; an analogy is
  `inferred`.
- **Prediction**: something the mapping predicts on the target side that has
  not yet been checked there. A mapping that predicts nothing is a metaphor.

Never use a mapping to import a conclusion into the target domain without
evidence from the target domain. A mapping can tell you where to look; the
target's own owning method decides what is there.

## Common skeletons worth testing

These recur often. Treat each as a candidate to test, not an assumption.

- **Potential drives flow through resistance**: Ohm's law (electric charge),
  Fourier's law (heat), Fick's law (diffusion), Darcy's law (fluid in porous
  media), Poiseuille flow (blood in vessels). Usually `identity` at the level of
  linear transport equations.
- **Store with leak (first-order decay)**: RC circuit discharge, Newton's law of
  cooling, drug clearance, radioactive decay. Same exponential form; the
  mechanisms differ.
- **Negative feedback to a set point**: thermostat, body temperature,
  blood glucose, market price adjustment.
- **Positive feedback with a limit**: logistic population growth, epidemics,
  nerve action potentials, bank runs.
- **Conservation with transformation**: energy budgets, mass balance in
  chemistry, double-entry accounting.
- **Hierarchy of nested wholes**: cell, organ, organism; word, sentence,
  text; component, module, program; household, community, state.
- **Symmetry implies conservation**: Noether's theorem links continuous
  symmetries of physical laws to conserved quantities. It is a theorem about
  physical systems described by a Lagrangian; applying it elsewhere is an
  analogy at best.
