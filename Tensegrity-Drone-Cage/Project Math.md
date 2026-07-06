# Design Mathematics Summary: Tensegrity Cage for Pipeline Inspection Quadcopter

---

# PART 1: INPUT PARAMETERS

Before any calculation begins, establish these values from measurement.

Total system mass (drone + battery + payload + cage estimate):

m = m_drone + m_battery + m_payload + m_cage

Propeller tip-to-tip span in the diagonal direction:

D_tip_tip = L_motor_diagonal + D_propeller

Minimum cage inner radius:

R_inner_min = (D_tip_tip / 2) + Δ_propflex + Δ_deformation

where Δ_propflex is propeller tip flex under maximum thrust (estimate 5 to 10 mm) and Δ_deformation is the maximum cage elastic deformation under impact (unknown at this stage, solved iteratively in Part 3).

---

# PART 2: IMPACT MECHANICS

These equations are applied for every collision scenario. Run them for each load case and carry the governing result forward.

**Kinetic energy:**

KE = ½ × m × v²

**Impulse (total momentum change during collision):**

J = m × v × (1 + e)

where e is the coefficient of restitution (use e = 0.70 as initial estimate).

**Energy absorbed by cage:**

E_abs = KE × (1 - e²)

**Cage stiffness and deformation (coupled, must be solved by iteration):**

From energy balance (linear spring assumption):

δ_max = 2 × E_abs / F_peak

From contact dynamics:

F_peak = (π/2) × J / Δt

From stiffness:

k_cage = F_peak / δ_max

From contact duration:

Δt = π × √(m / k_cage)

Iteration procedure: Assume Δt → compute F_peak → compute k_cage → compute new Δt → repeat until Δt converges (typically 3 to 5 iterations).

**Peak deceleration of drone during impact:**

a_peak = F_peak / m (in m/s²)

a_peak_g = a_peak / 9.81 (in g-units, compare with drone electronics tolerance)

**Design force (with dynamic load factor LF = 1.5):**

F_design = LF × F_peak

**For vertical drop from height h:**

v_drop = √(2 × g × h)

KE_drop = m × g × h

Apply the same iteration sequence above with v = v_drop to find F_design for the drop case.

**Governing load case:** Take the maximum F_design across all scenarios. This is your structural design force.

---

# PART 3: CAGE GEOMETRY

**Cage inner radius (solving for Δ_deformation now that k_cage is known):**

Δ_deformation = F_design / k_cage

R_inner = (D_tip_tip / 2) + Δ_propflex + Δ_deformation + Δ_margin

where Δ_margin is an additional design margin (recommend 15 to 20 mm minimum).

**Cage outer radius:**

R_outer = R_inner + member_radial_projection

For preliminary design, R_outer ≈ R_inner + 20 mm.

**Strut length (depends on topology; for an expanded octahedron approximation):**

L_strut ≈ 0.816 × R_outer

Adjust this coefficient when actual node positions are computed from the geometry matrix of the chosen topology.

**Node positions:** Define all node coordinates as position vectors r_i in 3D space. For a 6-strut expanded octahedron with cage radius R:

4 equatorial nodes at (R, 0, 0), (0, R, 0), (-R, 0, 0), (0, -R, 0)
2 polar nodes at (0, 0, R) and (0, 0, -R) displaced and twisted per topology

You will compute the exact positions from the topology definition and verify them by checking that all cable lengths and strut lengths are consistent with the geometry.

---

# PART 4: EQUILIBRIUM MATRIX AND SELF-STRESS

This is the mathematical core of tensegrity structural analysis.

**Unit vector along member j (from node i to node k):**

û_j = (r_k - r_i) / |r_k - r_i|

**Member length:**

l_j = |r_k - r_i|

**Equilibrium matrix A:** Assemble the (3n × b) matrix where n is the number of free nodes and b is the total number of members. For each member j connecting nodes i and k, its column in A contributes +û_j to the rows corresponding to node i and -û_j to the rows corresponding to node k.

**Self-stress state:** Find the null space of A:

A × t₀ = 0

Solve using singular value decomposition (SVD) in MATLAB or Python. The null space vector gives the proportional force distribution in the self-stress state. Scale this vector to set the actual prestress level.

**External load equilibrium:** For applied nodal force vector f_ext:

A × t = f_ext

Solve using the pseudoinverse:

t = A⁺ × f_ext + S × λ

where A⁺ is the Moore-Penrose pseudoinverse, S is the self-stress mode, and λ is a free scalar (adjusted to satisfy the cable non-negativity condition).

**Cable non-negativity condition (no slack):** For all cable members j:

t₀_j + Δt_j ≥ 0

where t₀_j is the prestress force and Δt_j is the change in force under applied load.

---

# PART 5: PRESTRESS DESIGN

**Minimum required prestress:** For each load case L and each cable j:

t₀_min = max over all L { -Δt_j(L) }

Set prestress at:

t₀ = 1.5 × t₀_min (1.5× minimum as a stability margin)

**Maximum allowed prestress** (bounded by strut buckling):

The net compressive force in any strut under prestress alone must satisfy:

|t₀_strut| ≤ P_cr / SF_buckling

where P_cr is the Euler critical load of that strut (derived in Part 6 below).

**Maximum cable tension under combined prestress and impact:**

t_cable_max = t₀_cable + Δt_cable_max

This value is used for cable sizing.

**Effective cage stiffness from prestress and geometry (approximate):**

k_eff ≈ (N_c × t₀ × sin²α) / L_c

where N_c is the number of cables resisting deformation in the impact direction, α is the angle each contributing cable makes with the impact direction, and L_c is the average cable length. Use this to cross-check your iterative stiffness estimate from Part 2.

---

# PART 6: MEMBER FORCE SIZING

## Cable Sizing

**Required cable cross-sectional area:**

A_cable ≥ (t_cable_max × SF_cable) / σ_u_cable

where σ_u_cable is the ultimate tensile strength of the cable material and SF_cable = 3.5 for dynamic loading.

**Cable diameter:**

d_cable = √(4 × A_cable / π)

Select the next commercially available diameter above this value.

**Verify breaking load of selected cable:**

F_break_selected ≥ t_cable_max × SF_cable ✓

## Strut Sizing: Condition 1 (Compressive Stress)

**Compressive stress:**

σ_comp = P_strut / A_strut ≤ σ_c / SF_stress

where σ_c is the material compressive strength and SF_stress = 2.5.

**Required area:**

A_strut_min = P_strut × SF_stress / σ_c

## Strut Sizing: Condition 2 (Euler Buckling)

**Euler critical load for pinned-pinned strut:**

P_cr = π² × E × I / (K × L)²

For tensegrity struts, K = 1 (pin-pin assumption).

**Required second moment of area:**

I_min = P_strut × SF_buckling × (K × L)² / (π² × E)

where SF_buckling = 3.0.

**For a hollow circular tube of outer diameter D and inner diameter d:**

I = π × (D⁴ - d⁴) / 64

A = π × (D² - d²) / 4

Select tube dimensions so that both I ≥ I_min and A ≥ A_strut_min are satisfied, with I_min typically governing for slender aerospace tubes.

**Slenderness ratio (verify Euler regime is valid):**

Radius of gyration: r_g = √(I / A)

Slenderness ratio: λ = K × L / r_g

Euler formula is valid when λ > λ_c, where λ_c = π × √(E / σ_c). For CFRP, λ_c ≈ π × √(120,000 / 500) ≈ 48.7. If λ < λ_c, the strut fails by compression before elastic buckling and you use stress as the governing condition instead.

**Imperfection correction (reduce Euler load for real members):**

P_cr_effective = P_cr / 1.3

Apply this correction before computing the safety factor margin to account for geometric imperfections.

## Combined Loading Interaction Check (strut with eccentric load or bending)

σ_axial / σ_c_allowable + σ_bending / σ_b_allowable ≤ 1.0

where σ_bending = M × (D/2) / I and M is any bending moment in the strut from transverse cable force components. For ideally loaded struts this term is zero, but check it whenever the equilibrium analysis shows transverse forces at strut endpoints.

---

# PART 7: MEMBER DEFORMATION AND STRAIN

**Axial strain in a member under force T:**

ε = T / (A × E)

**Axial deformation:**

δ = ε × L = T × L / (A × E)

Verify that strut deformations do not significantly change node positions (check that δ / L < 0.01 for all members; if not, geometric nonlinear analysis is needed).

**Strain energy stored in a single member:**

U_j = T_j² × L_j / (2 × A_j × E_j)

**Total strain energy in the cage:**

U_total = Σ_j (T_j² × L_j / (2 × A_j × E_j))

**Energy absorption verification:**

U_total ≥ E_abs × SF_energy

where SF_energy = 2.0. If this is not satisfied, increase member sizes or add members until it is.

---

# PART 8: STIFFNESS MATRIX AND DYNAMIC ANALYSIS

**Tangent stiffness matrix:**

K_T = K_E + K_G

The elastic stiffness matrix K_E is assembled from standard bar element stiffness matrices for each member. The geometric stiffness matrix K_G is assembled from the pretension forces in each member and the current geometry.

For a single member j with pretension T₀_j, length l_j, and unit vector û_j, the geometric stiffness contribution to the two endpoint nodes (i and k) is:

K_G_j = (T₀_j / l_j) × (I - û_j û_j^T)

assembled into the global K_G at the degrees of freedom corresponding to nodes i and k. Here I is the 3×3 identity matrix and û_j û_j^T is the outer product, producing a 3×3 matrix.

**Stability check:** All eigenvalues of K_T must be positive. Compute:

eigenvalues(K_T) > 0 for all eigenvalues

If any eigenvalue is zero or negative, the structure is unstable or at the limit of stability. Increase prestress until all eigenvalues are strictly positive.

**Modal analysis (natural frequencies and mode shapes):**

(K_T - ω² × M) × φ = 0

Solve as a generalized eigenvalue problem. Natural frequency in Hz:

f_n = ω_n / (2π)

**Frequency separation requirement:**

|f_n_cage - f_rotor_harmonic| / f_rotor_harmonic > 0.20 for all n and harmonics 1, 2, 3

where f_rotor = RPM / 60.

**Equation of motion under impact loading:**

M × ü(t) + C × u̇(t) + K_T × u(t) = f(t)

For the simplified SDOF impact model:

m_eff × ẍ + c_eff × ẋ + k_eff × x = F(t)

where m_eff and k_eff are extracted from the modal analysis (the effective mass and stiffness of the dominant impact mode), and c_eff = 2 × ζ × √(m_eff × k_eff) with ζ ≈ 0.03.

**Steady-state vibration amplitude at forcing frequency f:**

X = (F₀ / k_eff) / √((1 - r²)² + (2ζr)²)

where r = f / f_n. Evaluate this at r = 1 (resonance) as the worst case:

X_resonance = F₀ / (2 × ζ × k_eff)

This amplitude must be small enough that the cage does not strike the propeller tips during normal flight vibration.

---

# PART 9: MASS BUDGET

**Mass of a single hollow circular strut:**

m_strut = ρ_strut × A_strut × L_strut = ρ_strut × π × (D² - d²) / 4 × L_strut

**Mass of a single cable:**

m_cable = ρ_cable × A_cable × L_cable

**Total cage mass:**

m_cage_total = N_struts × m_strut + N_cables × m_cable + m_connectors + m_misc

**Budget constraint:**

m_cage_total ≤ 300 g

**If over budget, compute the mass saving from reducing strut outer diameter by ΔD:**

Δm_strut = ρ_strut × π × D × ΔD × L_strut (for thin wall, Δ(D² - d²) ≈ 2D × ΔD with constant wall thickness)

Verify that the new dimensions still satisfy I ≥ I_min and A ≥ A_strut_min before accepting the reduction.

---

# PART 10: SAFETY FACTOR VERIFICATION TABLE

For each member and each failure mode, compute the utilization ratio. The utilization ratio must be ≤ 1.0 in every cell.

**Cable tensile utilization:**

UR_cable = (t_cable_max × SF_cable) / (A_cable × σ_u_cable) ≤ 1.0

**Strut stress utilization:**

UR_stress = (P_strut × SF_stress) / (A_strut × σ_c) ≤ 1.0

**Strut buckling utilization:**

UR_buckling = (P_strut × SF_buckling) / P_cr_effective ≤ 1.0

**Energy absorption utilization:**

UR_energy = (E_abs × SF_energy) / U_total ≤ 1.0

**Deformation utilization (clearance check):**

UR_deformation = (R_inner_min + δ_max) / R_inner ≤ 1.0

meaning the rotor tips plus the cage deformation must not exceed the cage inner radius.

If any utilization ratio exceeds 1.0, return to the relevant sizing step and redesign.

---

# PART 11: ITERATION CONVERGENCE CRITERIA

Two coupled iteration loops govern the design.

**Loop 1: Impact mechanics (Part 2)**

Converged when:

|Δt_new - Δt_old| / Δt_old < 0.01 (1 percent change between iterations)

This typically requires 4 to 6 iterations.

**Loop 2: Cage size vs. deformation clearance (Parts 2 and 3)**

After Part 6 sizing, recompute k_eff from the actual sized members using:

k_eff_actual = (N_c × t₀ × sin²α) / L_c

Rerun Part 2 with k_eff_actual to get a revised δ_max. Recheck the clearance condition. If δ_max has changed by more than 5 mm from the assumed value, update R_inner and repeat Parts 4 through 6.

Converged when:

|δ_max_new - δ_max_old| < 5 mm

---

# PART 12: COMPLETE EQUATION SEQUENCE (CALCULATION ORDER)

Follow this sequence in order without skipping steps.

1. $$m = m_{\text{drone}} + m_{\text{battery}} + m_{\text{payload}} + 0.300 \quad \text{(initial cage estimate)}$$

2. $$v = \text{maximum collision speed for governing scenario}$$

3. $$\text{KE} = \frac{1}{2} m v^2$$

4. $$J = m \cdot v \cdot (1 + e), \quad \text{use } e = 0.70$$

5. $$E_{\text{abs}} = \text{KE} \cdot (1 - e^2)$$

6. $$\text{Assume } \Delta t = 0.040 \text{ s as starting value}$$

7. $$F_{\text{peak}} = \frac{\pi}{2} \cdot \frac{J}{\Delta t}$$

8. $$k_{\text{cage}} = \frac{F_{\text{peak}}^2}{2 E_{\text{abs}}} \quad \left[\text{from: } E_{\text{abs}} = \frac{F_{\text{peak}}^2}{2k}, \text{ derived from } \frac{1}{2}k\delta^2 \text{ and } F = k\delta\right]$$

9. $$\Delta t_{\text{new}} = \pi \sqrt{\frac{m}{k_{\text{cage}}}}$$

10. $$\text{If } \frac{|\Delta t_{\text{new}} - \Delta t|}{\Delta t} > 0.01, \text{ set } \Delta t = \Delta t_{\text{new}} \text{ and return to step 7}$$

11. $$F_{\text{design}} = 1.5 \cdot F_{\text{peak}}$$

12. $$\delta_{\text{max}} = \frac{F_{\text{design}}}{k_{\text{cage}}}$$

13. $$R_{\text{inner}} = \frac{D_{\text{tip\_tip}}}{2} + \Delta_{\text{propflex}} + \delta_{\text{max}} + 20 \text{ mm margin}$$

14. $$R_{\text{outer}} \approx R_{\text{inner}} + 20 \text{ mm}$$

15. $$L_{\text{strut}} \approx 0.816 \cdot R_{\text{outer}} \quad \text{(topology-dependent; adjust per actual geometry)}$$

16. $$\text{Build node position matrix } [\mathbf{r}_1, \mathbf{r}_2, \dots, \mathbf{r}_n] \text{ in 3D}$$

17. $$\text{Compute } \hat{\mathbf{u}}_j \text{ and } l_j \text{ for all members}$$

18. $$\text{Assemble equilibrium matrix } \mathbf{A} \, (3n \times b)$$

19. $$\text{Compute null space of } \mathbf{A} \text{ via SVD} \rightarrow \text{self-stress mode } \mathbf{S}$$

20. $$\text{Apply load } \mathbf{f}_{\text{ext}} \text{ for governing load case} \rightarrow \text{solve } \mathbf{A}\mathbf{t} = \mathbf{f}_{\text{ext}} \text{ for } \Delta t \text{ per member}$$

21. $$t_{0\text{\_min}} = \max_{\text{all cases}} \left(-\Delta t_{\text{cable\_min}}\right)$$

22. $$t_0 = 1.5 \cdot t_{0\text{\_min}}$$

23. $$t_{\text{cable\_max}} = t_0 + \Delta t_{\text{cable\_max}}$$

24. $$A_{\text{cable}} \ge \frac{t_{\text{cable\_max}} \cdot 3.5}{\sigma_{u\text{\_cable}}} \rightarrow \text{select } d_{\text{cable}}$$

25. $$P_{\text{strut\_max}} = \max_{\text{all cases}} \left(P_{\text{compressive}}\right)$$

26. $$I_{\text{strut\_min}} = \frac{P_{\text{strut\_max}} \cdot 3.0 \cdot L_{\text{strut}}^2}{\pi^2 E}$$

27. $$A_{\text{strut\_min}} = \frac{P_{\text{strut\_max}} \cdot 2.5}{\sigma_c}$$

28. $$\text{Select tube } (D, d) \text{ satisfying both } I \text{ and } A \text{ requirements}$$

29. $$\text{Verify Euler regime: } \lambda = \frac{L_{\text{strut}}}{r_g}, \text{ check } \lambda > \lambda_c$$

30. $$\text{Compute } m_{\text{cage\_total}}; \text{ verify } \le 300 \text{ g}$$

31. $$U_{\text{total}} = \sum \frac{T_j^2 L_j}{2 A_j E_j}; \text{ verify } U_{\text{total}} \ge 2.0 \cdot E_{\text{abs}}$$

32. $$\text{Assemble } \mathbf{K}_T = \mathbf{K}_E + \mathbf{K}_G; \text{ verify all eigenvalues positive}$$

33. $$\text{Compute natural frequencies } f_n; \text{ verify separation from rotor harmonics}$$

34. $$\text{Compute all utilization ratios (Part 10); verify all } \le 1.0$$

35. $$\text{Check } k_{\text{eff\_actual}} \text{ vs. } k_{\text{cage}} \text{ from step 8; if } > 10\%, \text{ update and repeat from step 7}$$

When all steps pass without iteration revision, the mathematical design is complete and ready for FEA validation.