# Motor & Actuator Specifications

Consolidated specifications for the two MAD Components gearmotors used on the Humanoid
Lite legs. Every value below is tagged by **source**, so it is clear which numbers come
from the manufacturer, which come from external characterization, and which we measured
ourselves on the bench.

Each joint is a **motor + 15:1 reduction gearbox + Recoil ESC** assembly. All torques,
inertias, and friction values are given at the **output shaft** (post-gearbox) unless
noted, because that is the frame the controller and the robot operate in.

### Source legend
| Tag | Meaning |
|---|---|
| **Factory** | MAD Components datasheet (madcomponents.co) — manufacturer-published |
| **Firmware** | value stored in / measured by the Recoil ESC firmware (used live in the control loop) |
| **Berkeley** | Berkeley Humanoid Lite motor characterization (same Recoil firmware lineage) — externally measured |
| **Bench (ours)** | our own bench system-identification (see [How we measured](#how-we-measured)) |
| **Derived** | computed from the values above |

---

## Quick reference

| | **MAD M6C12 (150 KV)** | **MAD 5010 (200 KV)** |
|---|---|---|
| Robot joints | hip roll / yaw / pitch, knee | ankle pitch, ankle roll |
| Per leg | 4× | 2× |
| Gear ratio | 15:1 | 15:1 |
| Motor torque constant Kt | **0.08958 N·m/A** (Firmware) | **0.06588 N·m/A** (Firmware) |
| Output torque constant (Kt×gear) | **1.344 N·m/A** (Derived) | **0.988 N·m/A** (Derived) |
| Phase resistance | 0.1886 Ω (Berkeley) | 0.176 Ω (Factory) |
| Phase inductance | 0.0325 mH (Berkeley) | *unpublished* |
| Pole pairs | **14** (Firmware) | **14** (Firmware) |
| Max output torque @ 20 A | ~26.9 N·m (Derived) | ~19.8 N·m (Derived) |
| Bare motor mass | 260 g (Factory) | 165 g (Factory) |
| **Assembled joint mass** (motor+gearbox+ESC) | **680 g** (Bench, ours) | **425 g** (Bench, ours) |
| Verified firmware gains (kp / kd / ki) | **45 / 1.5 / 0** (Bench, ours) | **45 / 1.5 / 0** (Bench, ours) |

---

## MAD M6C12 — 150 KV  (hip roll / yaw / pitch, knee)

### Electrical & nameplate
| Parameter | Value | Source | Notes |
|---|---|---|---|
| KV | 150 rpm/V | Factory | |
| Pole pairs | **14** | Firmware | ESC runs 14 and commutates cleanly (confirmed post-reflash); datasheet slot/pole marking was ambiguous, hardware confirms 14. |
| Torque constant **Kt** | **0.08958 N·m/A** | Firmware | The value the ESC uses live. Berkeley char-test measured **0.0919 N·m/A** (+2.6%); we keep the firmware value and note the delta. |
| Phase resistance **R** | **0.1886 Ω** | Berkeley | Measured on the same motor family. |
| Phase inductance **L** | **0.0325 mH** | Berkeley | |
| No-load current **I₀** | *unpublished* ("TBA") | Factory | MAD does not publish it; superseded by our measured friction below. |
| Current limit (config) | 20 A | Firmware | |
| Bare motor mass | 260 g | Factory | |

### Mechanical — the assembled gearboxed actuator (our bench system-ID)
| Parameter | Value | Source | Notes |
|---|---|---|---|
| Rotor inertia (motor side) | 9.942×10⁻⁵ kg·m² | Berkeley | 68 mm / 86 g rotor, cylindrical-shell approximation. |
| Reflected rotor inertia (output) | 0.0224 kg·m² | Derived | rotor × gear² (15²). |
| **Effective output inertia** | **0.025 – 0.0274 kg·m²** | Bench (ours) | Assembled actuator, free shaft. Two independent fits (0.0274 free-motor, 0.025 geared). |
| **Coulomb friction** | **0.30 – 0.43 N·m** | Bench (ours) | ~0.30 free-motor / ~0.43 assembled gearbox — the gearbox adds ~40% friction. |
| Static / breakaway friction | ~0.43 N·m | Bench (ours) | Stiction dead-zone at motion onset. |
| Viscous damping | 0.023 – 0.137 N·m·s/rad | Bench (ours) | Higher with the gearbox attached. |
| Command→response latency | **7.2 ms** | Bench (ours) | |
| **Assembled joint mass** | **680 g** | Bench (ours) | motor + 15:1 gearbox + ESC. |

### Derived control constants
| Parameter | Value | Source |
|---|---|---|
| Output torque constant | 0.08958 × 15 = **1.344 N·m/A** | Derived |
| Max output torque @ 20 A current limit | 20 × 1.344 = **26.9 N·m** | Derived |

### Verified firmware gains (real-motor tuned)
**position_kp = 45, velocity_kp (Kd) = 1.5, position_ki = 0** — bench-verified on the real
gearboxed motor: rise 57 ms, settle 557 ms, overshoot 1.3%. A faster **kp 60** option
(settle 89 ms, 0% overshoot) is available for snappier hip/knee tracking.

---

## MAD 5010 — 200 KV  (ankle pitch, ankle roll)

### Electrical & nameplate
| Parameter | Value | Source | Notes |
|---|---|---|---|
| KV | 200 rpm/V | Factory | |
| Pole pairs | **14** | Firmware | ESC runs 14 and commutates cleanly; datasheet (24N28P) agrees. |
| Torque constant **Kt** | **0.06588 N·m/A** | Firmware | The value the ESC uses live; no independent char-test for this variant. |
| Phase resistance **R** | **0.176 Ω** | Factory | Datasheet value. |
| Phase inductance **L** | *unpublished* | Factory | Not published for the 200 KV variant. |
| No-load current **I₀** | **0.5 A @ 16 V** | Factory | |
| Current limit (config) | 20 A | Firmware | |
| Bare motor mass | 165 g | Factory | |

### Mechanical — the assembled gearboxed actuator (our bench system-ID)
| Parameter | Value | Source | Notes |
|---|---|---|---|
| Rotor inertia (motor side) | ~3.3×10⁻⁵ kg·m² (estimate) | Berkeley | Scaled from the 5010 110 KV char; our bench suggests ~5×10⁻⁵ (higher). |
| Reflected rotor inertia (output) | ~0.0074 kg·m² (estimate) | Derived | rotor × gear² (15²). |
| **Effective output inertia** | **0.012 – 0.014 kg·m²** | Bench (ours) | Light motor; ~40% spread because it must be driven gently (velocity-capped) to avoid encoder over-speed, so steps are partly rate-limited. |
| **Coulomb friction** | **0.22 – 0.29 N·m** | Bench (ours) | ~0.25 free-motor / ~0.29 assembled gearbox — the gearbox adds ~15% friction. |
| Static / breakaway friction | ~0.25 N·m | Bench (ours) | Stiction dead-zone at motion onset. |
| Viscous damping | 0.005 – 0.071 N·m·s/rad | Bench (ours) | Higher with the gearbox attached. |
| Command→response latency | **12 ms** | Bench (ours) | |
| **Assembled joint mass** | **425 g** | Bench (ours) | motor + 15:1 gearbox + ESC. |

### Derived control constants
| Parameter | Value | Source |
|---|---|---|
| Output torque constant | 0.06588 × 15 = **0.988 N·m/A** | Derived |
| Max output torque @ 20 A current limit | 20 × 0.988 = **19.8 N·m** | Derived |

### Verified firmware gains (real-motor tuned)
**position_kp = 45, velocity_kp (Kd) = 1.5, position_ki = 0** — bench-verified on the real
gearboxed motor: rise 65 ms, settle 134 ms, 0% overshoot. (The light 200 KV over-speeds
above kp ≈ 45, so it is capped lower than the heavier M6C12 can go.)

---

## Notes on factory vs. measured

- **Kt is not KV-derived.** We use the **firmware-measured** Kt (0.08958 / 0.06588 N·m/A),
  not a value back-calculated from KV. Berkeley's independent char-test on the M6C12 gave
  0.0919 N·m/A (+2.6%) — close, and it bounds the uncertainty.
- **Friction and latency are entirely our measurements** — MAD publishes no friction data
  (I₀ is "TBA" for the M6C12), and these dominate the real actuator's low-speed behavior
  (the stiction dead-zone, the sluggish fine-positioning). They are the single biggest gap
  between an idealized datasheet motor and the real gearboxed joint.
- **The gearbox mostly adds friction, not inertia.** Output inertia is dominated by the
  reflected rotor (rotor × gear²); attaching the 15:1 gearbox raises Coulomb friction
  (~+40% on the M6C12, ~+15% on the 5010) but leaves effective inertia ~unchanged.
- **The 5010 rotor inertia is still an estimate** (scaled from the 110 KV variant); its
  effective output inertia is bench-measured but with ~40% spread — flagged for a cleaner
  re-measure.

---

## How we measured

All measurements were taken on a bench: one motor + gearbox + Recoil ESC (STM32G431),
output shaft **free** (no load), talking to the Humanoid-Studio C++ CAN daemon over UDP.
The ESC runs a 2 kHz position PID feeding a 10 kHz FOC current loop; the host commands
position targets and logs the 100 Hz position/velocity telemetry the daemon streams.
Nothing is ever written to flash — gains and limits are RAM-only and restored on exit.

**1. System identification (the plant: inertia, friction, latency).**
We drive two kinds of excitation with known firmware gains and fit the motor model to the
recorded response:
- **Constant-velocity friction ramps** at several low speeds, both directions, logging the
  steady-state quadrature current `i_q`. Friction torque = `i_q × Kt × gear`; a linear fit
  of friction vs. speed gives **Coulomb** (intercept) and **viscous** (slope).
- **Position-step battery** (various amplitudes/directions). The **rise & settling** identify
  effective **inertia** and **latency**; the **steady-state offset** at ki = 0 reveals the
  **static/breakaway (stiction)** torque (F_s ≈ kp × steady-state error).

Fitting minimizes the predicted-vs-measured trajectory error (one-step + free-run rollout
RMS). Typical fit quality: a few to ~11 mrad over the step battery.

**2. Predictive model validation.**
The fitted single-joint model is cross-checked in a higher-fidelity PhysX (Isaac Lab)
rigid-body sim: for the same gains and plant, numpy and PhysX agree to **< 0.1 mrad**,
confirming the model is engine-independent.

**3. Gain verification (on the real motor).**
Firmware gains are then swept **on the actual hardware** — a grid of (kp, kd, ki) run on the
motor, each scored by real step-response metrics (rise, settle, overshoot, steady-state
error, hunting). This is done on hardware, not in sim, because a smooth model has no sensor
noise / velocity limit / current-loop bandwidth and over-rewards aggressive gains; the real
motor rejects them (over-speed, noise-driven ringing). The verified gains above are the
hardware winners.

**Electrical values** (phase R/L, rotor inertia, char-test Kt) come from the Berkeley
Humanoid Lite motor-characterization on the same motor family; **datasheet values** (KV,
I₀, mass, 5010 phase R) are from madcomponents.co; **pole pairs** are the firmware value,
confirmed by clean commutation. **Assembled joint masses** were weighed directly.

---

*Measured and compiled from the humanoid-tuner bench characterization
([github.com/topolski852/humanoid-tuner](https://github.com/topolski852/humanoid-tuner)).
Tooling: `bench/characterize.py`, `bench/build_motor_model.py`, `bench/sweep_gains.py`;
model in `sim/motor_model.py`; per-motor specs in `sim/isaac/motor.py`.*
