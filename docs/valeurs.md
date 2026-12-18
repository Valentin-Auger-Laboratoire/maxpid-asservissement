# Values and equations

## 1. Arm kinematics

| Quantity | Value | Role |
|---|---|---|
| a = OA | 69.5 mm | O: origin of the frame, A: pivot of arm 5 on the frame (on x₁) |
| b = OB | 82 mm | B: pivot of motor body 2 on the frame (on y₁) |
| c = AC | 80 mm | C: joint between arm 5 and nut 4 |
| x = BC | variable | length set by the screw |
| p | 4 mm/turn | screw pitch (right-hand helix, ξ = −1) |
| θ | 0 to ≈ 92° | angle of arm 5 relative to x₁ |
| β | 0 to 26 turns | rotation of screw 3 relative to body 2 |

Equations:
- Geometric closure: **OA + AC + CB + BO = 0**
- Projection onto x₁: `a + c·cos θ − x·cos α = 0` and onto y₁: `c·sin θ + x·sin α − b = 0` (α: angle of BC relative to x₁, measured downwards)
- **x(θ) = √(a² + b² + c² + 2c(a·cos θ − b·sin θ))**, with a² + b² + c² = **17,954.25 mm²**
- Screw-nut: `x(θ) − x(θ₀) = −p·β` (β in turns), i.e. `dx/dt = −(p/2π)·dβ/dt` (β in rad)
- With β = 0 for θ = 0: **β(θ) = (x(0) − x(θ)) / p**, with **x(0) = √((a + c)² + b²) = 170.51 mm**
- Rounded formula from the lab handout: β = ¼·[170 − √(18000 + 160(69.5·cos θ − 82·sin θ))]. It gives θ = 0.95° for β = 0, then a deviation of 0.56 to 0.95° from the exact law.
- Nearly linear law: least-squares line θ ≈ 3.412·β + 7.32 (°), maximum deviation 6.4°. The local slope goes from 5.6 °/turn (β ≈ 0) to 2.9 °/turn (β ≈ 26).

## 2. DC motor

### Motor datasheet (used in 2024)

| Quantity | Value |
|---|---|
| Rated voltage U | 12 V |
| No-load speed | 8,700 rpm |
| No-load current I₀ | 20 mA |
| Stall torque | 11.5 mN·m |
| Starting current | 1.26 A |
| Armature resistance R | 9.5 Ω |
| Speed constant Kv | 953 rpm/V, hence **Ke = 60 / (2π·953) = 0.01002 V·s/rad** |
| Torque constant Kt | **9.62 mN·m/A = 0.00962 N·m/A** |
| Armature inductance L | 0.82 mH |

### Values added in 2026 (assumptions)

| Quantity | Value | Origin |
|---|---|---|
| Inertia J (rotor only) | **1.0·10⁻⁶ kg·m²**, **ASSUMED** | not on the datasheet; order of magnitude for a small motor |
| Viscous friction f | 1.63·10⁻⁷ N·m·s/rad | fitted to give I₀ = 20 mA in steady state |
| Load torque Cr | 0 | no-load test |

### Equations
- `U = R·i + L·di/dt + e`, with `e = Ke·Ω`
- `J·dΩ/dt = Kt·i − f·Ω − Cr`
- Electrical time constant: `τe = L/R ≈ 86 µs`
- Mechanical time constant: `τm = J·R / (Ke·Kt + f·R) ≈ 97 ms` (with the assumed J)
- No-load speed of the model: `Ω∞ = (U − R·I₀)/Ke ≈ 1,179 rad/s ≈ 11,255 rpm`, whereas the datasheet states 8,700 rpm (see the review)

### What the 2024 Simscape simulation showed (read from the screenshots)
- Voltage: constant 12 V.
- Current: about 0.63 A, almost constant over 10 s.
- Speed: straight ramp from 0 to about 8.3 rad/s in 10 s.
- This result is inconsistent with the datasheet: it should be 1.26 A at start-up, then an exponential rise in about 0.1 s.

### Bench measurements (2024 summary)
Armature resistance measured between 1.99 and 2.94 Ω, depending on the method. This is far from the 9.5 Ω on the datasheet.
