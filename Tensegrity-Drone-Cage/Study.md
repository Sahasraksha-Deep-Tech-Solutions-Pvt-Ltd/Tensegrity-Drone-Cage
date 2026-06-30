# Tensegrity Cage Design for Pipeline Inspection Quadcopter
---
# SECTION 1: MISSION REQUIREMENTS DEFINITION
---
## 1.1 Why a Tensegrity Cage for an Inspection Drone
A standard quadcopter operating inside a pipeline is operating in one of the most hostile environments possible for a flying vehicle. The pipe interior is a confined cylindrical space. The drone must fly close to walls to capture useful imagery. At 4 feet (approximately 1219 mm) internal diameter, and with your drone spanning 450 mm diagonally, you have roughly 385 mm of clearance on each side if the drone is perfectly centered. In practice, it never is. Turbulence from the rotor wash reflecting off curved walls, sensor latency, GPS denial (GPS does not work underground or inside metal pipes), and limited pilot situational awareness all conspire to cause contact with walls.

When contact happens, the rotor blades are the most vulnerable component on the drone. A single blade strike against a pipe wall at even 1 m/s shatters the blade, unbalances the rotor, causes a violent yaw moment, and crashes the drone. Without protection, one contact event ends the mission and likely destroys the drone.

A rigid cage solves the blade protection problem but introduces its own problems. A rigid cage of sufficient strength to survive repeated impacts is heavy. It also transmits impact forces directly into the drone body as a sharp impulse, which can damage electronics, dislodge battery connectors, crack the main frame, or destabilize the flight controller. Rigid cages also tend to trap the drone against a wall after contact, because the cage edge catches rather than bouncing.

A tensegrity cage solves these problems through a fundamentally different structural philosophy. Instead of rigidly resisting impact force, a tensegrity structure elastically deforms, absorbs energy through elastic strain energy stored in cables and rods, and then recovers its original geometry. The impact is softened. The drone sees a lower peak force. The structure self-restores without permanent deformation. And because tensegrity structures are inherently lightweight due to their efficient load path topology, you can protect the drone without violating your 300 g mass budget.

Additionally, tensegrity cages have large open areas between members. This preserves rotor downwash efficiency, allows cameras and sensors unobstructed lines of sight, and reduces aerodynamic drag compared to a solid or mesh cage.
---
## 1.2 Typical Operational Environment
Your environment is the interior of a 4-foot diameter pipeline. You must think about this environment in engineering terms.

The pipe is likely steel. The wall is hard, smooth, and curved. Curvature matters because a flat wall presents a planar contact surface during a glancing collision, but a curved wall presents a changing contact angle. The contact area is also small because two curved surfaces meeting at an angle produce a nearly point contact initially.

Inside an active or recently active pipeline, you may have residue coatings on the walls. These change the coefficient of friction and the surface hardness locally. In a gas pipeline, the atmosphere may be flammable, which rules out spark-generating failures. You must be aware of this even if structural design does not change because it affects material selection.

The temperature inside a pipeline varies. Buried pipelines maintain near-ground temperature year-round, roughly 15 to 25 degrees Celsius in most regions. Above-ground pipes in desert or Arctic environments span a much wider range. For this project you can initially assume ambient temperature near 20 degrees Celsius, but you must note this assumption explicitly.

Humidity inside a pipeline can be high, particularly for water or crude oil lines. Moisture affects material properties, particularly for composite materials and cable systems.

Lighting is essentially zero. The drone carries its own illumination. This affects camera placement but not structural design.

The pipe presents obstacles. Welds create raised circumferential rings every few meters. Branch connections, valves, and flanges create protrusions. Your cage must be able to contact these features without catastrophic failure.
---
## 1.3 Expected Collision Scenarios
As an engineer, you need to translate the vague concept of "collision" into specific, quantifiable events that you can load-test your structure against. Each scenario becomes a load case in Section 6. Here I describe them qualitatively so you understand the physical situation first.

**Scenario A: Wall Grazing**
The drone drifts sideways toward the pipe wall while flying forward. One side of the cage contacts the curved wall at a shallow angle. The contact is brief, the drone deflects away. This is the most common scenario and the lowest energy event. The cage must deflect, rebound, and leave the drone's flight path essentially unchanged.

**Scenario B: Straight Wall Strike**
The drone is flying perpendicular to the pipe wall and strikes it directly. The entire cage face contacts the wall simultaneously. This is higher energy than a graze but less likely in normal operation. It may occur during uncontrolled descent or sensor-induced overcorrection.

**Scenario C: Vertical Drop**
The drone loses power and falls. Inside a pipe, it will fall toward the pipe floor, which is curved. The bottom of the cage strikes first. At 300 g mass allowance and the total system mass of 2 to 2.5 kg, the drop scenario drives your energy absorption requirement if drop height is significant.

**Scenario D: Oblique Corner Strike**
The drone strikes a weld ring or pipe protrusion at an angle. A small area of the cage contacts a hard, sharp-edged feature. This is the most severe local stress scenario because the contact area is small, which concentrates stress.

**Scenario E: Repeated Low-Energy Contacts**
A pilot manually keeps the drone pressed lightly against the wall while inspecting a section. The cage experiences dozens of low-energy contacts per minute for an extended time. This is a fatigue scenario, not a strength scenario.

**Scenario F: Transportation**
The drone in its cage is transported to the site in a vehicle. It may be placed in a case that is dropped or subjected to vibration. The cage must protect the drone during handling.
---
## 1.4 Design Objectives
Design objectives are measurable targets derived from mission requirements. They are not vague goals. An objective without a number is not an engineering objective; it is a wish.

**Primary Objective:** Prevent rotor blade contact with any pipe surface or obstacle under all expected collision scenarios.

**Secondary Objective:** Keep peak impact force transmitted to the drone body below a value that would cause structural or electronic damage. You will derive this value from the drone body's tolerance, which requires measuring or estimating the drone's structural stiffness.

**Tertiary Objective:** Keep total cage mass at or below 300 g, including all fasteners, attachment hardware, and surface treatment.

**Quaternary Objective:** Maintain open area ratio above a minimum threshold for aerodynamic efficiency. I will define this more precisely in Section 3.

**Quinary Objective:** Maintain structural integrity through at least a defined number of repeated impacts before requiring inspection or replacement.
---
## 1.5 Performance Metrics
These are the specific quantities you will calculate and verify.

**Cage Clearance Margin:** The minimum distance between the outermost rotor arc and the inner face of any cage member. This must be positive under maximum elastic deformation. Your rotor diameter is 9.4 inches (238.76 mm). The motor-to-motor diagonal is 450 mm. The motors are at the tips of the diagonal, so the rotor tip-to-tip dimension in the diagonal direction is 450 + 238.76 = 688.76 mm, treating the motor as a point for now. You need your cage inner clearance to exceed this plus a safety margin.

**Peak Transmitted Force:** Measured in Newtons. Must be below the damage threshold of the drone body.

**Energy Absorption Capacity:** Measured in Joules. Must exceed the kinetic energy of the worst-case collision scenario with a safety factor applied.

**Elastic Recovery:** The cage must return to its original geometry after impact. Quantified as residual deformation after unloading, which should be essentially zero for all impacts within the design envelope.

**Mass:** Self-explanatory. 300 g hard limit.

**Natural Frequency:** The cage has its own vibration modes. These must not coincide with the rotor frequency harmonics to avoid resonance amplification during normal flight.
---
# SECTION 2: FUNDAMENTALS OF TENSEGRITY STRUCTURES
---
## 2.1 What Tensegrity Is, From First Principles
The word tensegrity is a portmanteau of tensional integrity. It was developed by Buckminster Fuller and the sculptor Kenneth Snelson in the mid-twentieth century. The engineering formalization was largely the work of researchers like René Motro and Skelton in the late twentieth century.

A tensegrity structure is a stable three-dimensional network in which a discontinuous set of compression members (struts or rods) is suspended within and connected by a continuous network of tension members (cables or strings). The key qualifier is discontinuous compression. No two struts touch each other. They are separated, floating in space, held apart and in position entirely by the cable network that connects their endpoints.

This is the fundamental distinction from a conventional truss. In a truss, all members can carry both tension and compression. Members are connected at nodes that can transmit any force direction. In a tensegrity, the compression members never touch each other, and the tension members can only pull, never push.

Why does this matter structurally? Because it produces a class of structure with unusual and useful mechanical behavior.
---
## 2.2 Compression Members
Compression members in a tensegrity structure are the struts. They carry compressive axial loads exclusively in the idealized analysis. They are typically made of stiff, high-strength tubing to resist buckling.

Consider a single strut with length L and cross-sectional area A carrying an axial compressive force P.

The axial compressive stress is:

σ = P / A

where σ is stress in Pascals (Pa), P is the compressive force in Newtons (N), and A is the cross-sectional area in square meters (m²).

But a long, slender member under compression does not necessarily fail by crushing. It fails by buckling, which is a lateral instability that occurs at a load well below the material's compressive strength if the member is sufficiently slender. This is Euler buckling, and it governs your strut design.

The Euler critical buckling load for a pin-ended column is:

P_cr = (π² × E × I) / (K × L)²

Let me derive this properly.

Consider a strut of length L with pinned ends, loaded axially with force P. When the strut is in its slightly deflected equilibrium state (which is the onset of buckling), the bending moment at any point along the strut is:

M(x) = P × y(x)

where y(x) is the lateral deflection at position x along the strut.

The Euler-Bernoulli beam equation relates bending moment to curvature:

M = E × I × (d²y/dx²)

Substituting:

E × I × (d²y/dx²) = -P × y

This is because the moment and deflection are in opposite senses. Rearranging:

d²y/dx² + (P / (E × I)) × y = 0

Let k² = P / (E × I). Then:

d²y/dx² + k² × y = 0

This is a second-order linear ordinary differential equation with constant coefficients. Its general solution is:

y(x) = A × sin(k × x) + B × cos(k × x)

For a pin-pinned column, the boundary conditions are y(0) = 0 and y(L) = 0.

From y(0) = 0: B = 0.
From y(L) = 0: A × sin(k × L) = 0.

For a non-trivial solution (A ≠ 0), we need sin(k × L) = 0, which means k × L = n × π for integer n.

Taking n = 1 for the first (lowest) buckling mode:

k × L = π
k² × L² = π²
(P / (E × I)) × L² = π²
P_cr = π² × E × I / L²

This is the Euler buckling load for a pin-ended column.

Variables:
- P_cr: critical buckling load (N), the maximum compressive load before instability
- E: Young's modulus of the strut material (Pa), a material property representing stiffness
- I: second moment of area of the cross-section (m⁴), representing the section's resistance to bending
- L: length of the strut (m)

The effective length factor K accounts for end conditions. For pin-pin, K = 1. For fixed-fixed, K = 0.5. For pin-fixed, K = 0.7. In tensegrity, strut ends are typically modeled as pinned because they connect to flexible cables, so K = 1 is the standard assumption. This is conservative, which is appropriate.

Physical interpretation: The buckling load increases with material stiffness and section bending resistance, and decreases with the square of the length. Doubling the length reduces the buckling capacity by a factor of four. This makes slenderness the primary enemy of compression member design.

Assumption: The Euler formula assumes perfectly straight members, perfectly axial loading, elastic material behavior, and uniform cross-section. Real members have geometric imperfections, load eccentricities, and residual stresses. In practice, you apply a reduction factor. We will address this in Section 8.

Invalid when: The Euler formula becomes invalid for short, stocky columns where the material reaches its compressive yield stress before elastic instability occurs. This boundary is defined by the slenderness ratio λ = K × L / r, where r = √(I/A) is the radius of gyration. When λ is small (short column), use material strength. When λ is large (slender column), use Euler. The transition depends on material and is given by the column curves in structural design standards.
---
## 2.3 Tension Members
Tension members are cables. In your cage, cables carry tensile loads only. If a cable is put into compression, it simply goes slack and carries zero load. This is the defining constraint of cable structures.

The tensile stress in a cable carrying force T is:

σ = T / A

where A is the cross-sectional area of the cable (for a wire rope or braided cable, this is the metallic area, not the nominal area).

The cable must be sized so that:

σ ≤ σ_u / SF

where σ_u is the ultimate tensile strength of the cable material and SF is the safety factor.

For cables, there is no buckling. They either carry load or they do not. This is why cables are extremely efficient in tension: you use essentially all the material strength available. A carbon fiber rod at the same mass as a Dyneema cable will carry far less tensile load than the cable.

A critical concept for your design is pretension. In a tensegrity structure at rest with no external load, the cables already carry a tensile force. This initial tension is called prestress or pretension. Prestress is what holds the structure in its geometric form and is what gives tensegrity structures their inherent stiffness and stability. We explore this in detail in Section 10.

If a cable is sized only for the prestress force, it will go slack when an impact compresses the cage on one side because the impact reverses the net force on cables on the opposite side. You must size cables for the prestress force plus the maximum additional tension from all load cases.
---
## 2.4 Self-Stress States
A self-stress state is a condition in which a structure carries internal forces (both tension and compression) without any external load applied and without being constrained by supports in any way. In a tensegrity structure, the prestress is a self-stress state.

To understand why self-stress is possible, consider Maxwell's rule for structural mechanisms. For a structure with n nodes and b members in three dimensions:

Degree of Mechanism (m) = 3n - b - 6

The 6 subtracts rigid body degrees of freedom (3 translations, 3 rotations in 3D).

If m > 0, the structure has mechanisms (it can deform without straining any member). If m = 0, the structure is statically determinate. If m < 0, the structure is geometrically overconstrained.

But Maxwell's rule does not tell the whole story. A tensegrity structure often has m ≥ 0 but is nevertheless stable because its prestress state stiffens the mechanisms. The prestressed cables pull the nodes toward a stable equilibrium. Perturb the structure, and the cable tensions change in ways that restore the equilibrium. This is called geometric stiffness or prestress stiffness, and it is how tensegrity structures achieve stability without a classical kinematic constraint.

The self-stress state S is a vector of member forces (tension positive, compression negative) that satisfies the equilibrium equations with zero external load. Mathematically, the equilibrium matrix A must satisfy:

A × S = 0

where A is the equilibrium matrix that maps member forces to node forces. Finding S is an eigenvector problem. We will address the formulation in Section 7.
---
## 2.5 Stability Conditions
A tensegrity structure is stable if and only if it has a proper self-stress state that stiffens all of its mechanisms. This was rigorously established by Connelly and Whiteley in the 1990s using the concept of super-stability and rigidity theory.

For your practical design purposes, stability means:
1. Every cable must remain in tension under all combinations of prestress and external load.
2. Every strut must remain in compression (cables do not provide a restoring force if they go slack, which can cause the structure to collapse).
3. The structure must have sufficient geometric stiffness from prestress to resist perturbations.

If any cable goes slack, the structure loses a member, which changes its self-stress state, potentially destabilizing it further. Slack cables are the first failure mode to check in analysis.

If any strut buckles, it loses its compressive capacity, which causes catastrophic redistribution of forces throughout the structure. Strut buckling is typically the terminal failure mode.
---
## 2.6 Degrees of Freedom
In a rigid structure, the degrees of freedom (DOF) are zero after constraints are applied. In a tensegrity structure, you deliberately have mechanisms that are stiffened by prestress. These mechanisms are often called infinitesimal mechanisms because they do not actually allow finite movement at zero load, only infinitesimal displacement that requires increasing force as the prestress is engaged.

For your cage design, the key consequence of having infinitesimal mechanisms is that the cage will exhibit a soft initial response to impact followed by progressive stiffening as the deformation increases and the prestress forces increase. This is actually desirable for energy absorption: the gradual stiffening spreads the impact impulse over a longer time, reducing peak force on the drone.

This behavior is called geometric nonlinearity. The stiffness of the structure changes as it deforms. You cannot use a simple linear spring model for your energy absorption calculations. You must either use an equivalent nonlinear spring model derived from analysis, or use simulation (FEA with large deformation enabled) for precise calculations.

For preliminary sizing, you will use linearized analysis (treating the structure as linear about the prestressed equilibrium) and then apply a correction factor based on known tensegrity behavior. This is conservative and appropriate for a first design iteration.
---
## 2.7 Load Paths
In a conventional rigid structure, load paths follow the stiffest routes. In a tensegrity structure, load paths are more complex because the cables and struts interact through the self-stress state.

When an external force is applied to a tensegrity node, the force is distributed throughout the entire structure through changes in member forces. Cables near the loaded node see increased tension. Cables on the opposite side may see decreased tension (potentially going slack if the impact is large). Struts nearest the loading point see increased compression.

The cable network acts as a three-dimensional force redistribution system. This is why tensegrity structures distribute impact energy over a large volume of structure, rather than concentrating it locally. Local damage is less likely. The structure degrades gracefully rather than failing catastrophically.
---
## 2.8 Failure Mechanisms
Understanding failure mechanisms is essential before you can define your safety factors. There are four primary failure modes for a tensegrity cage:

**Failure Mode 1: Cable Rupture**
A cable is loaded beyond its ultimate tensile strength and breaks. This removes a tension member from the structure, immediately altering the self-stress state. If the broken cable was load-bearing, the adjacent cables will see increased tension, potentially causing a progressive failure cascade.

Prevention: Size cables with adequate safety factor, include redundancy in the cable network so no single cable failure is catastrophic.

**Failure Mode 2: Strut Buckling**
A strut reaches its critical buckling load and collapses laterally. Once a strut buckles, it provides no further compressive resistance, and the structure near that strut collapses. Unlike cable failure, strut buckling tends to cause local structural collapse rather than a distributed progressive failure.

Prevention: Ensure strut slenderness ratio is within acceptable limits, account for dynamic amplification of impact loads.

**Failure Mode 3: Connector Failure**
The connectors at the ends of struts where cables attach are typically the most highly stressed local features. They must transfer cable tension into the strut end without stress concentration causing fracture. If the strut is hollow tube and cables attach via a press-fit or adhesive joint, this joint is the weak point.

Prevention: Design connectors with appropriate stress concentration analysis, test joints to failure in development.

**Failure Mode 4: Fatigue**
Repeated cycling of cable tension causes progressive damage in the cable material, particularly at the terminations. Cables are most likely to fail at their end fittings where bending and tension combine during impact deflection.

Prevention: Specify minimum bend radius for cable terminations, use swaged fittings rather than clamped, derate allowable stress for fatigue life based on expected cycle count.
---
# SECTION 3: DRONE CAGE DESIGN ARCHITECTURE

---

## 3.1 Common Tensegrity Topologies

A topology describes the connectivity of a tensegrity structure: which nodes are connected by struts, which by cables. The same topology can be realized in different geometries. You need to know the common topologies and understand their mechanical implications before selecting one for your cage.

**The Simplex (Twisted Prism)**
The simplest stable tensegrity, the 3-strut simplex, consists of 3 struts, 3 bottom cables, 3 top cables, and 3 diagonal cables connecting top to bottom nodes. It has 6 nodes total. The struts twist with respect to each other in the stable configuration.

The 3-strut simplex is elegant mathematically but is not suitable for your cage because it is not symmetric enough to provide full 360-degree protection around a propeller.

**The 4-Strut Simplex**
Extending the concept to 4 struts gives a more symmetric structure. Four struts in a twisted configuration with 4 bottom cables, 4 top cables, and 4 diagonal cables. This gives 8 nodes and 12 cables. This is closer to what you need but still lacks the structural complexity for impact-resilient cage design.

**Icosahedron-Based Tensegrity**
Fuller's icosahedral tensegrity uses 6 struts arranged along the axes of a regular icosahedron. It has 12 nodes, 6 struts, and 24 cables. It is highly symmetric and has very uniform load distribution. This is mechanically excellent but geometrically complex to manufacture and difficult to integrate with the flat, axially symmetric geometry of a quadcopter.

**Expanded Octahedron**
The expanded octahedron tensegrity is sometimes called the tensegrity octahedron. It has 6 struts and either 12 or 24 cables depending on the variant. It has cubic symmetry, which means it looks the same from all three orthogonal directions. This is useful if you need uniform protection in all directions.

**Prism-Based Tensegrity**
A tensegrity prism is a cylindrical topology with n-fold rotational symmetry about the vertical axis. For a quadcopter cage, a prism with n = 4 (fourfold symmetry) matches the quadcopter's own fourfold symmetry, which is mechanically attractive. A 4-prism tensegrity has 8 nodes, 4 vertical struts, and a network of cables connecting them.

For your application, I recommend considering a modified tensegrity prism or a combination of tensegrity ring and spoke topology, because you need a cage that is roughly spherical or cylindrical with an open interior large enough for the quadcopter.

---

## 3.2 Cage Geometries Suitable for Quadcopters

Your quadcopter envelope is defined by:
- Motor-to-motor diagonal: 450 mm
- Propeller diameter: 238.76 mm (9.4 inches)
- The rotor swept disk diameter (tip-to-tip) in the diagonal direction: 450 + 238.76 ≈ 689 mm
- In the arm direction (axis-to-axis): for a standard X-frame, the arm-to-arm distance is 450 / √2 ≈ 318 mm, so tip-to-tip in the cardinal direction is 318 + 238.76 ≈ 557 mm

Your cage inner diameter must exceed 689 mm. Add a clearance margin of at least 30 mm to account for propeller flex under thrust and deformation of the cage under impact. This gives a minimum inner cage dimension of approximately 750 mm in the diagonal direction.

The cage outer dimension is then the inner dimension plus twice the cage member radius (which is small). For mass reasons, you want the cage to be as compact as possible.

**Geometry Option 1: Spherical Tensegrity Cage**
The cage is nominally spherical with the quadcopter centered inside. A spherical cage provides equal protection in all directions. For pipeline inspection, you will be hitting cylindrical walls, so lateral protection is most critical. A sphere is somewhat wasteful in the vertical direction because top and bottom collisions are less frequent inside a pipe.

However, spheres have an important advantage: when a sphere contacts a cylindrical pipe wall, the geometry of contact is predictable and the cage rocks smoothly away from the wall rather than catching. This is the billiard ball on a pool table concept.

**Geometry Option 2: Cylindrical or Prolate Cage**
A cylindrical cage with the drone's axis vertical. The cage protects laterally very well and is compact vertically. The problem is that a cylinder has sharp edges at top and bottom where the cylindrical wall meets the end caps, and these edges can catch on weld rings in the pipe.

**Geometry Option 3: Toroidal or Ring Cage**
A tensegrity ring around the propeller disc plane only. This is the minimum protection topology. It protects against lateral wall strikes (the most common event) while being extremely lightweight and minimally intrusive. The trade-off is zero protection from top, bottom, or oblique strikes.

**Recommended Geometry for This Project:**
A modified icosahedral or expanded prismatic tensegrity sphere with the drone mounted at the center. The cage has nominal outer diameter of approximately 820 to 850 mm. This gives approximately 65 to 80 mm of clearance between the rotor tips and the cage inner surface (before deformation). This clearance is consumed by cage deformation under impact, which you will calculate in Section 6.

---

## 3.3 Trade-offs

**Protection vs. Mass**
More members means more contact points, better load distribution, more energy absorption. But more members means more mass. Your 300 g budget is tight. You must find the minimum member count that satisfies impact requirements.

**Protection vs. Aerodynamic Performance**
Cage members add frontal area and create turbulence. Cables are thin and have minimal drag. Rods are thicker and contribute more drag. The rotor performance is also affected by the cage obstructing the inflow from above and the downwash below. Tests on various cage designs suggest that a well-designed open tensegrity cage reduces hover efficiency by 5 to 15 percent compared to an uncaged drone. This increases power consumption and reduces battery life.

**Protection vs. Visibility**
For camera-based inspection, the cage members must not obstruct the camera field of view for critical viewing angles. You must understand the camera's field of view and ensure no strut permanently blocks the line of sight to the pipe wall.

**Protection vs. Rigidity**
Counterintuitively, a softer cage is better for impact performance (lower peak force) but worse for repeated impact performance (a softer structure deforms more and may reach its elastic limit sooner). There is an optimal intermediate stiffness that minimizes peak force while maintaining elastic behavior.

---

## 3.4 Comparison with Rigid Cages

Rigid cages are structurally simpler and well-studied. They have predictable behavior. But for your application, rigid cages have three key disadvantages.

First, mass. A rigid cage that can survive repeated impacts at 4 m/s will be significantly heavier than 300 g, because it must have sufficient section modulus to resist bending without yielding. A tensegrity cage can absorb the same energy elastically with less material mass.

Second, transmitted force. A rigid cage transmits the impact force to the drone body as a near-instantaneous impulse. The impact duration is very short (milliseconds), meaning the average force during impact is high. Your drone body must withstand this impulse. A tensegrity cage extends the impact duration (because it deforms elastically before rebounding), which reduces peak force even at the same impact energy. This is the physics of crumple zones applied to drone cages.

Third, entrapment. A rigid cage with flat or angular faces will wedge against the cylindrical pipe wall during a glancing strike. A rounded tensegrity structure will deflect and slide away.

The disadvantage of tensegrity over rigid cages is complexity of analysis and manufacturing. Tensegrity behavior is geometrically nonlinear, which requires more sophisticated analysis tools. Assembly requires precisely setting pretension levels, which adds to manufacturing complexity.

---

# SECTION 4: MEASUREMENT AND DATA COLLECTION

---

## 4.1 Why Measurements Come First

No structural design calculation is valid without correct input data. Every equation in Sections 6, 7, and 8 requires measured drone parameters as inputs. You cannot assume these values from datasheets alone; datasheets are often nominal, not actual. You must measure the actual hardware you are designing around.

Here is every measurement you need, what it means structurally, and how to obtain it.

---

## 4.2 Total System Mass

**Why you need it:** Mass determines kinetic energy in a collision (KE = ½mv²) and determines the impulse during impact. The total system mass is the drone plus battery plus payload plus cage. You are designing the cage, so you need to know the drone-plus-battery-plus-payload mass to calculate cage design loads.

**What to measure:** Weigh the drone with its battery installed and any mission payload (camera, gimbal, lights, sensor array). Use a calibrated scale with 1 gram resolution.

**Expected value:** Your specification says 2 to 2.5 kg. Design for the upper bound, 2.5 kg. Add 300 g for the cage. Total system mass for load calculation: 2.8 kg. I round up to 3.0 kg for calculations, treating this as an additional conservative margin.

**Structural implication:** A 20 percent increase in mass increases collision kinetic energy by 20 percent and increases impact force proportionally. Do not underestimate this.

---

## 4.3 Center of Gravity Location

**Why you need it:** The CG location determines how the drone tumbles and rotates during a collision. An off-center CG means that an impact on the cage produces both a linear impulse on the drone (linear acceleration) and a moment about the CG (angular acceleration). The moment loads different parts of the cage differently. If the battery is slung below the CG, the CG is low, which is actually stabilizing during horizontal flight but means the drone tends to pitch during a lateral cage impact.

**What to measure:** Suspend the drone from a single point and observe where it balances. Do this in two orthogonal orientations to find the horizontal CG position. For vertical CG, you can use the two-scale method: place the drone on two scales separated by a known distance and compute the CG height from the moment balance.

**Design implication:** Ideally the CG is at the geometric center of the cage. Attach the drone to the cage structure at or very near the CG to minimize rotational acceleration during impact.

---

## 4.4 Motor-to-Motor Diagonal

**Why you need it:** This defines the propeller disc layout and therefore the minimum cage inner diameter. You already know this is 450 mm for your drone.

**What to measure:** Measure center-to-center distance between diagonally opposite motor shafts. Do this on the actual hardware because manufacturing tolerances on carbon fiber frames can be several millimeters from the nominal.

**Design implication:** The cage inner diameter in the propeller disc plane must exceed the tip-to-tip dimension with margin.

---

## 4.5 Rotor Diameter

**Why you need it:** You already know this is 9.4 inches (238.76 mm). The rotor diameter directly sets the minimum cage internal clearance radius.

**What to measure:** Measure blade tip-to-tip when the propellers are mounted. Note: propellers flex under thrust. At full thrust, a 9.4-inch propeller can flex upward at the tips by several millimeters. Measure or estimate tip deflection at maximum thrust, and add this to your clearance budget.

**Design implication:** Propeller flap amplitude under maximum thrust is an additional clearance requirement. If you cannot measure it directly, estimate 5 to 10 mm and include it as a margin.

---

## 4.6 Payload

**Why you need it:** The inspection payload adds mass that increases collision energy. For a pipeline inspection drone, the payload may include a gimbal-stabilized camera, additional sensors, or a lighting array.

**What to measure:** Weigh the payload separately. Identify its CG location relative to the drone CG. If the payload is mounted below the drone, it lowers the combined CG, which affects impact dynamics.

**Design implication:** Include payload mass in all impact energy calculations. If the payload adds 200 g at 150 mm below the drone CG, it increases the moment of inertia about the horizontal axis significantly, which affects rotational dynamics during impact.

---

## 4.7 Battery Mass and Position

**Why you need it:** The battery is typically the heaviest single component on a small drone. For a 2 to 2.5 kg drone, the battery is likely 400 to 600 g. Its position relative to the CG significantly affects impact dynamics.

**What to measure:** Weigh the battery. Measure its mounting position relative to the CG. Note whether it is internal or external and whether it can shift during a crash (if poorly constrained, a free battery becomes a projectile inside the drone that can cause internal damage).

**Design implication:** Ensure the battery is mechanically secured in a way that survives the maximum expected deceleration during impact. Calculate the maximum deceleration from your impact analysis (Section 6) and verify that battery mounting screws or straps can withstand the resulting inertial force.

---

## 4.8 Drone Body Structural Stiffness

**Why you need it:** The cage transmits a force to the drone body at the attachment points. You need to know how much force the drone body can withstand without structural damage, because this sets the maximum allowable transmitted force from the cage, which then drives the cage energy absorption design.

**How to estimate it:** Apply a known force (using a calibrated push gauge or hanging weights) to the drone frame at the cage attachment points and measure deflection. Calculate the effective stiffness k = F/δ. Test until you reach the manufacturer's claimed maximum load or until you observe yielding.

**Alternative if you cannot test:** Use finite element analysis of the drone frame (if you have access to the geometry) or use published data for similar frames.

**Design implication:** If the drone body breaks at 500 N of lateral force, your cage must limit the peak transmitted force to below 500 N with a safety factor. This is a hard requirement that constrains your cage stiffness design.

---

## 4.9 Expected Operating Speed

**Why you need it:** The operating speed directly determines the kinetic energy available in a collision. Your specification gives 7 to 8 m/s maximum flight speed and 2 to 4 m/s target collision speed. Design for the collision speed, not the maximum flight speed, because the drone slows down before wall contact in most scenarios. However, you must also check the full-speed scenario for an uncontrolled strike.

**Design implication:** At 4 m/s collision speed with a 3 kg total system mass:

KE = ½ × 3 × 4² = 24 J

This is the energy your cage must absorb or redirect. At 2 m/s:

KE = ½ × 3 × 2² = 6 J

The design range for energy absorption is 6 to 24 J.

---

## 4.10 Environmental Conditions

Temperature affects material properties. In the pipeline interior at approximately 20 degrees Celsius, all materials are at their nominal properties and you can use room temperature data.

Humidity at high levels can reduce the effective strength of carbon fiber composites (moisture absorption causes matrix softening) and can corrode aluminum connectors. Design for corrosion resistance in cable terminations and strut connectors.

Vibration during transport is a low-amplitude, broadband excitation. Ensure no component can loosen under vibration (use thread-locking compounds or safety wire on all fasteners).

---

# SECTION 5: IMPACT MECHANICS FROM FIRST PRINCIPLES

---

## 5.1 Momentum

Momentum is the product of mass and velocity. For a drone of mass m moving at velocity v, the linear momentum is:

p = m × v

Variables:
- p: linear momentum (kg·m/s)
- m: total system mass (kg)
- v: velocity vector (m/s)

Momentum is a vector quantity; its direction is the direction of motion.

Physical interpretation: Momentum represents the quantity of motion. A heavier or faster drone has more momentum and requires a larger impulse to stop it.

Derivation context: Newton's second law in its most fundamental form is:

F = dp/dt

Force equals the rate of change of momentum. This is more general than F = ma because it applies even when mass is changing. For your drone (constant mass during impact), F = m × (dv/dt) = m × a.

---

## 5.2 Impulse

Impulse is the integral of force over time. When a cage impacts a wall, the contact force varies with time: it starts at zero, rises as the cage deforms, reaches a peak, then decreases as the drone rebounds.

J = ∫ F(t) dt from t₁ to t₂

where the integral is taken over the contact duration.

By the impulse-momentum theorem:

J = Δp = m × (v_final - v_initial)

For a drone approaching a wall at v_approach and rebounding at v_rebound (defining away from the wall as positive):

J = m × (v_rebound - (-v_approach)) = m × (v_rebound + v_approach)

If the collision is perfectly elastic, v_rebound = v_approach. If perfectly inelastic, v_rebound = 0.

For your tensegrity cage, the impact is partially elastic. The cage stores energy elastically and returns most of it on rebound. Define the coefficient of restitution e:

e = v_rebound / v_approach

For a well-designed tensegrity cage, e is approximately 0.6 to 0.8 (based on literature on elastic impact structures). For a rigid cage, e is lower, approximately 0.3 to 0.5, because more energy is dissipated.

Then:

J = m × v_approach × (1 + e)

At m = 3 kg, v_approach = 4 m/s, e = 0.7:

J = 3 × 4 × (1 + 0.7) = 3 × 4 × 1.7 = 20.4 N·s

This is the total impulse the wall exerts on the drone during the collision.

Physical interpretation: The impulse is what changes the drone's momentum. A higher coefficient of restitution means more rebound velocity, which means higher impulse for the same approach velocity. This seems counterintuitive: a bouncier collision has a larger impulse than a dead stop. But the physics is correct. The dead-stop collision has Δp = m × v_approach, while the fully elastic collision has Δp = 2 × m × v_approach. The elastic collision has twice the impulse but also twice the energy return.

---

## 5.3 Kinetic Energy

The kinetic energy of the drone approaching a wall is:

KE = ½ × m × v²

At m = 3 kg, v = 4 m/s:

KE = ½ × 3 × 16 = 24 J

At v = 2 m/s:

KE = ½ × 3 × 4 = 6 J

This energy must go somewhere during the collision. It is distributed between:
1. Elastic strain energy stored in the cage structure (recoverable, returned to kinetic energy on rebound)
2. Plastic deformation work (permanent deformation of cage members, non-recoverable)
3. Vibration energy (the structure vibrates after impact)
4. Heat (from internal friction in cable fibers)
5. Sound (small, usually negligible)

Your design intent is to make category 1 dominant and categories 2 through 5 negligible for collisions within the design envelope. This means the cage deforms elastically and returns most energy to the drone as rebound kinetic energy.

---

## 5.4 Energy Absorption

The energy absorbed by the cage is the difference between the kinetic energy approaching and the kinetic energy on rebound:

E_absorbed = ½ × m × v_approach² - ½ × m × v_rebound²
E_absorbed = ½ × m × (v_approach² - v_rebound²)
E_absorbed = ½ × m × v_approach² × (1 - e²)

At m = 3 kg, v_approach = 4 m/s, e = 0.7:

E_absorbed = ½ × 3 × 16 × (1 - 0.49) = 24 × 0.51 = 12.24 J

So approximately 12 J is absorbed by the cage (stored as elastic strain energy and then dissipated through material damping) and 12 J is returned to the drone as rebound velocity.

The cage must be able to store this 12 J as elastic strain energy without any member reaching its failure stress. This is your energy absorption requirement.

Physical interpretation: Energy absorption is what protects the drone. The more energy the cage absorbs (and then returns, in the elastic case), the less violent the deceleration experienced by the drone body and its electronics.

---

## 5.5 Contact Duration

The contact duration Δt is the time during which the cage and wall are in contact. This is a critical parameter because it determines the peak force from a given impulse.

For a linear elastic spring of stiffness k impacting a rigid wall at velocity v:

The system is equivalent to a mass-spring system. The contact duration for a half-sine force pulse (which is the approximate shape for elastic impact) is:

Δt = π × √(m / k)

Variables:
- Δt: contact duration (s)
- m: system mass (kg)
- k: effective stiffness of the cage (N/m)

Derivation: When the spring contacts the wall, the drone decelerates. The equation of motion during contact is:

m × ẍ = -k × x

where x is the compression of the spring from the contact point.

This is simple harmonic motion with angular frequency ω = √(k/m). The contact duration is half the period of oscillation:

Δt = T/2 = π/ω = π × √(m/k)

Physical interpretation: A softer cage (lower k) has a longer contact duration. A longer contact duration for the same impulse means a lower peak force. This is the engineering physics of padding.

Assumption: This equation assumes the wall is rigid and infinitely massive, which is valid for a steel pipe wall. It also assumes linear elastic behavior of the cage, which is an approximation. Tensegrity structures have progressive stiffening, so the effective k increases during impact. This means the actual contact duration may be shorter and the peak force higher than the linear estimate. This is a reason to use the linear estimate conservatively (choosing a k that corresponds to the stiffened state).

Invalid when: This equation is invalid if the drone contacts the wall at an angle (the contact geometry becomes more complex), if multiple cage members contact simultaneously, or if the impact energy exceeds the elastic capacity of the cage.

---

## 5.6 Deceleration

The instantaneous deceleration of the drone during contact is:

a(t) = F(t) / m

where F(t) is the instantaneous contact force and m is the system mass.

For a half-sine force pulse with peak force F_peak and contact duration Δt:

F(t) = F_peak × sin(π × t / Δt)

The average deceleration is:

a_avg = J / (m × Δt)

where J is the impulse.

The peak deceleration is:

a_peak = F_peak / m = (π / 2) × J / (m × Δt)

This arises because the peak of a half-sine wave is π/2 times the average of the sine wave over a half period.

At J = 20.4 N·s, m = 3 kg, and assuming Δt = 0.05 s (50 milliseconds, a reasonable estimate for a moderately stiff tensegrity cage):

a_avg = 20.4 / (3 × 0.05) = 136 m/s²
a_peak = (π/2) × 136 = 214 m/s² ≈ 21.8 g

This is the peak deceleration in g-units that the drone experiences. Your drone and its electronics must be able to withstand this deceleration. Most consumer electronics can withstand 15 to 30 g in short-duration pulses. Military-grade electronics are rated to much higher values. You need to verify that your specific drone electronics can survive the calculated peak deceleration.

---

## 5.7 Peak Impact Force

From the impulse and contact duration, the peak impact force for a half-sine pulse is:

F_peak = (π / 2) × J / Δt

Substituting J = 20.4 N·s and Δt = 0.05 s:

F_peak = (π / 2) × 20.4 / 0.05 = 1.571 × 408 = 641 N

This is the peak force the cage member at the contact point experiences. The force is then transmitted through the tensegrity structure to the drone attachment points, where it is attenuated by the distributed cable network. The transmitted force to the drone body depends on the cage transmission ratio, which is determined by the cable network geometry and prestress level.

Now let us check this differently using energy. The peak force can also be estimated from energy considerations:

F_peak × δ_max / 2 = E_impact (for a linear spring)

where δ_max is the maximum cage compression.

Rearranging:

δ_max = 2 × E_impact / F_peak

At E_impact = 24 J (full collision energy, conservative) and F_peak = 641 N:

δ_max = 2 × 24 / 641 = 0.0749 m ≈ 75 mm

This means the cage compresses approximately 75 mm at the contact point during maximum impact. You must verify that 75 mm of compression does not allow the rotor tips to contact the wall (remember your 65 to 80 mm clearance margin target). This is a tight but feasible constraint. You may need to increase the cage size or adjust the stiffness to ensure adequate clearance.

This calculation immediately tells you that the clearance margin choice is not arbitrary. It is directly derived from the expected maximum cage deflection under worst-case impact.

---

# SECTION 6: LOAD CASES

---

## 6.1 Engineering Load Cases vs. Physical Events

A load case is a formal engineering construct. It translates a physical event (the drone hits a wall) into a specific set of applied forces and boundary conditions that you use to check your structural design. Each load case has a defined load magnitude, direction, distribution, and whether it is static or dynamic.

The reason you formalize load cases is reproducibility and exhaustiveness. You want to ensure that no realistic loading scenario is overlooked, and you want to be able to systematically check your design against each case.

Load cases are typically multiplied by a load factor before comparison with structural capacity. The load factor accounts for uncertainty in load estimation. For aerospace applications, load factors typically range from 1.25 to 1.5 for well-characterized loads and up to 3.0 for poorly characterized dynamic loads.

---

## 6.2 Load Case 1: Vertical Drop

The drone loses thrust and falls freely, then hits the pipe floor.

The impact velocity from a free fall of height h is:

v_impact = √(2 × g × h)

where g = 9.81 m/s².

For your drone, the drop height is not decided. I will develop the equations and leave h as a variable to be specified later.

At h = 0.5 m: v_impact = √(2 × 9.81 × 0.5) = √9.81 = 3.13 m/s
At h = 1.0 m: v_impact = √(2 × 9.81 × 1.0) = √19.62 = 4.43 m/s
At h = 2.0 m: v_impact = √(2 × 9.81 × 2.0) = √39.24 = 6.26 m/s

The kinetic energy at impact is:

KE = m × g × h

where the equality holds because all gravitational potential energy converts to kinetic energy (neglecting air resistance, which is valid for short falls).

For the vertical drop load case, the cage bottom is the primary contact surface. The load is applied vertically downward at the bottom of the cage.

However, inside a pipe, the floor is curved. The drone does not fall onto a flat surface. The curved surface means initial contact is at a single point (assuming the cage is a sphere contacting a cylinder). This concentrates the contact force at one location, which is more severe than distributed contact.

The load case is defined as: vertical impact force F_drop applied to the lowest point of the cage, with the drone accelerating downward at g before impact and decelerating to zero during contact.

For design purposes:
F_drop (dynamic) = Load Factor × F_drop (static equivalent)

The static equivalent force that produces the same deformation as the dynamic impact is derived from energy methods. For a linear spring:

F_static_equivalent = k × δ_max

where δ_max is derived from energy balance. This is what you will use in your FEA as an equivalent static load.

---

## 6.3 Load Case 2: Wall Collision (Head-On)

The drone approaches a wall perpendicular to the wall surface at v_collision.

This is the primary design load case. The cage side impacts the curved pipe wall. Contact is initially at a single point (sphere against cylinder), then spreads as the cage deforms.

The load case is: horizontal force F_wall applied inward (toward the drone center) at the lateral equator of the cage, in the direction of flight.

F_wall magnitude is calculated from the impact mechanics of Section 5. For v = 4 m/s, m = 3 kg:

KE = ½ × 3 × 4² = 24 J

If we set the cage to absorb all this kinetically and restore elastically (e = 0.7):

E_absorbed = 24 × (1 - 0.7²) = 24 × 0.51 = 12.24 J

For the peak force with Δt = 0.05 s and e = 0.7:

J = 3 × 4 × 1.7 = 20.4 N·s
F_peak = (π/2) × 20.4 / 0.05 = 641 N

This 641 N is the contact force on the cage. Apply a load factor of 1.5 for dynamic uncertainty:

F_design = 641 × 1.5 = 961 N ≈ 1 kN

Design this load case for 1 kN applied at the cage equator.

---

## 6.4 Load Case 3: Oblique Impact

The drone approaches the wall at an angle θ to the wall normal. This decomposes into a normal component and a tangential component.

F_normal = F × cos(θ)
F_tangential = F × sin(θ)

where F is the total force magnitude.

The tangential component tries to slide the cage along the wall. If the cage surface has any irregularity (weld ring, protrusion), the tangential component can also create a tipping moment about the contact point.

For θ = 45 degrees:

F_normal = F / √2 ≈ 0.707 × F
F_tangential = F / √2 ≈ 0.707 × F

At F = 641 N total impact force:
F_normal = 453 N
F_tangential = 453 N

The tangential force creates a friction force if μ × F_normal > F_tangential. At μ = 0.3 (steel on carbon fiber, approximate):

μ × F_normal = 0.3 × 453 = 136 N

This is less than F_tangential = 453 N, so the cage will slide along the wall. This is actually desirable: you want the cage to slide rather than catch. The sliding absorbs some energy and redirects the drone.

---

## 6.5 Load Case 4: Rolling Impact

After the initial head-on collision, the cage may roll along the pipe wall as it rebounds. This involves a combination of normal and tangential loads that rotate around the cage surface. You treat this as a sequence of oblique impact loads at varying positions on the cage.

For a first-order analysis, bound the rolling impact by the wall collision load case applied at several positions around the cage equator simultaneously. This is conservative and sufficient for preliminary design.

---

## 6.6 Load Case 5: Repeated Impacts

This is a fatigue load case. Define:
- N_cycles: number of expected impact cycles over the drone's service life
- F_repeated: force per cycle

For a pipeline inspection mission, assume:
- 10 flights per day
- 20 wall contacts per flight (conservative for a narrow pipe)
- 100 days of service life
- Total cycles: 10 × 20 × 100 = 20,000 cycles

At F_repeated = 100 N (low-speed grazing contact), the fatigue stress in each member is well below the ultimate strength but must be below the fatigue limit of the material over 20,000 cycles.

For carbon fiber, the fatigue limit at 10⁷ cycles is approximately 60 to 70 percent of the ultimate tensile strength. At 20,000 cycles, you are in the low-cycle fatigue regime where you can use higher stress levels (approximately 80 to 90 percent of UTS) while still achieving adequate life.

For Dyneema cables, fatigue behavior is dominated by creep and bending at terminations. The allowable fatigue stress for Dyneema at bend terminations is typically 20 to 30 percent of the rated breaking load to achieve adequate life.

---

## 6.7 Load Case 6: Transportation

During transport to the inspection site, the drone and cage are placed in a hard case. Vibration from a vehicle and drops of the case (handled carelessly) can load the cage in unpredictable directions.

Use a transportation load of 10 g in any direction as a standard handling envelope. This means:

F_transport = 10 × g × m_cage = 10 × 9.81 × 0.3 = 29.4 N

This is much lower than the impact load cases and is unlikely to govern the design. However, check that the drone-to-cage attachment does not loosen or fret under the repeated low-amplitude vibration of transport.

---

# SECTION 7: STRUCTURAL MODELLING

---

## 7.1 Free Body Diagrams for Tensegrity

A free body diagram (FBD) isolates a body or component, shows all forces acting on it, and allows you to apply equilibrium equations to find unknown forces.

For a tensegrity structure, you draw FBDs at the nodes. Each node has cables and possibly a strut end connected to it. The forces acting at the node are:
- Tensile force from each cable connected to that node, directed along the cable toward the other end
- Compressive force from the strut end, directed along the strut toward the other end
- External applied load (if that node is loaded)

At static equilibrium, the sum of all forces at each node is zero:

ΣF_x = 0
ΣF_y = 0
ΣF_z = 0

This gives three equations per node. For a structure with n nodes, you have 3n equations.

The unknowns are the member forces (one scalar per member). For b members, you have b unknowns.

If b = 3n (minus 6 for rigid body DOF in 3D, so b = 3n - 6 for a statically determinate structure), the system is uniquely solvable.

For a tensegrity structure with a self-stress state, b > 3n - 6, which means the system is overconstrained. There are more unknowns than equations, which means you cannot solve for member forces from equilibrium alone. You need the compatibility equations (relating deformations to forces through material stiffness) to complete the solution. This is the fundamental reason tensegrity analysis is more complex than truss analysis.

---

## 7.2 The Equilibrium Matrix

The equilibrium matrix A is the mathematical formalization of the FBD approach for a full tensegrity structure.

For each member j connecting nodes i and k, the unit vector along the member from node i to node k is:

û_j = (r_k - r_i) / |r_k - r_i|

where r_i and r_k are the position vectors of nodes i and k.

The contribution of member j to the force balance at node i is t_j × û_j, where t_j is the member force (positive for tension).

Assembling this for all members and all nodes gives the equilibrium equation:

A × t = f_ext

where:
- A is the (3n × b) equilibrium matrix
- t is the (b × 1) vector of member forces
- f_ext is the (3n × 1) vector of external forces at nodes

For a self-stress state (no external forces), A × t = 0, and t is in the null space of A.

You will use this formulation in software. Tools like MATLAB or Python with NumPy can compute the null space of A, giving you the self-stress state. This is the foundation for your tensegrity analysis.

---

## 7.3 Static Equilibrium Analysis

For a preliminary static analysis, assume the tensegrity behaves linearly about its prestressed equilibrium. Then for an applied external load ΔF at a node, the change in member forces Δt is:

Δt = A⁺ × ΔF + S × λ

where A⁺ is the pseudoinverse of A, S is the self-stress state vector, and λ is a scalar that adjusts the prestress level.

The condition for no cable to go slack is:

t_j,prestress + Δt_j ≥ 0 for all cable members j

This is the cable slack condition. If any Δt_j is sufficiently negative that it cancels the prestress tension, that cable goes slack, and the linear analysis is invalid. You must increase the prestress level until all cables remain in tension under all load cases.

---

## 7.4 Dynamic Loading

For dynamic loading (impact), the structure is not in static equilibrium. The equation of motion for the tensegrity nodal displacements u(t) is:

M × ü(t) + C × u̇(t) + K_T × u(t) = f(t)

where:
- M is the mass matrix (lumped mass at nodes from strut and cable mass contributions)
- C is the damping matrix (from material damping in cables and connections)
- K_T is the tangent stiffness matrix (which includes both material stiffness K_E and geometric stiffness K_G from prestress)
- f(t) is the time-varying external force

K_T = K_E + K_G

The geometric stiffness K_G is the contribution of prestress to structural stiffness. This is why prestress is so important: without it, a tensegrity structure has no stiffness (the cables would go slack immediately under any load because they are geometrically undeformed). With sufficient prestress, K_G provides significant stiffness even when K_E alone would not.

For your preliminary analysis, you can approximate the dynamic system as a single-degree-of-freedom (SDOF) system:

m_eff × ẍ + k_eff × x = F(t)

where m_eff is the effective mass participating in the impact mode and k_eff is the effective cage stiffness in the impact direction. You will extract these values from a modal analysis of the cage (or estimate them from geometry and prestress level in preliminary design).

---

## 7.5 Truss Approximations

In preliminary design, you approximate the tensegrity structure as a truss. All members are treated as two-force members (carrying only axial load). This is valid as long as:
1. External loads are applied only at nodes
2. Self-weight of individual members is small compared to applied forces
3. Large deformations do not significantly change the geometry

For a 300 g cage with members spanning 400 to 800 mm, the member self-weight is typically 5 to 20 g per member, which is small compared to applied loads of several hundred Newtons. The truss approximation is valid for preliminary design.

However, for struts, you must check the Euler buckling condition separately, because buckling is a bending failure that the truss model does not capture.

---

## 7.6 Pretension Analysis

The prestress level in your cage is a design variable. Too little prestress and the structure lacks stiffness and cables go slack under small loads. Too much prestress and the struts are closer to buckling at rest, before any impact load is applied.

The prestress must satisfy:

For all load cases L:
t_cable,prestress + t_cable,impact(L) ≥ 0 (no cable slack)
|t_strut,prestress| + |t_strut,impact(L)| ≤ P_cr / SF_buckling (no strut buckling)

Rearranging the first condition:

t_cable,prestress ≥ max over all L of { -t_cable,impact(L) }

This gives the minimum required prestress. The maximum prestress is bounded by the buckling condition.

You select a prestress level between these bounds, typically at 1.5 to 2 times the minimum required prestress to provide a margin against unexpected loads.
---
# SECTION 8: DESIGN MATHEMATICS
---
## 8.1 Member Sizing Approach
Member sizing follows this sequence:
1. Determine the design force in each member from the load case analysis (Section 7).
2. For tension members (cables): size based on tensile stress limit and factor of safety.
3. For compression members (struts): size based on both compressive stress limit and Euler buckling limit; the governing condition is the more restrictive.
4. Check the mass of the sized members against your 300 g budget.
5. Iterate if necessary.
---
## 8.2 Cable Sizing
For a cable carrying tension force T with required safety factor SF_cable:

The required minimum cable cross-sectional area is:

A_cable ≥ T × SF_cable / σ_u,cable

where σ_u,cable is the ultimate tensile strength of the cable material.

For UHMWPE (Dyneema SK75):
σ_u = 3600 MPa = 3,600 N/mm²

For a design tension T = 500 N and SF = 3.0:

A_cable ≥ 500 × 3.0 / 3600 = 1500 / 3600 = 0.417 mm²

The cable diameter from area:

d = √(4 × A / π) = √(4 × 0.417 / π) = √(0.531) = 0.729 mm

A commercially available cable of 1 mm diameter Dyneema has an area of 0.785 mm² and would satisfy this requirement with additional margin.

Variables:
- A_cable: required cable cross-sectional area (mm²)
- T: design tension force (N)
- SF_cable: safety factor for cable (dimensionless, typically 3.0 to 5.0 for dynamic loading)
- σ_u,cable: ultimate tensile strength of cable material (MPa)
- d: cable diameter (mm)

The safety factor for cables is higher than for rods because cables fail without warning and because cable terminations (end fittings) introduce stress concentrations that reduce effective strength. Use SF = 3.0 for preliminary sizing, increasing to SF = 4.0 if cable terminations are not carefully engineered.

Important: The rated breaking load for braided or twisted cables is given for straight pull. Bending at terminations, particularly sharp bends around small-radius pins, can reduce the effective strength by 30 to 50 percent. Your termination design must ensure bend radius exceeds the cable's minimum bend radius specification.

---

## 8.3 Rod Sizing

Rods (struts) must satisfy two conditions independently:

**Condition 1: Compressive Stress**
The compressive stress must not exceed the material's compressive strength:

σ_compressive = P / A ≤ σ_c,allowable = σ_c,material / SF_compression

For carbon fiber tube, the compressive strength σ_c is approximately 400 to 600 MPa depending on fiber orientation and resin system. Using 450 MPa and SF = 2.5:

σ_c,allowable = 450 / 2.5 = 180 MPa

For a design compressive load P = 200 N:

A_required ≥ P / σ_c,allowable = 200 / 180 = 1.11 mm²

This is a very small area, easily satisfied by any commercial tube.

**Condition 2: Euler Buckling**
The critical buckling load must exceed the design load with the buckling safety factor:

P_cr = π² × E × I / L² ≥ P × SF_buckling

Rearranging for the required second moment of area:

I_required ≥ P × SF_buckling × L² / (π² × E)

For carbon fiber tube, E = 70 GPa = 70,000 N/mm² (for a typical unidirectional wrapped tube; note this is much lower than the fiber modulus alone because the structure is a composite). For P = 200 N, SF_buckling = 3.0, L = 400 mm:

I_required ≥ 200 × 3.0 × 400² / (π² × 70,000)
I_required ≥ 200 × 3.0 × 160,000 / 690,000 (using π² ≈ 9.87, I approximate π² × 70,000 = 690,800)
I_required ≥ 96,000,000 / 690,800
I_required ≥ 139 mm⁴

For a hollow circular tube of outer diameter D and inner diameter d:

I = π × (D⁴ - d⁴) / 64

For a tube with D = 8 mm and d = 6 mm (2 mm wall thickness, 1 mm on each side):

I = π × (8⁴ - 6⁴) / 64 = π × (4096 - 1296) / 64 = π × 2800 / 64 = 137.4 mm⁴

This is just barely below the requirement of 139 mm⁴. Moving to D = 8 mm with d = 5 mm (1.5 mm wall):

I = π × (4096 - 625) / 64 = π × 3471 / 64 = 170.2 mm⁴

This satisfies the requirement. However, this increases the mass. You will iterate with actual commercial tube sizes (which come in standard diameters) to find the lightest tube that satisfies both conditions.

Variables:
- P: design compressive load (N)
- SF_buckling: safety factor against buckling (dimensionless, typically 2.5 to 3.5)
- L: strut length (m or mm, consistent with E and I)
- E: Young's modulus of strut material (MPa = N/mm²)
- I: second moment of area of strut cross-section (mm⁴)
- D: outer diameter (mm)
- d: inner diameter (mm)

---

## 8.4 Buckling Calculation Assumptions and Validity

The Euler formula assumes:
1. The column is perfectly straight before loading. Real columns have imperfections.
2. The load is perfectly axial. Real loads have eccentricities.
3. The material is linearly elastic until buckling. True for carbon fiber at stresses below the first-ply failure stress.
4. The ends are pinned (K = 1). For tensegrity struts connected to cables, this is a good approximation because the cable provides negligible rotational constraint.

To account for real-column imperfections, apply the Southwell correction or use the Perry-Robertson formula, which reduces the predicted buckling load by a factor that depends on the initial imperfection ratio. For preliminary design, use the Euler load divided by 1.2 to 1.5 as an empirical correction for imperfections:

P_cr,effective = P_cr,Euler / 1.3

This is an additional implicit safety margin beyond the SF_buckling you have already applied. This double-counting is acceptable in preliminary design; you refine it in detailed analysis.

---

## 8.5 Stress Calculations

For a tube under combined axial compression P and bending moment M (which occurs if the load has any eccentricity or if the strut is not perfectly straight):

The maximum stress at the outer fiber is:

σ_max = P / A + M × c / I

where c = D/2 is the distance from the neutral axis to the outer fiber.

This is the interaction equation for combined loading. If either term dominates, you can simplify. For tensegrity struts in ideal configuration, M = 0 and the equation reduces to simple compression.

However, during impact, the strut may be subjected to transverse forces from cable force changes. These create bending moments in addition to the axial force. Your FEA must capture this combined loading.

---

## 8.6 Strain Calculations

Strain ε is dimensionless (deformation per unit length):

ε = σ / E (Hooke's law, axial)

For a strut under compressive stress σ:

ε = σ / E

At σ = 180 MPa (allowable compressive stress) and E = 70,000 MPa:

ε = 180 / 70,000 = 0.00257 = 0.257%

This is the compressive strain at the allowable stress. The shortening of the strut is:

δ = ε × L = 0.00257 × 400 = 1.03 mm

For a 400 mm strut at allowable stress, the shortening is approximately 1 mm. This is small and does not significantly change the geometry (an assumption you must verify for very long struts or very high loads).

For cables under tension T:

ε = T / (A × E_cable)

Dyneema has a very high modulus (approximately 110 to 135 GPa for SK75). The low elongation of Dyneema under load is an advantage for a tensegrity cage because it means the cable geometry changes little from the prestressed state, which simplifies analysis.

---

## 8.7 Safety Factor Selection

Safety factors account for uncertainty in: load estimation, material strength variability, manufacturing imperfections, analysis model accuracy, and failure consequence severity.

For your project, I recommend the following safety factor structure:

**Strut compressive strength (yielding/fracture): SF = 2.5**
Justification: Carbon fiber has low material variability when well-manufactured, but the compressive strength of tubes is sensitive to manufacturing quality (fiber misalignment reduces compressive strength). A factor of 2.5 accounts for this.

**Strut buckling: SF = 3.0**
Justification: Buckling is sensitive to imperfections and dynamic load amplification. The higher factor reflects this sensitivity. Note that for dynamic loads, the effective safety factor against buckling under impact is reduced because the load is applied rapidly and the strut may not have time to buckle before the peak is passed. However, for conservative preliminary design, treat impact loads as quasi-static.

**Cable tensile strength: SF = 3.5**
Justification: Cable terminations introduce stress concentration, fatigue is a concern, and cable failure is sudden and non-repairable in the field. The higher factor provides confidence in field life.

**Energy absorption capacity: SF = 2.0**
Justification: You must be able to absorb twice the calculated design impact energy without exceeding elastic limits. This accounts for pilot errors, unexpected obstacle geometries, and estimation uncertainty in impact speed.

**Transmitted force to drone body: SF = 1.5**
Justification: The drone body failure force is well-characterized (you measure it), and the consequence of failure is loss of mission rather than injury, so a lower factor is acceptable here.

---

# SECTION 9: MATERIAL SELECTION

---

## 9.1 Material Selection Framework

You are selecting materials for two components: the compression struts and the tension cables. These have opposite requirements. Struts must resist compression and buckling; high modulus and compressive strength are primary. Cables must resist tension; high tensile strength and low mass are primary.

The key design variables for material comparison in a mass-constrained structure are specific strength and specific stiffness:

Specific strength = σ_u / ρ (strength per unit density, units: N·m/kg = m²/s²)
Specific stiffness = E / ρ (stiffness per unit density)

where ρ is material density.

These allow you to compare materials fairly on a per-unit-mass basis.

---

## 9.2 Carbon Fiber (for Struts)

Carbon fiber reinforced polymer (CFRP) composite is the primary structural material for high-performance drone cages.

Typical properties for a medium-modulus unidirectional CFRP tube:
- Density: 1.55 g/cm³ (much less than aluminum at 2.70)
- Young's Modulus (axial): 100 to 150 GPa (fiber-dominated)
- Tensile strength (axial): 1500 to 2000 MPa
- Compressive strength (axial): 400 to 700 MPa (lower due to fiber micro-buckling)
- Specific stiffness: E/ρ ≈ 65 to 100 GPa/(g/cm³)

The tube form is most practical. Commercial 3K and 6K wound carbon fiber tubes are available in standard diameters from 5 mm to 20 mm with various wall thicknesses.

Limitations:
- Compressive strength is more variable than tensile strength and depends heavily on the winding angle and resin quality
- Carbon fiber is notch-sensitive; any cut, scratch, or impact damage can significantly reduce strength
- Joints between carbon fiber and metal fittings require careful design to avoid galvanic corrosion and to manage the stress concentration at the interface
- Carbon fiber is brittle; it does not yield before fracture. Failure is sudden.

Specific properties calculation example: For a CFRP tube with E = 120 GPa and ρ = 1.55 g/cm³ = 1550 kg/m³:

Specific stiffness = 120 × 10⁹ / 1550 = 77.4 × 10⁶ m²/s² = 77.4 MN·m/kg

This is approximately 4 times that of steel and 3 times that of aluminum.

---

## 9.3 Aluminum (for Struts or Connectors)

Aluminum alloy 7075-T6 is the standard high-strength aerospace aluminum.

Properties:
- Density: 2.80 g/cm³
- Young's Modulus: 71 GPa
- Tensile strength: 572 MPa
- Compressive strength: similar to tensile for ductile metal
- Specific stiffness: 71 / 2.80 = 25.4 GPa/(g/cm³)

Aluminum is much heavier than CFRP for the same stiffness. However, it has several advantages: machinability (easy to make precise connectors), ductility (does not fail catastrophically in overload, it deforms), availability, and repairability.

For your cage struts, aluminum is not competitive with carbon fiber on a specific stiffness or specific strength basis. However, aluminum is the correct choice for connectors: the small, geometrically complex end fittings where cables attach to struts. These parts have complex stress states that are difficult to realize in carbon fiber but straightforward to machine in aluminum.

Anodized 7075-T6 aluminum provides good corrosion resistance in the pipeline environment.

---

## 9.4 Titanium (Grade 5, Ti-6Al-4V)

Properties:
- Density: 4.43 g/cm³
- Young's Modulus: 114 GPa
- Tensile strength: 950 MPa
- Specific stiffness: 114 / 4.43 = 25.7 GPa/(g/cm³)

Titanium has similar specific stiffness to aluminum but much higher specific strength. It also has excellent corrosion resistance and fatigue performance.

For cage struts, titanium is competitive with aluminum but not with CFRP. Its primary application in your cage would be for highly loaded connectors where aluminum is not strong enough, or for springs and pretension adjustment hardware.

Cost: Titanium is expensive, approximately 5 to 10 times the material cost of aluminum. For research hardware, this is acceptable. For production hardware, it pushes cost significantly.

---

## 9.5 Fiberglass (as an Alternative to CFRP)

Properties:
- Density: 1.80 to 2.0 g/cm³
- Young's Modulus: 20 to 45 GPa (much lower than CFRP)
- Tensile strength: 400 to 900 MPa
- Specific stiffness: 20 to 25 GPa/(g/cm³) (much lower than CFRP)

Fiberglass is significantly inferior to carbon fiber in specific stiffness. For the same buckling resistance, a fiberglass strut must have a much larger second moment of area, which means a larger diameter and more mass.

Fiberglass does have one useful property for your application: it is not electrically conductive. In an environment with electronic sensors, carbon fiber can potentially cause electromagnetic interference due to its conductivity. Fiberglass eliminates this concern.

However, for a mass-constrained cage design, fiberglass will likely not satisfy the structural requirements within the 300 g budget. Use CFRP for structural members.

---

## 9.6 UHMWPE (Dyneema) Cables

Ultra-High Molecular Weight Polyethylene, commercially known as Dyneema (DSM) or Spectra (Honeywell), is the highest-specific-strength fiber commercially available.

Properties (Dyneema SK75):
- Density: 0.97 g/cm³ (floats in water)
- Young's Modulus: 110 to 135 GPa
- Tensile strength: 3500 to 3600 MPa
- Specific strength: 3500 / 0.97 ≈ 3600 MPa/(g/cm³) = approximately 3700 kN·m/kg

Compare with high-tensile steel wire rope: density 7.8 g/cm³, tensile strength 2000 MPa, specific strength 256 kN·m/kg. Dyneema is 14 times stronger per unit mass.

Advantages:
- Lowest mass per unit tensile capacity of any commercial cable
- High modulus means low elongation under load (stiff cable network)
- Excellent fatigue resistance in straight tension
- Good chemical resistance to oils, fuels, and mild acids

Disadvantages:
- Low melting point (approximately 130 to 147°C). In a fire or near hot pipe surfaces, Dyneema could melt.
- Poor UV resistance over long term (not relevant inside a pipeline)
- Difficult to splice or terminate without special equipment; requires proper swaged or molded end fittings
- Poor performance in sharp bending at terminations (stress concentration greatly reduces effective strength)

For termination, the industry standard is spliced loops (covered by a thimble) or injection-molded end fittings. Avoid mechanical crimping of Dyneema without proper dies and tooling; incorrect crimping is a common cause of premature failure.

---

## 9.7 Kevlar Cables

Kevlar (aramid fiber, DuPont) is another high-performance cable material.

Properties:
- Density: 1.44 g/cm³
- Young's Modulus: 70 to 125 GPa
- Tensile strength: 2800 to 3600 MPa (fiber); cable form is lower due to lay and construction
- Specific strength: approximately 2000 kN·m/kg

Kevlar vs. Dyneema trade-off:
Dyneema is lighter and stronger per unit mass. Kevlar has better resistance to cutting and abrasion (it is the material in body armor). In a pipeline environment where cables may contact sharp pipe features or weld rings, Kevlar's abrasion resistance is a meaningful advantage.

However, Kevlar absorbs moisture and degrades in UV light. For inside a pipeline, moisture absorption is a concern over long service life. Moisture absorption reduces tensile strength by approximately 5 percent, which is modest.

The recommendation: Use Dyneema for primary load-carrying cables where weight is critical. Consider Kevlar for cables in locations where abrasion contact with pipe wall features is likely.

---

## 9.8 Trade Study Matrix

For strut material selection, compare using specific stiffness (because buckling is governed by E/ρ) and specific compressive strength:

Material | ρ (g/cm³) | E (GPa) | E/ρ (GPa·cm³/g) | σ_c (MPa) | σ_c/ρ
CFRP tube | 1.55 | 120 | 77.4 | 500 | 323
Al 7075-T6 | 2.80 | 71 | 25.4 | 500 | 179
Ti-6Al-4V | 4.43 | 114 | 25.7 | 880 | 199
Fiberglass | 1.90 | 25 | 13.2 | 300 | 158

CFRP is the clear winner for strut material. The only reason to deviate is cost, repairability, or manufacturing complexity.

For cable material selection, compare using specific tensile strength:

Material | ρ (g/cm³) | σ_u (MPa) | σ_u/ρ (MPa·cm³/g)
Dyneema SK75 | 0.97 | 3600 | 3711
Kevlar 49 | 1.44 | 2800 | 1944
PBO (Zylon) | 1.54 | 5800 | 3766
Steel 1×19 | 7.80 | 1600 | 205

Dyneema is the clear winner for tensile efficiency. PBO (Zylon) is marginally better in specific strength but is very expensive and degrades rapidly in UV light (irrelevant inside a pipe) and moisture, which is relevant.

**Final material selection:**
- Struts: Medium-modulus carbon fiber tube (standard wound CFRP tube)
- Cables: Dyneema SK75 braided cord
- Connectors: Anodized aluminum 7075-T6
- Pretension adjustment hardware: Stainless steel barrel adjusters or aluminum turnbuckles

---

# SECTION 10: TENSEGRITY-SPECIFIC ANALYSIS

---

## 10.1 Prestress Design

The prestress level t₀ (the cable tension in the self-stressed rest state) is a design variable that controls the cage stiffness, stability, and impact response.

From Section 7.6, the minimum required prestress in any cable is:

t₀,min ≥ max over all load cases { -Δt_cable,impact }

where Δt_cable,impact is the change in cable tension due to an impact load (which can be negative, meaning the cable tension decreases).

The maximum allowed prestress is bounded by the strut buckling condition:

t₀,max ≤ (P_cr - P_strut,impact) / (P_cr contribution per unit prestress)

In practice, for a preliminary design, you set the prestress level at a value that gives the cage its desired stiffness. The effective cage stiffness k_eff in the impact direction is related to the prestress level and the geometry of the cable network:

k_eff ≈ (N_cables × t₀ × sin²(α)) / L_cable

where N_cables is the number of cables contributing to resistance in the impact direction, α is the angle each cable makes with the impact direction, and L_cable is the cable length.

This is a geometric approximation that becomes more accurate as you add more cables. It tells you that higher prestress → higher cage stiffness → shorter contact duration → higher peak force. There is an optimal prestress level that minimizes peak transmitted force to the drone while keeping cables in tension. Finding this optimum requires parametric analysis in your simulation.

---

## 10.2 Stability Criteria

For your tensegrity cage to be stable, the total stiffness matrix K_T must be positive definite (all eigenvalues positive) when evaluated at the prestressed rest configuration.

K_T = K_E + K_G

The elastic stiffness K_E is always positive definite for a structure with members under load. The geometric stiffness K_G can be positive or negative:
- For cable members in tension: positive contribution to K_G (stabilizing)
- For strut members in compression: negative contribution to K_G (destabilizing)

Stability requires that the positive contributions from cables exceed the negative contributions from struts. This is why sufficient prestress is necessary: the prestress loads the cables in tension, building up their positive K_G contribution to overcome the negative K_G from compressed struts.

In practice, you verify stability using software by computing the eigenvalues of K_T and confirming all are positive. If any eigenvalue is zero or negative, the structure is unstable or on the verge of instability, and you must redesign (increase prestress or adjust topology).

---

## 10.3 Modal Behavior

A modal analysis finds the natural frequencies and mode shapes of the cage structure. These are the frequencies at which the cage will vibrate freely, and the shapes of those vibrations.

From the eigenvalue problem:

(K_T - ω² × M) × φ = 0

where ω is the angular frequency (radians per second) and φ is the mode shape vector.

The natural frequency in Hz is f = ω / (2π).

For your cage, the first few modes are typically:
- Mode 1: overall swaying of the cage (low frequency, corresponds to the mechanisms being stiffened by prestress)
- Mode 2 and 3: rotation of the cage about two horizontal axes
- Mode 4 onwards: local deformation modes, breathing modes, cable vibration

The rotor forcing frequency is:

f_rotor = RPM / 60

For a quadcopter rotor at typical operating RPM of 6000 to 12,000 RPM:

f_rotor = 6000 / 60 = 100 Hz to 12000 / 60 = 200 Hz

Your cage natural frequencies must not coincide with f_rotor or its first few harmonics (2×, 3×) to avoid resonance amplification. If they do, redesign by adjusting cable prestress (which changes K_G and therefore the frequencies) or by adding damping.

---

## 10.4 Vibration Response

During normal flight, the rotors produce a periodic forcing that excites the cage structure. The steady-state amplitude of vibration at a forcing frequency f near a natural frequency f_n is:

X = F₀ / k × 1 / √((1 - r²)² + (2ζr)²)

where r = f/f_n is the frequency ratio and ζ is the damping ratio.

Variables:
- X: amplitude of vibration at the forcing frequency (m)
- F₀: amplitude of the forcing force (N)
- k: structural stiffness (N/m)
- r: frequency ratio (f/f_n)
- ζ: damping ratio (dimensionless)

At resonance (r = 1):

X = F₀ / (2 × ζ × k)

For lightly damped tensegrity structures, ζ ≈ 0.02 to 0.05 (2 to 5 percent critical damping). At ζ = 0.03 and resonance:

X = F₀ / (0.06 × k)

This amplification factor of 1/(2ζ) = 16.7 means the resonant amplitude is 16.7 times the static deflection under the same force. You must ensure your cage natural frequencies are sufficiently separated from rotor harmonics to avoid this.

A conservative design target is to ensure that no cage natural frequency is within ±20 percent of any rotor harmonic up to the 3rd harmonic.

---

## 10.5 Energy Distribution During Impact

When the cage contacts a wall, the kinetic energy of the drone is redistributed into strain energy throughout the tensegrity structure. The distribution is not uniform.

Members closest to the contact point experience the largest force changes and store the most energy. Members farther away store progressively less energy due to the attenuation of forces through the cable network.

The strain energy stored in a member of cross-sectional area A, length L, force T, and Young's modulus E is:

U_member = T² × L / (2 × A × E)

The total strain energy is:

U_total = Σ over all members of (T² × L / (2 × A × E))

This must equal the energy absorbed by the structure (which is the portion of kinetic energy not returned as rebound kinetic energy):

U_total = E_absorbed = KE × (1 - e²)

You can verify your design by:
1. Computing the member forces under the design impact load (from your equilibrium analysis or FEA)
2. Computing the strain energy in each member
3. Summing to get the total strain energy
4. Comparing with the required E_absorbed

If U_total < E_absorbed, the structure cannot absorb the required energy elastically and some member will reach its failure stress. You must either increase member sizes, increase the number of members, or accept plastic deformation.

---

# SECTION 11: REASONABLE ENGINEERING ASSUMPTIONS

---

## 11.1 Assumptions in Impact Mechanics

**Assumption 1: The pipe wall is rigid.**
Justification: Steel pipe walls of 4-inch diameter with appropriate wall thickness (schedule 40 steel pipe has approximately 6 mm wall thickness) have an out-of-plane stiffness several orders of magnitude higher than the cage stiffness. For a 4-foot (1219 mm) diameter pipe, the pipe wall stiffness to lateral deformation is very high.
Consequence if wrong: If the pipe wall is thin or locally damaged, it will deflect during impact, which extends the contact duration, reduces the peak force, and reduces the energy absorbed by the cage. This is actually favorable (lower cage loading), so the rigid wall assumption is conservative. Keep it.

**Assumption 2: Impact is purely translational (no rotation of the drone during impact).**
Justification: For a drone approaching a wall along its velocity vector with CG at the cage center, the moment about the CG due to the contact force is small. This is valid if the CG is close to the geometric center of the cage.
Consequence if wrong: If the CG is significantly offset from the cage center, the contact force creates a moment about the CG, causing the drone to pitch or roll during impact. This changes the cable force distribution and can cause unexpected cable slack or strut overloading. Keep the drone CG as close to the cage center as possible.

**Assumption 3: The half-sine force pulse model is valid for contact dynamics.**
Justification: For a linear elastic impactor hitting a rigid wall, the contact force follows a half-sine pulse. Tensegrity structures are nonlinear, so the actual pulse shape differs. The half-sine model gives a reasonable first estimate.
Consequence if wrong: If the actual peak force is higher than predicted (which can happen if the cage stiffens rapidly due to geometric nonlinearity), your safety factors may be insufficient. Validate with explicit impact simulation.

**Assumption 4: Coefficient of restitution e = 0.7.**
Justification: This is a typical value for elastic polymer-and-composite structures impacting hard walls. The actual value depends on geometry, material damping, and impact speed.
Consequence if wrong: If e is lower (more energy absorbed, less rebound), the drone does not bounce as hard, which is actually safer. The transmitted force calculation using e = 0.7 is approximately correct for the impulse but may slightly overestimate the peak force. If e is higher, the drone rebounds harder and the cage must absorb less energy, but the impulse is higher.

---

## 11.2 Assumptions in Structural Analysis

**Assumption 5: Linear elastic material behavior.**
Justification: All materials are selected to remain within their elastic range under design loads. Safety factors ensure no yielding or permanent deformation.
Consequence if wrong: If any member reaches its yield point (or fractures, for CFRP), the analysis is invalid beyond that point. The structure may fail before the calculated load.

**Assumption 6: Members are two-force (pure axial loading).**
Justification: External loads are applied at nodes, member self-weight is small.
Consequence if wrong: If loads are applied between nodes (e.g., if a pipe protrusion strikes a strut mid-length), the strut experiences bending in addition to axial compression. The combined stress state is more severe. Design your struts to be able to tolerate some bending (consider the interaction equation σ_axial/σ_allowable + σ_bending/σ_allowable ≤ 1.0 for a quick check).

**Assumption 7: Cables have negligible bending stiffness.**
Justification: Flexible cables with low diameter-to-length ratios transmit negligible bending moment.
Consequence if wrong: Thick cables or cable segments with very short lengths do carry some bending. This is negligible for typical cage cables (1 mm diameter over 300 mm length).

---

## 11.3 Assumptions in Material Properties

**Assumption 8: Material properties are nominal and isotropic where assumed.**
Justification: You are using catalog values.
Consequence if wrong: CFRP is strongly anisotropic. A tube wound at ±45 degrees has very different axial vs. transverse properties than the datasheet implies if you incorrectly interpret which direction the property applies to. Always confirm that the datasheet property (usually axial tensile) applies to your loading direction (usually axial compression for struts). Compressive strength is typically 60 to 70 percent of tensile strength for CFRP, and this must be explicitly used.

---

# SECTION 12: EXAMPLE FULL DESIGN

---

## 12.1 Drone Parameters (Confirmed for This Example)

- Total drone mass (with battery, payload): 2.5 kg
- Cage mass allocation: 300 g
- Total system mass: 2.8 kg (round to 3.0 kg for calculations)
- Motor-to-motor diagonal: 450 mm
- Propeller diameter: 238.76 mm (9.4 in)
- Propeller tip-to-tip diagonal: 450 + 238.76 = 688.76 mm
- Maximum collision speed: 4 m/s
- Maximum expected drop height: I will assume 1.0 m for this example

---

## 12.2 Cage Geometry Selection

**Step 1: Determine minimum cage inner clearance.**

The propeller disc sweeps a circle of 238.76 mm radius from each motor. The outermost rotor tips are at:
- Diagonal from cage center: 450/2 + 238.76/2 = 225 + 119.38 = 344.38 mm from cage center

Add propeller flex margin of 8 mm: 352 mm from cage center.

The cage inner radius must exceed 352 mm. The cage inner diameter must exceed 704 mm.

Add cage deformation clearance: I calculated in Section 5.7 that the maximum cage deformation under a 4 m/s impact is approximately 75 mm. So the total inner radius must be:

352 + 75 = 427 mm from cage center

Cage inner diameter ≥ 854 mm.

I select a cage outer diameter of 900 mm (outer member centerline), which gives approximately 900/2 - cage member radius ≈ 445 mm inner clear radius.

Check: 445 mm > 427 mm. Clearance = 18 mm remaining after maximum deformation. This is tight. I can accept it for a first iteration but will increase to 950 mm outer diameter in the next iteration if simulation confirms the 75 mm deformation estimate.

**Step 2: Select tensegrity topology.**

For a quadcopter with fourfold symmetry, I select a 6-strut tensegrity based on an expanded octahedron topology modified for a spherical cage form. This topology has:
- 6 struts, each approximately 600 to 700 mm in length
- 12 main cables (the octahedron edges)
- 12 additional cables (the equatorial cross-bracing cables)
- 24 cables total

This topology provides approximately equilateral triangulation of the cage surface, which gives uniform contact point distribution. It has 4 nodes at the equator and 2 nodes at the top and bottom poles.

However, a 6-strut spherical tensegrity has limited aerodynamic openness at the equator where the propellers are. I modify the topology to use a prismatic form with additional equatorial bracing:

**Modified Cage Architecture:**
- 8 nodes total: 4 at equatorial plane (at quadcopter arm tips) and 4 additional nodes at ±45° elevation
- I increase to 12 nodes and 8 struts to improve structural redundancy and reduce individual strut loads, modifying to a denser topology
- 24 main cables + 12 equatorial cables = 36 cables total

This is a more complex structure but gives better protection and redundancy.

For the purpose of this worked example, I will use the simpler 6-strut expanded octahedron to keep the mathematics tractable. In practice you would optimize the topology in software.

---

## 12.3 Impact Force Calculation

**Scenario: Head-on wall collision at 4 m/s**

Total system mass: m = 3.0 kg
Collision velocity: v = 4 m/s
Coefficient of restitution: e = 0.70 (assumed)
Contact duration: Δt = 0.05 s (assumed, to be validated)

Step 1: Kinetic energy

KE = ½ × 3.0 × 4² = 24 J

Step 2: Impulse

J = m × v × (1 + e) = 3.0 × 4 × 1.70 = 20.4 N·s

Step 3: Peak force (half-sine pulse)

F_peak = (π/2) × J / Δt = 1.5708 × 20.4 / 0.05 = 1.5708 × 408 = 641 N

Step 4: Design force with load factor 1.5

F_design = 641 × 1.5 = 962 N

Step 5: Energy absorbed by cage

E_absorbed = KE × (1 - e²) = 24 × (1 - 0.49) = 24 × 0.51 = 12.24 J

Step 6: Cage maximum deformation (using linear spring model)

k_cage_estimate = F_peak / δ_max, and from energy: (1/2) × k × δ² = E_absorbed

From these two equations:
δ_max = 2 × E_absorbed / F_peak = 2 × 12.24 / 641 = 0.0382 m = 38.2 mm

Wait — I used e = 0.7 for energy absorbed but then used the half-sine model for peak force. Let me reconcile. The half-sine peak force model gives F_peak in terms of impulse and duration. The energy absorbed should be:

E_absorbed = (1/2) × F_peak × δ_max (for a linear spring)

Substituting F_peak = 641 N:

δ_max = 2 × E_absorbed / F_peak = 2 × 12.24 / 641 = 38.2 mm

But I estimated 75 mm earlier. The discrepancy arises because I used the full kinetic energy (24 J) in the 75 mm calculation, not just the absorbed portion (12.24 J). Let me redo:

Corrected cage stiffness estimate: k = F_peak / δ_max (at peak)
From energy: (1/2) × k × δ_max² = E_absorbed = 12.24 J
And: F_peak = k × δ_max = 641 N

From the two equations:
δ_max = 2 × E_absorbed / F_peak = 2 × 12.24 / 641 = 0.0382 m ≈ 38 mm
k = F_peak / δ_max = 641 / 0.0382 = 16,780 N/m ≈ 16.8 kN/m

This is your required cage stiffness: approximately 17 kN/m in the impact direction.

Check deceleration:

a_peak = F_peak / m = 641 / 3.0 = 213.7 m/s² ≈ 21.8 g

Check contact duration consistency:

Δt = π × √(m / k) = π × √(3.0 / 16,780) = π × √(0.0001788) = π × 0.01337 = 0.0420 s

This is close to my assumed 0.05 s. Iterate with Δt = 0.042 s:

F_peak = (π/2) × 20.4 / 0.042 = 763 N
δ_max = 2 × 12.24 / 763 = 32.1 mm
k = 763 / 0.0321 = 23,770 N/m
Δt_new = π × √(3.0 / 23,770) = π × 0.01123 = 0.0353 s

Iterate again with Δt = 0.035 s:

F_peak = (π/2) × 20.4 / 0.035 = 915 N
δ_max = 2 × 12.24 / 915 = 26.8 mm
k = 915 / 0.0268 = 34,140 N/m
Δt_new = π × √(3.0 / 34,140) = π × 0.00938 = 0.0295 s

The iteration is converging. After a few more iterations it will stabilize at approximately Δt ≈ 0.025 to 0.030 s, F_peak ≈ 1100 to 1300 N, δ_max ≈ 20 to 25 mm. This is a natural consequence of the coupled equations.

The key lesson: the initial assumed Δt significantly affects the predicted force. In practice, you determine Δt from the cage stiffness, which comes from detailed structural analysis or testing. This is why the preliminary estimate is used only for initial sizing and must be validated by simulation.

For this example, I will proceed with a design contact duration of 0.030 s, giving:

F_peak = (π/2) × 20.4 / 0.030 = 1068 N
F_design = 1068 × 1.5 = 1602 N

Design each cage member for a load consistent with 1602 N applied at the contact node and distributed through the cable network.

---

## 12.4 Vertical Drop Load Case

Drop height h = 1.0 m:

v_drop = √(2 × 9.81 × 1.0) = 4.43 m/s

KE_drop = ½ × 3.0 × 4.43² = 29.4 J

This is higher than the horizontal collision at 4 m/s (24 J). The drop case governs at 1.0 m drop height.

Note: The drop scenario has the drone falling through the pipe. At terminal velocity in pipe-restricted air (rotor downwash is constrained), the effective descent speed may be higher than free-fall estimates for short drop heights because the drone may be descending under power or in a controlled crash scenario. For a worst case, assume the drone is descending at full throttle in one direction and a motor fails mid-descent, causing rapid loss of altitude. In this case:

v_effective = v_descent_at_failure + v_freefall_to_impact

This scenario requires knowing the drone's maximum controlled descent rate and the distance from motor failure to impact. For preliminary design, bound this by using h = 1.5 m in the drop calculation:

v_drop = √(2 × 9.81 × 1.5) = 5.42 m/s
KE_drop = ½ × 3.0 × 5.42² = 44.2 J

This 44.2 J becomes the governing energy case. Your cage must absorb up to approximately 22 J (at e = 0.7) elastically without failure.

---

## 12.5 Strut Sizing for This Example

I will size the struts for the compressive force generated by the impact load case.

For a 6-strut expanded octahedron cage, the impact load is shared among the struts. For a load applied at one node, the primary load path goes through the 2 or 3 struts that are connected to that node. In a 6-strut structure with 12 nodes, the force per strut under a 1602 N impact at one node is approximately:

P_strut_estimate = F_design / 3 × (geometric factor)

The geometric factor accounts for the angle the strut makes with the load direction. For a strut at 30 degrees from the load direction:

P_strut = F_design × cos(30°) / number_of_struts_sharing_load

For preliminary sizing, I conservatively assume the worst-case strut carries:

P_strut_design = 0.5 × F_design = 0.5 × 1602 = 801 N

This is conservative because it assumes two-thirds of the load goes through one strut. You will refine this from the equilibrium matrix analysis.

Strut length (estimated from cage geometry): For an outer diameter of 900 mm with 6 struts on an octahedron, the strut length is approximately:

L_strut ≈ 0.707 × R_cage = 0.707 × 450 = 318 mm

Actually for an expanded octahedron, the strut length is closer to:

L_strut ≈ 0.816 × R_cage = 0.816 × 450 = 367 mm

I will use L = 400 mm for conservatism.

Required second moment of area for buckling (SF = 3.0):

I_required = P_strut_design × SF_buckling × L² / (π² × E)
I_required = 801 × 3.0 × 400² / (9.87 × 70,000)
I_required = 801 × 3.0 × 160,000 / 691,000 (using π² × E = 9.87 × 70,000 = 690,900)
I_required = 384,480,000 / 690,900
I_required = 556.5 mm⁴

This is significantly higher than the preliminary example in Section 8.3 because the design force is higher.

For a carbon fiber tube with I = 556.5 mm⁴:

Using I = π × (D⁴ - d⁴) / 64, find D and d.

Try D = 12 mm, d = 9 mm (1.5 mm wall):

I = π × (12⁴ - 9⁴) / 64 = π × (20736 - 6561) / 64 = π × 14175 / 64 = 695.8 mm⁴

This exceeds 556.5 mm⁴. The 12 mm OD × 1.5 mm wall tube is adequate for buckling.

Check compressive stress (Condition 1):

Area = π × (D² - d²) / 4 = π × (144 - 81) / 4 = π × 63 / 4 = 49.5 mm²

σ_compressive = P / A = 801 / 49.5 = 16.2 MPa

Allowable = 500 / 2.5 = 200 MPa (CFRP compressive strength 500 MPa, SF = 2.5)

16.2 MPa << 200 MPa. Stress is fine. Buckling governs, as is typical for long, slender members.

**Mass of one strut (12 mm OD × 9 mm ID × 400 mm long):**

Volume = A × L = 49.5 × 400 = 19,800 mm³ = 19.8 cm³

Mass = ρ × V = 1.55 g/cm³ × 19.8 cm³ = 30.7 g per strut

For 6 struts: 6 × 30.7 = 184 g

---

## 12.6 Cable Sizing for This Example

From the load analysis, the maximum cable tension under impact load is:

t_cable,max = t₀ (prestress) + Δt (impact)

Estimate: The change in cable tension during impact is on the order of the impact force at the node distributed through the cable network. For a 6-strut tensegrity with 24 cables, the maximum tension change in any cable under a 1602 N impact is approximately:

Δt_cable_max ≈ F_design / (N_cables_active × cos(θ)) 

For N_cables_active = 6 cables contributing to resistance in the impact direction, θ = 45 degrees:

Δt_cable_max ≈ 1602 / (6 × cos(45°)) = 1602 / (6 × 0.707) = 1602 / 4.24 = 378 N

The prestress t₀ must be such that no cable goes slack on the far side. On the far side from the impact, the impact tends to reduce cable tension. In a symmetric structure, the reduction on the far side equals the increase on the near side (approximately). So:

t₀,min = Δt_cable_max = 378 N

Set prestress at 1.5 × minimum:

t₀ = 1.5 × 378 = 567 N

Maximum cable tension:

t_cable,max = t₀ + Δt_cable_max = 567 + 378 = 945 N

Required cable area (using Dyneema SK75, σ_u = 3600 MPa, SF = 3.5):

A_cable = t_cable,max × SF / σ_u = 945 × 3.5 / 3600 = 3307.5 / 3600 = 0.919 mm²

Cable diameter:

d_cable = √(4 × A / π) = √(4 × 0.919 / π) = √(1.17) = 1.08 mm

Use 1.5 mm diameter Dyneema SK75, which has an area of approximately 1.77 mm² and is commercially available. This provides additional margin.

Breaking load of 1.5 mm Dyneema SK75 (approximate, from manufacturer data): approximately 4100 to 4500 N.

Safety factor check: 4100 / 945 = 4.34. Comfortably above the required 3.5. Good.

**Mass of cables (24 cables, each approximately 500 mm long):**

Cable linear density for 1.5 mm Dyneema: approximately 0.00087 g/mm (0.87 g/m for 1.5 mm)

Strictly, linear density = ρ × A = 0.97 g/cm³ × 1.77 mm² = 0.97 g/cm³ × 0.0177 cm² = 0.01717 g/cm = 0.1717 g/m

Wait, let me redo this properly. ρ = 0.97 g/cm³ = 0.97 × 10⁻³ g/mm³. A = 1.77 mm².

Linear density = ρ × A = 0.97 × 10⁻³ × 1.77 = 1.72 × 10⁻³ g/mm = 1.72 g/m

Total cable length = 24 cables × 500 mm average = 12,000 mm = 12 m

Total cable mass = 1.72 × 12 = 20.6 g

---

## 12.7 Connector Mass Estimate

Aluminum connectors at each of the 12 nodes (for the 6-strut structure). Each connector must accommodate 1 strut end and 3 to 4 cable terminations.

A small machined aluminum bracket: approximately 5 g per node (for anodized 7075-T6 aluminum)

Total connector mass: 12 × 5 = 60 g

---

## 12.8 Total Cage Mass

Struts: 184 g
Cables: 21 g
Connectors: 60 g
Miscellaneous (cable terminations, fasteners, cable tensioners): 20 g (estimate)

Total: 285 g

This is within the 300 g limit. The margin is 15 g, which is tight. In practice, the actual mass will vary from calculations due to manufacturing realities. I would target a design mass of 280 g and build in a 20 g manufacturing contingency.

If actual mass comes in over 300 g, the first reduction strategy is to:
1. Reduce strut diameter from 12 mm to 10 mm (saves approximately 30 g) and compensate by increasing cable prestress to improve stiffness
2. Use thinner cable (1.2 mm instead of 1.5 mm) where not at maximum tension (saves approximately 8 g)

---

## 12.9 Safety Factor Summary for This Example

Strut vs. buckling: (695.8 / 556.5) × (P_cr_actual / P_strut_design) = structural margin of 1.25 beyond SF = 3.0, giving total effective SF against buckling ≈ 3.75
Strut vs. stress: 200 / 16.2 = 12.3 (extremely conservative; stress does not govern)
Cable vs. rupture: 4100 / 945 = 4.34 (exceeds required SF = 3.5)
Energy absorption: Need to verify from FEA

---

# SECTION 13: SIMULATION PREPARATION

---

## 13.1 What to Validate with FEA

Finite element analysis validates the assumptions made in your hand calculations. For a tensegrity cage, the key FEA validations are:

**Validation 1: Eigenvalue buckling analysis**
Objective: Find the first buckling mode and confirm it occurs at a load higher than P_design × SF_buckling.
Software: Any FEA package (ANSYS, Abaqus, NX Nastran) with beam and cable elements.
Model: Beam elements for struts, truss or cable elements for cables, initial strain applied to cables to model prestress.
Expected outcome: First buckling mode load ≥ P_design × 3.0, occurring in the strut that carries maximum compression.

**Validation 2: Static nonlinear analysis (prestress + external load)**
Objective: Confirm that no cable goes slack and no strut exceeds allowable stress under each load case, accounting for geometric nonlinearity.
Parameters to input: Prestress level (applied as initial strain in cables), external impact force as equivalent static load with load factor applied.
Expected outcome: All cable forces positive (tension), all strut forces below allowable.

**Validation 3: Modal analysis**
Objective: Find cage natural frequencies and confirm separation from rotor frequencies.
Model: Full cage with mass properties of drone lumped at center node.
Expected outcome: First three natural frequencies plotted against rotor harmonics; confirm no frequencies coincide within ±20 percent.

**Validation 4: Energy absorption verification**
Objective: Confirm the cage can absorb E_absorbed = 12.24 J (from Section 12.3) elastically.
Method: Apply displacement to the impact node corresponding to δ_max and integrate the force-displacement curve; area under the curve equals the strain energy stored.
Expected outcome: Strain energy at δ_max ≥ E_absorbed without any member failure.

---

## 13.2 Multibody Dynamics Simulation

Multibody dynamics (MBD) simulation treats the drone as a rigid body and the cage as a flexible structure connected to it.

Key parameters:
- Drone mass and inertia tensor (from physical measurements)
- Cage stiffness properties (from FEA)
- Contact model between cage and wall (Hertzian contact or penalty method)
- Coefficient of restitution (initially assumed, validated by comparison with experiment)

The MBD simulation predicts:
- Time history of impact force
- Time history of drone acceleration
- Cage deformation during impact
- Rebound trajectory

This is more accurate than the SDOF model used in hand calculations because it captures the spatial distribution of forces and the rotational dynamics of the drone during impact.

Software tools: MSC Adams, Simpack, or even a custom Python simulation using a rigid-body dynamics library with a spring-damper contact model.

---

## 13.3 Explicit Impact Simulation

Explicit time integration (as opposed to implicit) is used for very short, high-rate events like impact. Implicit FEA assumes quasi-static behavior; explicit FEA integrates the equations of motion forward in small time steps.

For your cage impact:
- The contact duration is approximately 30 ms
- An explicit simulation with 10,000 time steps would use Δt = 3 microseconds per step

Key settings:
- Element type: Beam elements for struts, truss elements for cables with tension-only flag
- Contact definition: Surface-to-node contact between cage outer surface and rigid wall
- Initial conditions: Cage impacting wall at v = 4 m/s
- Output requests: Contact force, node displacements, element stresses, strain energy

Software: Abaqus/Explicit, LS-DYNA, RADIOSS

What to look for:
- Peak contact force vs. hand calculation estimate (should agree within 30 percent)
- Maximum cage deformation vs. clearance requirement (must be ≤ available clearance)
- Member stress peaks vs. allowable (must include SF)
- Cable tension vs. zero (flag any slack cable events)

---

## 13.4 Parameters to Validate Against Physical Testing

Before final design sign-off, conduct physical testing:

**Drop test (Section 6.2 scenario):** Drop the caged drone from a defined height onto a steel curved surface (a section of 4-foot diameter steel pipe). Measure cage deformation (high-speed camera) and transmitted acceleration (IMU in the drone). Compare with simulation predictions.

**Wall impact test:** Propel the drone toward a wall at a defined speed using a controlled launch rig. Measure impact force with a load cell in the wall and transmitted acceleration with the drone IMU.

**Fatigue test:** Subject the cage to 20,000 impact cycles at 50 percent of the design impact energy (representing grazing contacts). Inspect for cable fraying, connector loosening, or strut damage.

---

# SECTION 14: ENGINEERING WORKFLOW

---

## 14.1 Complete Design Workflow

The complete design workflow from mission requirements to manufactured cage is as follows.

**Phase 1: Requirements (Section 1)**
Define mission environment in detail. Identify all collision scenarios. Set quantitative performance metrics. This phase produces the mission requirements document.

**Phase 2: Measurements (Section 4)**
Measure all drone parameters. Weigh the drone, battery, and payload separately. Measure CG location. Measure motor-to-motor span and verify propeller diameter. Identify drone body damage threshold by testing or analysis. This phase produces a drone parameter data sheet.

**Phase 3: Impact Load Calculation (Sections 5 and 6)**
Calculate kinetic energy for each scenario. Calculate impulse and peak force. Establish a load case table with load factors applied. This phase produces the design load envelope.

**Phase 4: Cage Geometry Selection (Section 3)**
Select topology. Compute cage inner diameter requirement (rotor tip-to-tip + propeller flex + deformation clearance). Select outer diameter. Choose number of struts and cables. This phase produces the cage topology and nominal geometry.

**Phase 5: Structural Analysis (Sections 7 and 8)**
Build the equilibrium matrix. Find the self-stress state. Apply each load case and find member forces. Size members for strength, buckling, and mass. Verify that all cable tensions remain positive under all load cases. Verify total mass is within budget. Iterate as needed. This phase produces member sizes and prestress level.

**Phase 6: Material Selection (Section 9)**
Confirm material selection against the requirements. Source commercial materials. Verify availability and cost. This phase produces a materials list.

**Phase 7: Connector Design**
Design the node connectors that join strut ends to cables. Stress-analyze each connector. This is detailed design work typically done in CAD and verified by FEA.

**Phase 8: FEA Validation (Section 13)**
Build the full FEA model. Run eigenvalue buckling, static nonlinear, modal, and explicit impact analyses. Compare with hand calculations. Revise design if necessary. This phase validates the structural design.

**Phase 9: Detailed CAD and Drawing**
Model the final cage in CAD. Generate manufacturing drawings. Define tolerances (particularly for node geometry, which affects pretension). Define assembly procedure and pretension levels.

**Phase 10: Prototype Fabrication**
Fabricate the cage. Measure actual mass and compare with predicted. Assemble per the drawing procedure. Set pretension using calibrated torque wrenches or strain gauges on cables.

**Phase 11: Physical Testing (Section 13.4)**
Conduct drop tests, wall impact tests, and fatigue tests. Compare with simulation predictions. If results diverge significantly, revise the model and repeat.

**Phase 12: Mission Qualification**
Conduct full-mission simulation testing in a representative pipe section. Verify that the drone can complete a realistic inspection mission without cage failure.

---

## 14.2 Calculation Sequence

When you sit down to do the math, do it in this order:

1. Total system mass m (including cage estimate)
2. Maximum collision velocity v from each scenario
3. Kinetic energy KE for each scenario; identify the governing case
4. Impulse J for governing case (using assumed e)
5. Cage stiffness k_required from energy balance
6. Contact duration Δt from stiffness (iterate with step 7)
7. Peak force F_peak from impulse and contact duration (iterate with step 6)
8. Apply load factor → F_design
9. Cage diameter from propeller geometry + clearance margin (including deformation = F_design / k_required)
10. Equilibrium matrix for selected topology → member force distribution
11. Member forces under prestress and impact loads
12. Member sizing for strength and buckling
13. Total mass check
14. Natural frequency check (compare with rotor harmonics)
15. Safety factor review for each failure mode

---

## 14.3 Decision Tree

At each stage, if you cannot meet a requirement, here is the decision tree:

**Cannot meet mass budget:**
→ First, reduce strut diameter (recalculate buckling)
→ If buckling governs, increase number of struts (shorter struts buck at higher load)
→ Reduce cable diameter (recalculate strength)
→ If strength fails, increase number of cables per node (distribute tension)
→ Consider lighter material (but CFRP and Dyneema are already near optimum)

**Cannot meet clearance requirement:**
→ Increase cage diameter (increases mass)
→ Increase cage stiffness (increases peak force, which may exceed drone damage threshold)
→ Both changes must be iterated simultaneously

**Peak transmitted force exceeds drone damage threshold:**
→ Reduce cage stiffness (longer contact duration, lower peak force)
→ Increase cage diameter (same stiffness but drone center is further from wall, reducing the geometric amplification of force at the drone body)
→ Add a compliant isolator between cage and drone (a secondary energy absorber)

**Natural frequency conflict with rotor harmonics:**
→ Change prestress level (alters geometric stiffness and therefore natural frequencies)
→ Add localized mass at nodes to lower frequencies
→ Modify topology to shift frequencies

**Simulation shows cable slack:**
→ Increase prestress level
→ Verify that increased prestress does not violate strut buckling requirement

**Simulation shows strut buckling before design load:**
→ Increase strut diameter (increase I)
→ Reduce strut length (split into shorter struts with intermediate nodes)
→ Increase number of struts to reduce load per strut

---

## 14.4 Common Mistakes

**Mistake 1: Designing for static loads only.**
Impact is a dynamic event. Static analysis at the impact force does not capture dynamic amplification, contact duration effects, or energy distribution. Always validate with dynamic analysis.

**Mistake 2: Neglecting cable slack under asymmetric loading.**
A cage that is stable under symmetric loading may have slack cables under oblique impact. Always check all load cases for cable slack.

**Mistake 3: Using catalog fiber strength for composite tubes without reduction for compressive loading.**
The axial tensile strength of CFRP is approximately 1500 MPa. The axial compressive strength is approximately 400 to 600 MPa, depending on the fiber architecture. Using the tensile value for compression problems is a 3× overestimate of capacity.

**Mistake 4: Ignoring connector design.**
Sized perfectly for member forces but not thinking about how to actually connect them. The node connectors are often the critical failure point. Design them with at least as much rigor as the members.

**Mistake 5: Assuming all energy is absorbed during impact.**
The coefficient of restitution means the cage returns energy to the drone as rebound velocity. Designing for e = 0 (complete absorption) is overly conservative and can lead to an overbuilt, overweight cage.

**Mistake 6: Setting pretension by feel rather than calculation.**
Pretension is a design variable that must be set quantitatively. Too little causes slack cables. Too much wastes your buckling margin. Calculate it and build in a mechanism to measure and set it precisely during assembly.

**Mistake 7: Not accounting for the pipe geometry in contact analysis.**
A flat wall and a cylindrical wall produce different contact geometries, different contact durations, and different force distributions on the cage. The cylindrical pipe wall contact is more localized (point contact rather than line contact), which concentrates forces.

**Mistake 8: Overlooking fatigue at cable terminations.**
Most cable failures in service occur at the terminations where bending is combined with tension. Ensure minimum bend radius is respected, use proper swaged terminations, and derate for fatigue.

---

## 14.5 Validation Strategy

Your validation strategy has three levels:

**Level 1: Hand calculation verification**
After each calculation, do a sanity check. Does the answer have the right units? Is the magnitude physically reasonable? Check energy balances (energy in = energy out + energy absorbed). Check equilibrium (sum of forces at every node = 0). If something does not make sense physically, find the error before proceeding.

**Level 2: Simulation validation against hand calculations**
Build your FEA model and run it under the same loading as your hand calculations. The results should agree within 10 to 20 percent for simple load cases. If they differ by more, find the source: is it model setup, boundary conditions, material properties, or a genuine error in one of the two approaches?

**Level 3: Physical test validation against simulation**
Conduct the tests described in Section 13.4. Compare test data with simulation predictions. Acceptable agreement is within 20 to 30 percent for peak forces (due to variability in test conditions and material properties). If the test fails at a lower load than predicted, investigate the failure mode, update your model, and revise the design.

After completing all three levels of validation, you have an engineering-quality justified design that you can present with confidence.

---