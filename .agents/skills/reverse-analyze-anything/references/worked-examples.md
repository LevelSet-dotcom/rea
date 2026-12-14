# Worked examples

Short dossiers that show the method's shape. They are written from standard
reference knowledge; a real analysis cites specific sources in each Evidence
row. Sources below name where each fact can be checked.

## 1. Physiology: how the resting heart sets its pace

**Answer.** The sinoatrial (SA) node depolarizes spontaneously and sets the
rate (E1, observed); the autonomic nervous system tunes that rate up and down
(E2, observed); stroke volume adjusts to filling through the Frank–Starling
mechanism (E3, observed), and output is rate times stroke volume (E4, derived).
Weakest label: observed for the mechanism, derived for output.

| ID  | Claim                                                                                                                             | Label    | Authority             | Source                                             |
| --- | --------------------------------------------------------------------------------------------------------------------------------- | -------- | --------------------- | -------------------------------------------------- |
| E1  | SA node cells show spontaneous diastolic depolarization and fire first; resting adult rate is roughly 60 to 100 beats per minute. | observed | reference-record      | Physiology textbooks (for example Guyton and Hall) |
| E2  | Sympathetic input raises rate; vagal (parasympathetic) input lowers it.                                                           | observed | controlled-experiment | Same; classic nerve stimulation experiments        |
| E3  | Greater end-diastolic filling increases stroke volume within a physiological range.                                               | observed | controlled-experiment | Frank (1895), Starling (1914)                      |
| E4  | Cardiac output = heart rate × stroke volume; about 70 bpm × 70 mL ≈ 4.9 L/min at rest.                                            | derived  | formal-system         | From E1, E3 typical values                         |

Level stack: ion channels → pacemaker cell → SA node → conduction system →
chambers → circulation → whole-body regulation. Recurrence: negative feedback
(baroreceptor reflex) at the system level, and feedback in channel gating at
the cell level. Mapping M1: blood flow through vessels to electric current
through resistors (pressure ↔ voltage, flow ↔ current, vascular resistance ↔
resistance). Strength: `identity` for steady laminar flow (Poiseuille);
breaks for pulsatile flow and elastic vessels, which need capacitance and
inertance terms (the Windkessel models). Unknown U1 (blocked, outside scope):
any individual's own heart; that needs a clinician.

## 2. Metrology: what a kilogram is now

**Answer.** Since 20 May 2019 the kilogram is defined by fixing the Planck
constant at exactly 6.62607015 × 10⁻³⁴ J·s (E1, observed). Mass is realized
from that definition with a Kibble balance or by counting atoms in a silicon
sphere (E2, observed). Definition and realization are different layers (E3,
derived).

| ID  | Claim                                                                                                   | Label    | Authority        | Source                                 |
| --- | ------------------------------------------------------------------------------------------------------- | -------- | ---------------- | -------------------------------------- |
| E1  | h is fixed at 6.62607015 × 10⁻³⁴ J·s, defining the kilogram with the metre and second.                  | observed | reference-record | SI Brochure, 9th edition (BIPM, 2019)  |
| E2  | Primary realizations: Kibble balance; X-ray crystal density (silicon sphere) method.                    | observed | reference-record | BIPM mise en pratique for the kilogram |
| E3  | The definition has zero uncertainty by construction; every realization carries measurement uncertainty. | derived  | formal-system    | From E1, E2                            |

Mapping M1: metrological traceability to REA's Evidence provenance (each
calibration step ↔ an Evidence link; uncertainty budget ↔ coverage and
limitations). Strength: `analogy`. Break: REA labels are categorical, while
measurement uncertainty is quantitative.

## 3. Cross-domain: one law in five domains

Subject: linear transport. Question: are Ohm, Fourier, Fick and Darcy the same
law?

| Domain      | Potential difference     | Flow            | Resistance-like term  | Law                  |
| ----------- | ------------------------ | --------------- | --------------------- | -------------------- |
| Electricity | Voltage                  | Current         | Electrical resistance | Ohm                  |
| Heat        | Temperature difference   | Heat flow       | Thermal resistance    | Fourier              |
| Diffusion   | Concentration difference | Particle flux   | L / (D·A)             | Fick (first law)     |
| Porous flow | Pressure difference      | Volumetric flow | μL / (k·A)            | Darcy                |
| Vessel flow | Pressure difference      | Volumetric flow | 8μL / πr⁴             | Poiseuille (laminar) |

**Answer.** As linear constitutive laws (flux proportional to the gradient of
a potential) they share one form, so M1 to M4 are `identity` mappings at that
level (derived by writing each as flux = −k ∇φ). Mechanisms differ (electron
drift, phonons and molecular collisions, random walk, viscous flow), and each
breaks at its own scale: nonlinearity at high fields or gradients, turbulence
for fluids, quantum and ballistic transport at very small scales. Prediction
from the mapping: any of these systems with a store (capacitance, heat
capacity, volume) will show first-order exponential relaxation, which holds
in each domain within its linear range.

## 4. REA itself

See [rea-self-analysis.md](rea-self-analysis.md): REA's method decomposed into
seventeen findings and generalized into this skill.
