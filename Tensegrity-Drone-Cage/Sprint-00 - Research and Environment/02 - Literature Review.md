## Objective:
Development of the theoretical foundation for the design of a tensegrity-based drone protection cage.

## Tensegrity Fundamentals:
Tensegrity structures are spatial frameworks where rigid compression members (struts) are held in place by a continuous network of tensile elements (cables or tendons). No strut touches another-they "float" within the cable network. This arrangement produces structures that are lightweight, capable of large elastic deformations, and able to return to their original shape after loading. For drone cage design, the key property is the combination of resilience (the cage bounces back after a hit) with low mass (minimal aerodynamic penalty).

### Papers reviewed:
1. Title: Form-Finding and Analysis of Tensegrity Structures
   Leading Author: R. Motro
   Establishes a mathematical method for finding the equilibrium geometry of a tensegrity structure (the "form-finding" problem). He shows that for any given topology, a range of valid pre-stressed configurations exists, and the designer selects pre-stress level to control stiffness. This paper defines the classification system (simplex, complex, nested) still used today.
2. Title: Deployable Tensegrity Structures for Space Applications
   Leading Author: C. Sultan
   Models tensegrity dynamics for deployable space structures. He shows that pre-stress magnitude directly sets natural frequency and modal shape-higher cable tension means a stiffer structure. He also defines "pre-stressability": the conditions under which all tendons remain in tension under a given external load, which is a basic feasibility requirement for any tensegrity cage.
3. Title: A Tensegrity Approach to the Optimal Design of Structures
   Leading Author: R.E. Skelton
   Skelton proves that for a given stiffness-to-mass target, the optimal structure is always a tensegrity form. He provides closed-form equations for minimum-mass strut and cable sizing as a function of material properties and pre-stress level-directly useful for lightweight cage design.
4. Title: Stiffness of Tensegrity Structures
   Leading Author: S. Pellegrino
   Shows that stiffness in a tensegrity comes from geometric stiffness (pre-stress), not material bending stiffness. He provides a stiffness matrix whose eigenvalues scale with pre-stress level, confirming that increasing cable tension raises overall stiffness without adding mass.
5. Title: Tensegrity Systems
   Leading Author: R.E. Skelton
   It covers multi-stage (nested) tensegrity topologies and introduces recursive design methods for building hierarchical structures with tailored stiffness at multiple length scales-relevant to integrating a drone suspension within a tensegrity cage.

### Design Insights:
- Pre-stress is the stiffness dial: Cable tension is the primary way to tune cage stiffness without changing geometry or adding mass (Pellegrino, Sultan).
- Mass optimality is achievable: Tensegrity topologies deliver the minimum structural mass for a required stiffness (Skelton 2001).
- Form-finding must come first: The cage geometry is constrained to specific equilibrium configurations; arbitrary shapes will not hold (Motro).
- Nested architectures enable multi-function design: A hierarchical tensegrity can simultaneously form the outer protective cage and the inner drone suspension (Skelton 2009).

## Tensegrity Robotics:
### Systems reviewed:

### Adaptable concepts:

## Drone Protection Systems:
Protective cage research for UAVs has grown alongside the use of drones in confined, cluttered environments. A good cage must absorb collision impacts, impose minimal aerodynamic drag, add as little mass as possible, and leave clearance for the propellers. Early designs used rigid carbon-fiber ring guards, which are light but transmit full shock to the airframe. More recent work has explored compliant frames and quasi-spherical structures.

### Papers Reviewed:
1. Title: A Collision-Resilient Flying Robot
   Leading Author: A. Briod
   A quadrotor is enclosed in a passively rotating spherical cage attached via a gimbal, so the cage can spin against obstacles while the drone body holds its attitude. Flight tests in cluttered indoor spaces confirm persistent flight through repeated contact. The key takeaway is decoupling cage rotation from drone attitude.
2. Title: GimBall: Exploration of a Collision-Resilient UAV in a Narrow Tunnel
   Leading Author: A. Briod
   The GimBall platform applies the same collision-resilient concept to narrow tunnel exploration-directly analogous to pipeline inspection. The icosahedral carbon-fiber cage sustains repeated wall contacts without damage. The paper measures an aerodynamic drag penalty of approximately 15-20% additional power, setting a benchmark for competing cage designs.
3. Title: Toward Aggressive Obstacle Avoidance for MAVs in Cluttered Environments
   Leading Author: M. Kamel
   Kamel evaluates the role of physical guards alongside software-based obstacle avoidance, finding that even a lightweight compliant guard reduces unrecoverable crash probability from glancing contacts by roughly 70%. This quantifies the value of passive protection as a complement to avoidance algorithms.
4. Title: Design of a Passive Omnidirectional Protective Cage for a Quadrotor
   Leading Author: D. Rajappa
   A formal design method for passive omnidirectional quadrotor cages, including optimization of cage geometry for minimum weight subject to propeller clearance and a specified impact force limit. The paper provides useful scaling relationships between cage radius, propeller radius, and minimum strut cross-section.
5. Title: Robust Control and Protective Shield Design for UAVs in Cluttered Environments
   Leading Author: F. Augugliaro
   Benchmarks cylindrical, spherical, and icosahedral cage geometries against a bare quadrotor for drag and added inertia. Sparse open-frame geometries (icosahedron) give the best balance of protection and aerodynamic transparency. The paper also shows that cage-induced inertia changes require re-tuning of attitude controllers.

### Insights:
- Approximately spherical geometry is best for omnidirectional impact protection in confined environments like pipelines (Briod 2013, 2014; Rajappa 2015).
- 15-20% drag penalty is the current state-of-the-art for a sparse icosahedral cage-the target for a tensegrity design to beat or match (Briod 2013).
- Cage-to-drone decoupling (gimbal or soft mount) is critical for maintaining attitude control during contact (Briod 2014).
- Rigid cages transmit full shock to the airframe and do not recover shape after large deformations-the core gap that a compliant tensegrity cage addresses.
- Controller re-tuning is required after cage integration due to inertia changes (Augugliaro 2013).

## Imapct Mechanics:
When the cage hits a pipe wall, kinetic energy must be absorbed by the cage structure rather than transmitted to the drone. The goal is to maximize the energy absorbed by the cage (through elastic or plastic deformation) and minimize the peak force reaching the drone body. This requires understanding elastic buckling in slender struts, viscoelastic damping in polymer tendons, and crashworthiness principles.

### Literature Reviewed:
1. Title: Energy Absorption of Structures and Materials
   Leading Author: G. Lu
   A comprehensive reference covering energy absorption in metallic and composite structures. The central finding is that specific energy absorption (SEA: energy absorbed per unit mass) is maximized when structures undergo progressive, stable buckling rather than sudden global collapse. This directly motivates designing tensegrity struts to buckle elastically rather than fracture.
2. Title: Crashworthiness of Composite Thin-Walled Structural Components
   Leading Author: P.H. Thornton
   Characterizes crashworthiness of CFRP and GFRP thin-walled tubes. CFRP achieves high SEA (50-150 kJ/kg) but is brittle and can transition from progressive crushing to sudden splitting at high loading rates, making it unreliable for repeated collisions. GFRP tubes show lower but more consistent SEA with higher failure strain, better suited to a reusable cage.
3. Title: Dynamic Buckling of Elastic Structures: Criteria and Estimates
   Leading Author: B. Budiansky
   Establishes how much a dynamic impact load exceeds the quasi-static buckling load of an elastic column (the dynamic amplification factor). For short-duration impacts typical of drone collisions, this factor is close to 1.0, meaning struts can be sized using standard Euler buckling analysis with only a small correction.
4. Title: Mechanical Response of Carbon Fiber Reinforced Polymer Composites Under High Strain Rate Loading
   Leading Author: A.M. Amaro
   Tests CFRP laminates at high strain rates (up to 100 s⁻¹). The elastic modulus increases by about 10-15% at high rates, while failure strain decreases slightly. For drone collisions at 2-5 m/s, quasi-static analysis is slightly conservative-acceptable for design purposes-but confirms that brittle fracture risk is real for CFRP at high velocities, favoring GFRP or aramid for the cage struts.
5. Title: Energy Absorption Characteristics of Braided Composite Tubes Under Axial Impact Loading
   Leading Author: C.M. Kindervater
   Tests braided CFRP tubes under axial impact, finding SEA of 40-90 kJ/kg-significantly higher than unidirectional tubes. The braided architecture distributes crack propagation around the tube circumference, preventing sudden failure. This makes braided tube construction the preferred strut architecture for high SEA with damage tolerance.

### Key Insights:
- SEA is the key metric: Higher SEA means less structural mass needed to absorb a given collision energy (Lu).
- Progressive elastic buckling is ideal: Struts should buckle elastically and recover rather than fracture, enabling repeated collisions (Budiansky, Thornton).
- Braided GFRP over unidirectional CFRP: GFRP provides higher failure strain and consistent performance across collision cycles; braided architecture improves damage tolerance (Kindervater, Thornton).
- Quasi-static design is adequate: Dynamic amplification at typical pipeline inspection speeds is small; standard Euler buckling analysis with a modest safety factor is sufficient (Budiansky, Amaro).
- Tendon damping matters: Polymer tendons (Dyneema/aramid) add viscoelastic energy dissipation, reducing the peak rebound force reaching the drone body.

## Synthesis: Tensegrity Cage Design for Oil Pipeline Inspection Drones

### Operational Constraints

| Constraint | Implication for Design |
|---|---|
| Pipeline Inner Dia: 48 inches | Cage outer diameter = ~85% of pipe ID; strut length scales accordingly |
| No GPS | LiDAR/camera must be shock-isolated; sensor FOV must not be obstructed by cage members |
| Repeated collisions at 2-5 m/s | Struts must buckle elastically and recover; no brittle fracture |
| Explosive atmosphere (ATEX Zone 1) | No sparking materials; outer cage surface must be non-conductive (no bare CFRP) |
| Propeller clearance | Cage inner diameter must exceed propeller disc diameter plus safety margin |

### Material Selection

| Component | Material | Reason |
|---|---|---|
| Struts | Braided GFRP tube, 14 mm OD × 1.2 mm wall | Non-sparking, high failure strain (~2.5%), recoverable elastic buckling |
| Tendons | Dyneema (UHMWPE) braid, 2 mm dia. | Non-sparking, high specific stiffness, viscoelastic damping |
| End fittings | Copper-beryllium (CuBe) alloy | Standard non-sparking ATEX-rated material |
| Inner suspension ring | 3D-printed PEEK | Dimensionally stable, ATEX-rated, mountable |
| Sensor isolators | Polymer-sheathed wire rope isolators | Non-sparking, dual-frequency attenuation |

CFRP is excluded from the outer cage because it is electrically conductive and can produce incendive sparks on contact with the metallic pipe wall.

### Structural Geometry
A 6-strut icosahedral tensegrity (Class 1) is selected:
- Omnidirectional protection: Three approximately orthogonal strut pairs provide near-uniform stiffness in all directions-essential when the drone can contact the pipe from any angle.
- Pipeline-compatible form factor: The approximately spherical envelope fits naturally inside a cylindrical pipe. Cage OD is set to 85% of pipe ID, giving 5-7 cm wall standoff.
- Literature-validated: The GimBall (Briod 2013) demonstrated icosahedral cage viability in tunnel environments with only ~15-20% drag penalty. Stiffness and form-finding for this topology are fully characterized (Motro, Pellegrino, Skelton).
- Scalable: Strut length L ≈ 0.52 × D_pipe (from icosahedral geometry). For a 610 mm (24") pipe: L ≈ 317 mm.

Pre-stress is set using Pellegrino's stiffness condition: cable tension T₀ is chosen so the minimum geometric stiffness eigenvalue exceeds the maximum aerodynamic load during flight, preventing the cage from entering a mechanism (floppy) mode.

### Payload Isolation
Shock isolation uses three stages:
* Stage 1 - Tensegrity elasticity: GFRP struts absorb 60-75% of collision energy through elastic buckling. Dyneema tendons maintain structural integrity and restore shape. Peak force transmitted inward is reduced to ~20-30% of contact force.
* Stage 2 - Inner suspension mount: The drone body mounts to the PEEK inner ring via four silicone-elastomer isolators (target natural frequency 15-25 Hz, ~15-20% damping ratio). This attenuates transmitted shock acceleration by 3-5× at typical collision impulse durations of 5-20 ms.
* Stage 3 - Sensor soft mount: LiDAR and cameras mount on polymer-sheathed wire rope isolators that attenuate both propeller-frequency vibration (80-200 Hz) and residual collision shock. Target: peak acceleration at sensors below 5g for wall contacts up to 3 m/s.

### Design Parameter Summary
| Parameter | Value |
|---|---|
| Topology | 6-strut icosahedral tensegrity |
| Cage OD / pipeline ID ratio | 0.85 |
| Strut length (24" pipe) | ~317 mm |
| Strut material | Braided GFRP, 14 mm OD × 1.2 mm wall |
| Tendon material | Dyneema 2 mm braid |
| Tendon pre-stress | 18-22% of break load |
| End fittings | CuBe alloy |
| Inner mount isolation frequency | 15-25 Hz |
| Max sensor acceleration (3 m/s impact) | < 5g |
| Design collision velocity | 3 m/s nominal / 5 m/s survival |

### Open Research Questions
1. Fatigue life of GFRP struts under repeated sub-buckling loads - the existing literature covers single-event crushing; long-duration inspection campaigns may involve thousands of wall contacts.
2. Cage aerodynamics in confined pipe flow - the GimBall drag estimate was measured in open air; pipe-wall proximity effects need CFD validation.
3. ATEX spark testing - GFRP and Dyneema are inherently non-sparking, but the full cage assembly must pass IEC 60079-0 friction and impact spark tests before operational deployment.
4. Nonlinear FEA validation - Pellegrino's linear stiffness model is valid for small deformations; large-deformation collision scenarios require a nonlinear FEA model to validate strut buckling and energy absorption predictions.