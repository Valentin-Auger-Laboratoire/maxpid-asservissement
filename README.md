# MaxPID: modelling a position-controlled axis (kinematics and motor)

**▶ Web demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/maxpid/
Interactive input-output law, motor start-up and P/PI closed loop on the arm angle (added in 2026).

![Input-output law of the arm](images/loi-entree-sortie.png)

## Context
Engineering science work in **CPGE TSI** (French preparatory class, January and May 2024) on the **MaxPID**, a teaching bench for a position-controlled axis: a DC motor drives a screw, whose nut rotates an arm. I modelled it in two steps:
1. **kinematics**: planar kinematic diagram, geometric closure, then the input-output law between the rotation of the screw and the angle of the arm;
2. **the motor**: physical model of the DC motor in **Simscape** (MATLAB).

In 2026, I went back to both models and checked them with Python scripts (see [2026 verification](#2026-verification)). All values and equations are gathered in [`docs/valeurs.md`](docs/valeurs.md).

The repository stops at modelling: it contains no controller. For the closed loop, see my [PID controller](https://github.com/Valentin-Auger-Laboratoire/regulateur-pid).

### The bench
Photos of the school's MaxPID, taken in November 2024:

| Front view | Laid flat | The software during a test |
|---|---|---|
| ![The MaxPID bench from the front: motor, screw, loaded arm and protractor](images/12-banc-face.jpg) | ![The bench laid flat on the table](images/13-banc-dessus.jpg) | ![Software: set point 40.0°, measured position 38.6°](images/14-logiciel-consigne-40.jpg) |

- **Front view:** the motor drives the screw, whose nut rotates the arm loaded with masses.
- **Laid flat:** the weight of the arm no longer acts.
- **The software:** set point 40.0°, measured position 38.6°.

---

## 1. Arm kinematics (January 2024)

### Planar kinematic diagram

![Planar kinematic diagram](images/01-schema-cinematique.svg)

The spatial mechanism reduces to a planar diagram, with one colour per equivalence class:
- the frame;
- the motor body (2), pivoting at B;
- the screw (3);
- the nut (4), linked to the arm at C;
- the arm (5), pivoting at A.

Dimensions: OA = 69.5 mm, OB = 82 mm, AC = 80 mm, screw pitch 4 mm/turn. The length x = BC changes when the screw turns.

### Geometric closure
I write the relation **OA + AC + CB + BO = 0**, project it onto x₁ and y₁, then eliminate the screw angle α (cos² α + sin² α = 1):

> **x(θ) = √(a² + b² + c² + 2c(a·cos θ − b·sin θ))**

| Closure relation and projection | Elimination of α |
|---|---|
| ![Closure, projection](images/02-fermeture-1-manuscrit.png) | ![Closure, elimination of α](images/03-fermeture-2-manuscrit.png) |

(Handwritten answers, in French.)

### Screw-nut system and input-output law
One turn of the screw changes x by one pitch p, up to the sign of the helix. Taking β = 0 when θ = 0:

> **β(θ) = (x(0) − x(θ)) / p**, with x(0) = √((a + c)² + b²) = 170.51 mm

| Screw-nut | Law β(θ) |
|---|---|
| ![Screw-nut relation](images/04-vis-ecrou-manuscrit.png) | ![Law β(θ)](images/05-loi-beta-manuscrit.png) |

### Linearity
I plotted θ(β) in a spreadsheet, with a trend line, to find out whether the law is linear:

![Spreadsheet chart](images/06-tableur-courbe.png)

The law is **nearly linear**, with an average slope of about **3.41 °/turn**, but it bends towards the end of travel.

---

## 2. DC motor model in Simscape (May 2024)

### Equations
- electrical: `U = R·i + L·di/dt + e`, with `e = Ke·Ω` (back-EMF);
- electromechanical: `C = Kt·i`;
- mechanical: `J·dΩ/dt = C − f·Ω − Cr`.

**Motor datasheet:** 12 V, 8,700 rpm no-load, 20 mA no-load current, 11.5 mN·m stall torque, 1.26 A starting current, R = 9.5 Ω, Kv = 953 rpm/V, Kt = 9.62 mN·m/A, L = 0.82 mH.

### Model
I built the model with physical blocks:
- a DC voltage source, an ammeter and a voltmeter;
- R and L in series;
- an **electromechanical converter**: back-EMF on the electrical side, torque on the mechanical side;
- the inertia and a rotational speed sensor;
- the electrical and mechanical references, and the solver configuration block.

| Blocks used | Complete model |
|---|---|
| ![Simscape blocks](images/07-blocs-simscape.png) | ![Simscape model](images/08-modele-simscape.png) |

### Simulation (10 s, at 12 V)

| Voltage (V) | Current (A) | Speed (rad/s) |
|---|---|---|
| ![Voltage](images/09-scope-tension.png) | ![Current](images/10-scope-courant.png) | ![Speed](images/11-scope-vitesse.png) |

---

## 2026 verification
Coming back to this work, I wrote two scripts to **check each model against an independent calculation**. This is what you do before relying on a model to tune a control loop.

### Kinematics: [`scripts/loi_entree_sortie.py`](scripts/loi_entree_sortie.py)
- **Accuracy of the value table.** The table was built with a formula using rounded constants (18,000 for a² + b² + c² = 17,954.25, and 170 for x(0) = 170.51 mm). The exact law is shifted by 0.56 to 0.95° from it. On a lab bench this is negligible, but it is the order of magnitude to know for accurate positioning.
- **Trend line.** The spreadsheet slope, 3.4121 °/turn, is confirmed. The intercept depends on the chart type: a "Line" chart numbers the points from 1 to 27, whereas a "Scatter" chart uses β = 0 to 26. With the real abscissas, θ = 3.4121·β + 7.32.
- **Non-linearity in numbers.** The local slope goes from 5.6 °/turn at the start of travel to 2.9 °/turn at the end, and the curve deviates by up to 6.4° from the straight line. For an angle control loop, this must either be taken into account in the tuning, or β must be controlled and converted with the exact law.
- **Writing the screw-nut relation.** For a direct calculation, the safest relation is β = (x(θ₀) − x(θ))·2π/p (β in radians, right-hand helix). This keeps the reference x(θ₀) and the sign of the helix explicit.

### Motor: [`scripts/simulation_moteur.py`](scripts/simulation_moteur.py)
The script re-simulates the motor with the datasheet values (Runge-Kutta 4). The inertia J is not on the datasheet: I **assumed** it to be 1·10⁻⁶ kg·m². Friction is fitted to the no-load current.

![2026 re-simulation](images/simulation-moteur.png)

1. **The shape of the response.** Under constant voltage, one expects a current peak at start-up (U/R = 1.26 A), then an **exponential** rise of the speed, with τm = J·R/(Ke·Kt) ≈ 97 ms here. The 2024 simulation shows a straight ramp and an almost constant current (0.63 A), which means the block parameters were not those of the datasheet. 12 V / 0.63 A ≈ 19 Ω, and the slope would correspond to an inertia of about 7·10⁻³ kg·m². These are probably default block values. This is the first check to do on any simulation: **is the shape of the curve physically plausible?**
2. **The datasheet and the real motor.** The datasheet gives R = 9.5 Ω, whereas measurements on the bench gave between 2 and 3 Ω. For a faithful model, the parameters must be identified on the mounted motor: locked rotor for R, no-load test for Ke, run-down test for J and f.
3. **Internal consistency of the datasheet.**
   - Ke = 60/(2π·953) = 0.0100 V·s/rad and Kt = 0.00962 N·m/A agree within 4 %, as expected in SI units.
   - U/R does give the datasheet starting current.
   - However, the stated no-load speed (8,700 rpm) is below what Kv and the voltage give (about 11,400 rpm): it will have to be measured on the bench.
4. **What remains to be added.** The model represents the motor alone. The next step is to add the gearbox, the screw and the reflected inertia of the arm, then the load. With the input-output law from part 1, this gives the complete model of the axis, ready for tuning a controller.

## What this work taught me
- going from a real mechanism to a **planar kinematic diagram** and an **input-output law** through geometric closure;
- modelling a **DC motor** with physical elements;
- **verifying a model**: the shape of the response, orders of magnitude, whether the datasheet matches the hardware.

## Repository content
```
docs/valeurs.md              lengths, pitch, motor datasheet, assumed J, equations
scripts/loi_entree_sortie.py exact law, table, least-squares line (2026)
scripts/simulation_moteur.py motor re-simulation, RK4, datasheet values (2026)
images/                      photos of the bench, kinematic diagram (SVG), handwritten answers, spreadsheet, Simscape, plots
```
The scripts only use Python 3 and, for the plots, `matplotlib`.
