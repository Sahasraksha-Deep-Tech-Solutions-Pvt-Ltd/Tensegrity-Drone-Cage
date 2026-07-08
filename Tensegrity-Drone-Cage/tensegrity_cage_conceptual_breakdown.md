# Tensegrity Cage: Conceptual Breakdown for Simulation Review

## The one-sentence version

The cage is a spring made of cables and struts. It has to (1) not collapse under its own internal tension, (2) survive being hit, (3) not vibrate itself apart during flight, and (4) not fatigue out over its service life. Every equation in the document exists to check one of those four things. The five simulations are just numerical versions of those same four checks, done with more honesty about geometry and time than hand calculations allow.

---

# PART A — Foundational Physics (Plain-Language Pass)

Before the simulations make sense, you need five ideas straight. I'll give each one the physical picture, the equation, and *why it exists*.

### A1. Static equilibrium — "the structure has to balance itself"

**Physical picture:** At every joint (node), the struts pushing out and the cables pulling in must cancel exactly. If they didn't, that node would accelerate — Newton's second law again (F = dp/dt, with p=0 at rest means net F = 0).

**Equation:** `A·t = f_ext` — A is just "which members touch which nodes, and in what direction." t is the force in each member. Solve for t.

**Why it matters:** Even with *zero* external load, a tensegrity structure holds a nonzero internal force pattern (t₀) — this is the self-stress state, the thing that makes it a tensegrity rather than a floppy set of sticks and strings. You get this from the null space of A (the set of force patterns that balance themselves with no outside push).

**Key constraint to remember:** cables can only pull (t ≥ 0). If a load ever makes a cable's tension go negative, that cable goes slack and stops contributing — this is the single most common failure mode to check for in every simulation.

### A2. Stress, strain, buckling — "how a single member fails"

**Physical picture:** A cable stretches under tension. A strut, if you push on it end-to-end hard enough, doesn't crush — it snaps sideways (buckles) before the material itself is overstressed. This is a geometric instability, not a material failure.

**Equations:**
- σ = T/A (stress) — force spread over area
- P_cr = π²EI/(KL)² (Euler buckling) — the compressive load at which a strut suddenly bows sideways

**Why it matters:** Struts almost always fail by buckling *before* they fail by crushing, because they're long and thin (that's the whole point of tensegrity — light struts, not stubby ones). This is why Simulation 1 exists as its own dedicated check, separate from stress checks.

### A3. Stiffness = elastic stiffness + geometric (prestress) stiffness

**Physical picture:** This is the "aha" of tensegrity. A network of cables and struts with *no tension in them* is floppy — you can wiggle it with almost no force. Pull the cables tight (prestress), and suddenly the whole thing becomes rigid, even though no member's material stiffness changed. The tension itself is creating stiffness.

**Equation:** `K_T = K_E + K_G`, where K_G comes directly from how much tension each cable is carrying.

**Why it matters:** Stability isn't a property of geometry alone — it's a property of geometry *plus how hard you're pulling the cables*. Too little prestress → the structure has "mechanisms" (directions it can move for free) → it collapses under a small nudge. This is why every later simulation cares about getting t₀ right first.

### A4. Impact mechanics — "where does the kinetic energy go"

**Physical picture:** The drone hits the pipe wall carrying kinetic energy (½mv²). Some bounces back (rebound), the rest has to be soaked up somewhere. In a well-designed cage, it's soaked up as elastic strain energy in the members (like a spring compressing), not as heat or permanent damage.

**Equations:**
- e = v_rebound/v_approach (how "bouncy" the collision is, 0 = totally absorbed, 1 = perfectly elastic)
- E_abs = KE × (1 − e²) — the energy the cage structure must store
- F_peak, Δt, δ_max — solved together iteratively because cage stiffness, contact time, and peak force all depend on each other (stiffer cage → shorter contact time → higher peak force, but less deflection)

**Why it matters:** This tells you three design numbers before you ever run software: how much energy your members need to be able to store (sizes the whole structure), how big a punch gets transmitted to the drone electronics (a_peak), and how much the cage needs to be allowed to squish (δ_max, which sets your clearance requirement to the rotors).

### A5. Modal analysis — "does the structure have a favorite way to wobble"

**Physical picture:** Any elastic structure has natural frequencies it "likes" to vibrate at, and specific shapes (mode shapes) it takes on when it does. If something forces it at exactly that frequency (like spinning rotors), the vibration amplitude blows up — this is resonance.

**Equation:** `(K_T − ω²M)φ = 0` — solve for the frequencies ω and shapes φ that let the structure vibrate with no external force (an eigenvalue problem).

**Why it matters two ways:**
1. During flight, rotor RPM must never line up with a cage natural frequency, or the cage will shake itself apart against the spinning blades.
2. During impact, the response is dominated by whichever mode has the biggest "participation" — this tells you if your simple spring-mass (SDOF) hand model was even a valid simplification.

---

# PART B — The Five Simulations

Each one follows the format you asked for. Read them in order — that order is not arbitrary, each sim's validity depends on the one before it being correct.

---

## Simulation 1 — Eigenvalue Buckling Analysis

**Physics in simple terms + equations**
This finds the exact load at which a strut (or the whole cage) suddenly buckles sideways, using the real geometry instead of the idealized pin-pin column formula. Governing check: `λ₁ ≥ SF_buckling = 3.0`, where λ₁ is a multiplier on your design load — "how many times the design load could this actually take before buckling."

**Purpose**
Validate the hand-calculated Euler buckling load (P_cr = π²EI/(KL)²), and catch anything the hand calc structurally *can't* catch: a global cage-level buckling mode instead of a single-strut mode.

**Reasoning**
There's no point running anything more expensive (dynamics, modal, fatigue) on a structure whose struts might buckle under a static load — everything downstream would be invalid. Buckling is also the "cheapest to check first" failure mode computationally (linear, static).

**How and what to set up**
- Beam elements for struts (need bending behavior — trusses can't buckle in simulation)
- Truss/cable (tension-only) elements for cables, with initial strain applied to represent prestress
- Fix the drone-attachment nodes (or symmetric boundary conditions)
- Apply the design compressive load in the governing direction

**Possible outcomes**
- λ₁ ≥ 3.0, mode shape is a clean local strut buckle → pass
- λ₁ ≥ 3.0, but mode shape shows the *whole cage* deforming, not one strut → structurally different problem, hand calc missed it entirely
- λ₁ < 3.0 → fail

**Derivations from those outcomes**
- If λ₁ comes back *lower* than the hand calc predicted, something in the model is wrong (the cable network should be adding lateral restraint the hand calc conservatively ignored, so simulation should read higher, not lower) — investigate before trusting anything else.
- If it fails, increase strut second moment of area I (bigger tube diameter/wall thickness) and rerun — nothing else in the program runs until this passes.

---

## Simulation 2 — Static Nonlinear Analysis (Prestress + Impact Load)

**Physics in simple terms + equations**
As the cage deforms under load, its geometry changes — and because stiffness in tensegrity comes from geometry (K_G, from Part A3), the stiffness itself changes as it deforms. This is "geometric nonlinearity": the cage gets progressively stiffer as it's pushed further (like stretching a trampoline — it resists more the further you push). A linear analysis assumes stiffness stays constant and misses this.

**Purpose**
Check three things at once under the actual design load: (1) do any cables go slack (force < 0), (2) do any struts exceed their buckling allowable, (3) does the structure store enough strain energy (U_total ≥ 2.0 × E_abs) within an acceptable deflection.

**Reasoning**
This is the direct simulation version of the equilibrium matrix hand calc (A2·t = f_ext) — except done with the real, changing geometry instead of one fixed snapshot. It's static (no time, no mass, no dynamics) but geometrically honest, which is the right amount of complexity before you pay for a full dynamic run.

**How and what to set up**
- Large-deformation/geometric nonlinearity turned ON (NLGEOM in Abaqus terms)
- Two-step process: apply prestress first, let it converge to equilibrium → then apply the impact load
- Cables flagged tension-only, so the model naturally lets them go slack if that's what physics wants
- Three separate load cases: horizontal impact, vertical drop, 45° oblique impact

**Possible outcomes**
- All cables stay positive-tension, struts under allowable, deflection within ±30% of hand calc, energy requirement met → pass
- A cable goes slack under one load case → your assumed t₀ (prestress) was too low
- Deflection is much larger than hand calc predicted → clearance to rotors may be violated even if nothing "fails" structurally

**Derivations from those outcomes**
- Slack cable → increase t₀, rerun Simulation 2 *before* touching Simulation 3, because modal frequencies depend on t₀ being correct.
- If the force-deflection curve is strongly nonlinear (not a straight line), your hand-calc's single linear k_cage was an oversimplification — re-derive k_cage from the actual curve and redo the impact-mechanics iteration (Part A4) with it.

---

## Simulation 3 — Linear Eigenvalue (Modal) Analysis

**Physics in simple terms + equations**
Solves `(K_T − ω²M)φ = 0` to get every natural frequency and shape the cage can vibrate in. Because K_T depends on prestress (K_G), this simulation is only meaningful if the prestress state from Simulation 2 is already correct.

**Purpose**
(1) Make sure no cage natural frequency lines up with rotor spin harmonics (1×, 2×, 3×, 4× RPM) within ±20%, which would cause resonant vibration during flight. (2) Extract the "dominant mode" properties (m_eff, k_eff) that get plugged into the simplified SDOF impact model from Part A4.

**Reasoning**
This runs third, not first, because it depends on the correct prestress from Sim 2. If t₀ was wrong when this runs, every frequency here is wrong too — prestress physically stiffens the structure through K_G, so under-tensioning gives artificially low (incorrect) frequencies.

**How and what to set up**
- Full mass distribution: strut mass along beams, cable mass along truss elements, connector mass lumped at nodes, drone mass lumped/rigid-body at the center
- Prestress applied as an initial condition before frequency extraction
- Request ≥20 modes to cover everything below 500 Hz

**Possible outcomes**
- No natural frequency within 20% of any rotor harmonic → pass, and you also now have a validated dominant mode to check your SDOF impact assumption against
- A frequency conflict exists at some point in the RPM range → resonance risk during flight
- Two modes have similar participation factors (rather than one clearly dominant) → your SDOF simplification from the hand calc undersells the real response

**Derivations from those outcomes**
- Frequency conflict → shift frequencies by adjusting prestress (changes K_G) or add local mass to pull a specific mode down; then you must rerun *both* Sim 2 and Sim 3 together, since changing t₀ changes both.
- Multiple competing modes → the impact response can't be captured by a single spring-mass model; you'd need a 2-DOF (or full modal superposition) model instead of the simple hand-calc SDOF.

---

## Simulation 4 — Explicit Dynamic Impact Simulation

**Physics in simple terms + equations**
This is the real thing: the drone-plus-cage is given an actual velocity and released into a rigid wall, and the equations of motion (M·ü + C·u̇ + K_T·u = f(t)) are integrated forward in tiny time steps (microseconds), with no assumptions about pulse shape, contact duration, or linearity. Everything upstream — F_peak, Δt, δ_max, e — was an *assumption or approximation*; this is where those assumptions get tested against physics with no shortcuts.

**Purpose**
Directly validate the entire impact-mechanics hand-calc chain: actual peak contact force, actual peak deceleration transmitted to the drone, actual max deformation, actual coefficient of restitution, and whether any member fails mid-impact (something static analysis literally cannot show, since it has no concept of "during").

**Reasoning**
This is the most expensive and most trustworthy simulation in the whole program, which is why it runs fourth — after buckling, static, and modal have already been de-risked. It captures dynamic amplification: real impacts transmit *higher* peak forces than a quasi-static analysis suggests, because inertia and stress waves through the structure matter.

**How and what to set up**
- Same cage model as Sims 1–3, plus a rigid cylindrical wall (1219 mm internal diameter)
- Contact defined between cage outer nodes and the wall (penalty or node-to-surface formulation), friction coefficient 0.3
- Drone modeled as a rigid body with a real moment of inertia (not a point mass) attached to the cage
- Initial velocity assigned to the whole system (4 m/s horizontal case; separately, v_drop for the drop case)
- Run long enough (0.2 s) to capture full contact and rebound

**Possible outcomes**
- Peak force, peak deceleration, max deflection all within the design margins, e comes out between 0.60–0.80 → pass, and the whole hand-calc chain is validated
- Peak forces come out 10–30% higher than Simulation 2's static values → expected (dynamic amplification), not automatically a failure
- e differs from the assumed 0.70 by more than 0.10 → the original energy-partition assumption was off
- Energy balance check fails (KE_final ≠ e² × KE_initial) → there's a modeling error somewhere, not a real physics result

**Derivations from those outcomes**
- If peak forces exceed what members were sized for → go back to member sizing with the new (higher, dynamically accurate) force values, resize, then rerun Sims 1, 2, and 4 again.
- If e is off by >0.10 from 0.70 → update e in the Part A4 hand calculations, rerun that iteration, see if F_design changes, and if it does, cascade the resize/rerun again.

---

## Simulation 5 — Fatigue and Repeated Impact Assessment

**Physics in simple terms + equations**
Members don't just need to survive one big impact — over the drone's service life they'll experience thousands of smaller impacts and stress cycles. Even stresses well below the ultimate strength can eventually cause failure if repeated enough times (fatigue). The stress *range* on each cycle (Δσ = (t_max−t_min)/A) matters more than the peak stress alone, and it's compared against an S-N curve (a plot of allowable stress amplitude vs. cycles to failure) to get a predicted fatigue life N_f.

**Purpose**
Confirm cable terminations (the highest-stress-concentration points in the whole structure) will survive 20,000 service cycles with a 4× safety factor on life (N_f ≥ 80,000 cycles).

**Reasoning**
This runs last and is (for a first design pass) a *calculation*, not a new simulation, because it reuses stress results already produced by Simulation 2 — there's no reason to run new dynamics just to compute a fatigue life from data you already have. It's only escalated to repeated-impact simulation if the calculation shows marginal (borderline) life.

**How and what to set up**
- Pull t_min (=t₀, the resting prestress) and t_max (t₀+Δt at peak impact) for each cable from Simulation 2's results
- Compute stress range Δσ and mean stress σ_mean per cable
- Apply the Goodman mean-stress correction to get an equivalent fully-reversed stress amplitude
- Look up N_f from the material's S-N curve (Dyneema SK75 termination data)

**Possible outcomes**
- All cables show N_f ≥ 80,000 cycles → pass
- One or more cables fall short → fatigue-limited design, even though the cable would survive the single design impact fine

**Derivations from those outcomes**
- Short life → increase cable diameter (directly reduces stress range), improve the termination geometry (swaged vs. clamped fittings reduce the stress concentration factor K_t), or reduce prestress level to cut mean stress — but if you reduce prestress, you must re-verify (back in Simulation 2) that cables still don't go slack under impact. This is a genuine trade-off, not a free fix.

---

# PART C — The Big Picture (why the order matters)

Think of it as a dependency chain, not five independent checks:

1. **Sim 1** answers: *can the struts even hold up static load without buckling?* If no, nothing else is worth running.
2. **Sim 2** answers: *given the real (nonlinear) geometry, do cables stay taut, do struts stay under their buckling limit, and is enough energy absorbed?* This also produces the correct prestress t₀ that Sim 3 depends on.
3. **Sim 3** answers: *will this cage resonate with its own rotors during normal flight, and which vibration mode actually dominates the impact response?*
4. **Sim 4** answers: *what actually happens, physically, in real time, when it hits the wall* — the ground truth that validates or invalidates everything assumed in Parts A2–A4.
5. **Sim 5** answers: *will it survive not just one impact, but thousands of them over its service life?*

If you can explain to your professor **why each simulation exists only because the previous one both validates something and produces an input the next one needs** (prestress from Sim 2 → Sim 3; forces from Sim 2 → Sim 5; dynamic forces from Sim 4 → possible resize → rerun Sims 1/2), that's the conceptual thread that shows you understand the *program*, not just the individual equations.
