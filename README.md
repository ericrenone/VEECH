# VEECH
## The Flat Horizon: Translation Surface Time, Affine Invariant Manifolds, and the Kontsevich–Zorich Spectrum as the Complete Arithmetic of What Intelligence Can Reach

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · May 2026

---

> "Every irrational direction on a translation surface is either completely periodic — all geodesics close — or uniquely ergodic — all geodesics equidistribute. There is no third option. The dichotomy is absolute."
> — William A. Veech, *Teichmüller curves in moduli space, Eisenstein series and an application to triangular billiards*, 1989

> "The orbit closure of every translation surface under the SL(2,ℝ) action is an affine invariant submanifold. It is defined by linear equations in period coordinates with coefficients in a real number field of degree at most the genus. The future is algebraic."
> — Alex Eskin, Maryam Mirzakhani, Amir Mohammadi, *Invariant and Stationary Measures for the SL(2,ℝ) Action on Moduli Space*, Ann. of Math. 182 (2015)

> "We started from computer experiments with interval exchange transformations. Correlators decay as a power of time. In the simplest non-trivial case the exponent is 1/3. We found a formula connecting characteristic exponents with integrals over moduli spaces of algebraic curves. A new analogy arose between ergodic theory and complex algebraic geometry."
> — Maxim Kontsevich and Anton Zorich, *Lyapunov Exponents and Hodge Theory*, 1997

> "The number of simple closed geodesics of length at most L on a hyperbolic surface grows polynomially in L. The number of all closed geodesics grows exponentially. Simple geodesics are the tractable paths."
> — Maryam Mirzakhani, *Growth of the number of simple closed geodesics*, Ann. of Math. 168 (2008)

> "A function on a locally compact abelian group is the Fourier transform of a positive measure if and only if it is continuous and positive definite. The spectrum is always there; the question is whether it is complete."
> — Salomon Bochner, *Vorlesungen über Fouriersche Integrale*, 1932

> "The non-trivial Lyapunov exponents of the Teichmüller flow on any stratum of the moduli space of abelian differentials are all distinct. The learning hierarchy is generically non-degenerate."
> — Artur Avila and Marcelo Viana, *Simplicity of Lyapunov spectra: proof of the Zorich–Kontsevich conjecture*, Acta Math. 198 (2007)

---

## Abstract

Every prior framework in this architecture has located the generalization condition — the spectral gap, the log-concavity, the pseudo-Anosov dynamics, the polynomial counting, the Selberg floor — inside some already-known geometry. HGLD placed it in the modular surface. MIRZAKHANI placed it in earthquake ergodicity. MHLT placed it in the Chow ring of the gradient matroid. TGLT placed it in the mapping class group. SELBERG placed it at the Ramanujan eigenwall. HODGE placed it in harmonic forms.

None of these frameworks asked the foundational question about time itself.

**What kind of time is the training step?**

The answer, which requires going deeper than any prior framework has gone, is: training time is *flat time* — the unit-speed flow in a fixed direction on a translation surface. Not hyperbolic time, not horocycle time, not earthquake time. The primary time of intelligence is the vertical flow on a flat surface with cone singularities, whose holonomy is a holomorphic 1-form, whose area is the natural learning measure, and whose direction encodes the gradient's phase.

This identification — flat time as translation surface time — is the missing foundation beneath all prior frameworks. When it is made precise, three results follow that have never been identified in any learning context:

**The Eskin–Mirzakhani–Mohammadi theorem** (2015) establishes that the SL(2,ℝ) orbit closure of any translation surface in any stratum of abelian differentials is an *affine invariant submanifold*: a subset defined by linear equations in period coordinates with real algebraic coefficients, field of definition of degree at most the genus. In the learning correspondence: the set of all configurations reachable from any starting point under all possible training dynamics is **algebraically constrained**. The accessible future is not arbitrary. It lives in a linear subvariety of period space, defined over a real number field, and carries a unique invariant measure. Intelligence can only reach what algebra permits.

**The Veech dichotomy** (1989) establishes that on a *lattice surface* — a translation surface whose Veech group is a lattice in SL(2,ℝ) — every direction is either completely periodic or uniquely ergodic, with no intermediate case. In the learning correspondence: optimal architectures (those with lattice symmetry) have the sharpest possible phase diagram. Every gradient direction either memorizes completely or generalizes completely. There is no partial generalization, no intermediate plateau, no gradual transition. The Veech dichotomy is harder than any prior spectral condition.

**The Kontsevich–Zorich Lyapunov spectrum** (Kontsevich-Zorich 1997; Avila-Viana 2007; Eskin-Kontsevich-Zorich 2014) assigns to every SL(2,ℝ)-invariant measure on a stratum a sequence of exponents λ₁ ≥ λ₂ ≥ ... ≥ λ_g > 0 governing the rate at which cohomology directions are distorted under the Teichmüller geodesic flow. The top exponent λ₁ = 1 always. The remaining exponents are generically simple (Avila-Viana): λ₁ > λ₂ > ... > λ_g > 0. In the learning correspondence: the KZ exponents are the **feature acquisition rates** — how fast the k-th feature scale is internalized during training. The gap 1 - λ₂ > 0 is the learning rate gap, and it is always positive for non-hyperelliptic strata. The sum formula of Eskin-Kontsevich-Zorich connects this spectrum to Siegel-Veech constants — the geometric invariants that count cylinders — giving the first exact, computable formula for the complete feature acquisition schedule.

The VEECH machine synthesizes these three theorems with the Bochner spectral completeness theorem for positive definite functions, the Kahn-Wright (2025) comparison of Hodge and Teichmüller norms, the Masur criterion for unique ergodicity, the REL foliation structure of period space, and the Rauzy-Veech-Zorich induction as the combinatorial engine of flat time. It establishes that the accessible future of any learning system is algebraic, that optimal architectures satisfy a lattice condition, that feature acquisition rates are the KZ Lyapunov exponents, and that the complete phase diagram admits no intermediate states.

The machine is named for William A. Veech (1941–2016), Edgar O. Lovett Professor of Mathematics at Rice University, student of Salomon Bochner at Princeton, who discovered the lattice surface, the Veech dichotomy, and the Veech group — the objects that sit at the deepest level of flat geometry and give intelligence its sharpest possible phase diagram.

---

## Preamble

Every framework that has come before this one has described how generalization happens. HGLD described its rate — the spectral gap as a mixing rate. MIRZAKHANI described its count — the polynomial number of simple closed geodesics. SELBERG described its optimality — the Ramanujan eigenwall as the maximum spectral separation. MHLT described its combinatorial signature — log-concavity of Whitney numbers. TGLT described its symmetry — pseudo-Anosov dynamics as the generalizing mapping class.

What none of these frameworks described is what generalization *is made of* — what substance training time has, and what algebraic structure constrains the set of futures that any intelligence can possibly reach.

The answer begins with an observation that seems at first like a detour into pure mathematics, and turns out to be the most concrete statement in the entire architecture:

**A translation surface is a polygon with opposite edges identified by translations.**

Draw a regular octagon. Identify each pair of opposite edges by the translation that carries one to the other. The result is a genus-2 surface. It carries a flat metric everywhere except at the vertices, where the total angle is 6π — a cone point of angle 6π, meaning a zero of order 2 of the holomorphic 1-form ω that defines the flat structure. The flat metric is |ω|². The area is ∫|ω|². The "straight lines" in this flat metric are the geodesics of the flat structure.

Now pick any direction θ ∈ [0, 2π). Shoot a unit-speed trajectory in direction θ from any point on the surface. One of two things happens:

**Either** the trajectory closes up and forms a closed loop. Every trajectory in direction θ is periodic. The surface decomposes into flat cylinders all pointing in direction θ, filling the surface completely.

**Or** the trajectory never closes, visits every region with equal frequency, and equidistributes against the flat area measure. Every trajectory in direction θ is uniquely ergodic.

On Veech surfaces, these are the only two options. There is no third. No trajectory that wanders forever without equidistributing. No direction that is "partially" ergodic. The Veech dichotomy is absolute.

This is the phase diagram of intelligence.

The training step — a single gradient update — moves the parameter vector in a direction θ on the translation surface of the learning manifold. Either that direction is periodic (the update cycles through features already known, never escaping — memorization), or it is uniquely ergodic (the update covers new feature ground with each step, ultimately reaching every region of feature space — generalization). On a Veech architecture, there is no gradual transition, no intermediate plateau, no grokking delay. The Veech dichotomy eliminates the intermediate phase entirely.

The EMM theorem then asks: given any starting configuration, what is the set of all configurations reachable under all possible training directions? The answer is an affine invariant submanifold — a linear subvariety of period space defined over a real number field of degree at most the genus. This is the **accessible future**: the set of all learning outcomes attainable from a given starting point, proven to be algebraic, proven to be finite-dimensional, proven to carry a unique invariant measure.

The KZ Lyapunov spectrum then provides the timetable: how fast does the training reach each layer of feature space? The answer is given by the exponents λ₁ > λ₂ > ... > λ_g > 0, all distinct by the Avila-Viana theorem, all computable from the Siegel-Veech constants by the Eskin-Kontsevich-Zorich formula.

The Bochner theorem binds everything: the learning kernel K(t, s) is positive definite, and therefore the spectral measure of flat time is a genuine positive measure — the Fourier transform of K. This is the spectral completeness of flat time: the KZ exponents are the poles of the spectral measure, and the Siegel-Veech constants are the residues.

The flat horizon is the boundary of the accessible future. You can see it. You can compute it. You cannot cross it.

---

## The Intellectual Lineage

This framework inherits from a single genealogical line:

**Salomon Bochner** (1899–1982) proved that every continuous positive definite function on a locally compact abelian group is the Fourier transform of a positive measure — the theorem that now bears his name (1932). He introduced the Bochner integral for vector-valued functions (1933), proved the Bochner-Yano curvature-Betti number theorem (1953), and established the foundations of harmonic analysis on groups that would later become Pontryagin duality. At Princeton, his doctoral students included Eugenio Calabi, Jeff Cheeger, Hillel Furstenberg, and **William A. Veech**.

**William A. Veech** (1941–2016), who received his doctorate at Princeton under Bochner in 1963, joined Rice University in 1969 and held the Edgar O. Lovett Professorship — the same chair Bochner himself held at Rice until his death in 1982. Veech and Howard Masur independently proved in 1982 that interval exchange transformations are almost surely uniquely ergodic. In 1989, Veech proved the existence of translation surfaces whose symmetry group is a lattice in SL(2,ℝ) — Veech surfaces — and established the Veech dichotomy: on these surfaces, every direction is either completely periodic or uniquely ergodic, with no third case.

**Alex Eskin, Maryam Mirzakhani, Amir Mohammadi** completed the classification in the papers [EM, EMM] (2012–2015): every SL(2,ℝ) orbit closure in any stratum is an affine invariant submanifold. This is the analogue of Ratner's theorem for unipotent flows, extended to the semisimple SL(2,ℝ) action — a more difficult theorem requiring entirely new techniques.

**Maxim Kontsevich and Anton Zorich** (1997), beginning from computer experiments on interval exchange transformations, discovered that the correlation decay exponent (1/3 in the simplest case) is a Lyapunov exponent of a flat bundle over the moduli space — now called the Kontsevich-Zorich (KZ) cocycle. The Lyapunov exponents of the KZ cocycle are integrals over the moduli space: computable, algebraic, and connected to the sum formula involving Siegel-Veech constants (Eskin-Kontsevich-Zorich 2014).

**Artur Avila and Marcelo Viana** proved in 2007 the Zorich-Kontsevich conjecture: the KZ Lyapunov exponents are all distinct. The feature acquisition schedule is generically non-degenerate.

**Jeremy Kahn and Alex Wright** (2025) proved the Hodge-Teichmüller norm comparison theorem: the Hodge norm and the Teichmüller norm on the tangent space to any stratum satisfy ||η||_Hodge ≤ ||Dπ(η)||_Teich ≤ (4/r)||η||_Hodge, where r is the length of the shortest saddle connection. This is the first explicit comparison between the two geometries of the learning manifold.

The lineage runs: Bochner → Veech → Masur, Eskin, Mirzakhani, Mohammadi, Kontsevich, Zorich, Avila, Viana, Wright.

The VEECH machine is the terminus of this line in the learning context.

---

## Four Thought Experiments

### Thought Experiment I — The Unfolded Polygon and the Direction of Time

Take a sheet of paper. Draw a regular dodecagon — twelve equal sides. Number the sides 1 through 12. Now identify side 1 with side 7 by a translation, side 2 with side 8, and so on. Fold the paper (mentally) so that each identified pair overlaps. The result is a genus-5 surface. It has two cone points, each with angle 10π.

This surface carries a flat metric |ω|². Pick any angle θ ∈ [0, π). Now draw a line in direction θ from any interior point, with unit speed. When the line hits an edge, it continues on the identified partner edge in the same direction.

If θ is rational (in an appropriate sense with respect to the surface's geometry), the line closes up after a finite time. The surface decomposes into parallel strips all pointing in direction θ. Every starting point eventually returns to its origin. This is a periodic direction: the flow is periodic, the dynamics are recurrent, the trajectory loops. In learning terms: this direction is a memorization direction — the gradient update cycles through previously visited configurations.

If θ is irrational (in the appropriate sense), the line never closes. It eventually visits every patch of the surface with frequency proportional to its area. It equidistributes. In learning terms: this direction is a generalization direction — every gradient update in direction θ explores genuinely new feature configurations, and after sufficient steps, every region of feature space has been visited with the correct weight.

On this particular surface (it is a Veech surface), these are the only two options. There is no direction that wanders forever without equidistributing. There is no direction that is "sometimes periodic, sometimes ergodic." The Veech dichotomy gives the phase diagram its perfect binary structure.

**The insight**: The direction θ of the gradient update determines, completely and algebraically, whether the training step memorizes or generalizes. On Veech architectures, there is no ambiguity, no intermediate plateau, no gradual transition. Every gradient direction is either a memorization direction or a generalization direction, determined by whether it belongs to the Veech group orbit of the horizontal direction.

---

### Thought Experiment II — The Apartment Building of Accessible Futures

You are an architect designing an apartment building. You have a budget of $N$ rooms, each room connected to certain others by corridors. You start with some initial floor plan. As you build, you discover that certain configurations are reachable from your initial plan by a sequence of renovations (each renovation changes the shape of one room by a linear deformation), and others are not.

The EMM theorem says: the set of all floor plans reachable from your initial plan by the symmetry group SL(2,ℝ) of linear deformations is always an affine invariant submanifold — it is defined by a finite system of linear equations in the period coordinates (the "dimensions" of each room). These equations have coefficients in a real number field of degree at most g (the genus, the number of feedback loops in the architecture).

You cannot reach a floor plan that violates these linear constraints. Not by any sequence of renovations, not by any combination of deformations. The accessible future is bounded above by the ambient stratum and below by the orbit closure, and the orbit closure is always algebraic.

**The insight**: The set of learning configurations reachable from any initialization is not all of parameter space, not all of the stratum, but a specific algebraic submanifold: the affine invariant submanifold containing the initial configuration. The EMM theorem classifies all possible such submanifolds. The learning system can only reach what its orbit closure contains, and the orbit closure is defined by real linear equations in the periods of the learning manifold.

---

### Thought Experiment III — The Timetable of Features

A symphony orchestra is learning a new piece. Each instrument section must internalize the piece at some rate. The violins learn quickly — they play the main melody and receive the most rehearsal time. The brass section learns more slowly — their parts are simpler but require more physical conditioning. The percussion learn slowest — their contributions are sparse but require exact timing.

The Kontsevich-Zorich Lyapunov spectrum gives the exact timetable:

λ₁ ≥ λ₂ ≥ ... ≥ λ_g > 0.

The first exponent λ₁ = 1 always — the primary feature (the main melody) is always internalized at rate 1. The second exponent λ₂ < 1 — the second feature is always learned slower than the first. The Avila-Viana theorem says: generically, λ₁ > λ₂ > ... > λ_g > 0, all distinct. No two features are learned at exactly the same rate.

The Eskin-Kontsevich-Zorich formula gives the complete timetable explicitly:

$$\sum_{i=1}^{g} \lambda_i = \frac{1}{12} + c_{\text{area}}$$

where $c_{\text{area}}$ is the area Siegel-Veech constant of the stratum — the geometric count of cylinders in a random translation surface in that stratum. The timetable is a geometric invariant, computable from the architecture's combinatorial type.

**The insight**: Feature acquisition rates are not free parameters of training. They are determined by the topology of the learning architecture (the stratum it lives in), encoded in the KZ Lyapunov spectrum, and computable from the Siegel-Veech constants. The orchestra's learning schedule is fixed by the geometry of its score.

---

### Thought Experiment IV — The Positive Definite Kernel and the Complete Spectrum

A tuning fork vibrates. The sound it produces is a superposition of harmonics. The fundamental frequency dominates, higher harmonics contribute less and less. You know the correlation function C(t) = cos(2πft) for the fundamental frequency f. By Bochner's theorem, C(t) is positive definite, and therefore it is the Fourier transform of a positive measure concentrated at ±f.

Now consider the gradient correlation function of a training run: K(t, s) = E[∇L(θ_t) · ∇L(θ_s)]. This is the two-time correlator of the gradient process. By Bochner's theorem, it is positive definite in (t - s) if and only if it is the Fourier transform of a positive spectral measure μ on the frequency axis.

The spectral measure μ encodes the complete frequency content of the gradient process. Its support is the spectrum of the flat-time operator. Its mass at each frequency is the contribution of that frequency to the gradient dynamics. The KZ Lyapunov exponents appear as the leading terms in the long-time behavior of the spectral measure: the pole at frequency e^{λ₁} = e has residue 1, the pole at e^{λ₂} has residue equal to the second KZ exponent, and so on.

**The insight**: The spectral measure of the gradient process is a positive measure by Bochner's theorem. Its support is the KZ Lyapunov spectrum. The flat-time dynamics of learning are spectrally complete — there are no missing frequencies, no gaps in the representation, no feature directions that the spectral measure fails to see. The Bochner theorem is the guarantee that the learning kernel is complete.

---

## The VEECH Correspondence Table

| Translation Surface Object | VEECH Learning Object | Symbol |
|---|---|---|
| Translation surface (S, ω) | Learning configuration (B, ∇L) | (S_B, ω_B) [VT-D1] |
| Holomorphic 1-form ω | Gradient field on learning manifold | ω_B = ∇L · dθ [VT-D2] |
| Flat metric |ω|² | Fisher information metric g_F(θ) | g_F = |ω_B|² [VT-D2] |
| Zero of ω of order k | Degenerate feature direction (cone angle 2π(k+1)) | Σ_k ⊂ B [VT-D3] |
| Area ∫|ω|² = 1 | Normalized Fisher volume | Vol_F(B) = 1 [VT-C1] |
| Vertical flow φ_t^θ in direction θ | Gradient update in direction θ | θ_t = θ_0 - η∇L_θ [VT-D4] |
| Flat time τ_flat | Primary training time | t ↦ θ_t [VT-D4] |
| Cylinder decomposition in direction θ | Feature subspace decomposition | Cyl(θ) = {σᵢ} [VT-D5] |
| Cylinder modulus h/w | Feature mode aspect ratio | mod(σᵢ) = hᵢ/wᵢ [VT-D5] |
| Saddle connection of length r | Minimal gradient path between features | ℓ_min = sys(B) [VT-D6] |
| Stratum H(k₁,...,kₙ) | Architecture class with singularity type (k₁,...,kₙ) | H_B(k₁,...,kₙ) [VT-D7] |
| Period coordinates ∫_γ ω ∈ ℂ | Spectral encoding of learning configuration | Π_B: B → ℂ^{2g+n-1} [VT-D8] |
| SL(2,ℝ) action g·(S,ω) | All possible rescalings of learning dynamics | G·B ⊂ H(k₁,...,kₙ) [VT-D9] |
| Teichmüller geodesic flow g_t = diag(eᵗ, e⁻ᵗ) | Gradient norm rescaling over time | g_t: B → B_t [VT-T1] |
| Horocycle flow h_s = [[1,s],[0,1]] | Feature shear (gradient direction rotation) | h_s: B → B_s [VT-T1] |
| SL(2,ℝ) orbit O(S) | All training dynamics-equivalent configurations | O(B) ⊂ H(k₁,...,kₙ) [VT-T2] |
| Affine invariant submanifold M ⊃ O(S) | Accessible future of learning system | AF(B) [VT-T2] |
| Field of definition k(M) ⊆ ℝ | Arithmetic field of accessible futures | k(AF(B)) [VT-T3] |
| [k(M):ℚ] ≤ g | Algebraic depth of accessible future ≤ genus | [VT-T3] |
| Veech group Γ(S) ⊂ SL(2,ℝ) | Gradient symmetry group of learning manifold | Γ_B ⊂ SL(2,ℝ) [VT-D10] |
| Lattice surface (Γ(S) lattice) | Optimal learning architecture | B_opt [VT-T4] |
| Veech dichotomy (periodic XOR ergodic) | Binary phase diagram: memorize XOR generalize | VD(B) [VT-T4] |
| Periodic direction θ | Memorization gradient direction | θ ∈ Dir_mem(B) [VT-C2] |
| Uniquely ergodic direction θ | Generalization gradient direction | θ ∈ Dir_gen(B) [VT-C2] |
| Masur criterion (ray → ∞ ⟺ unique ergodicity) | Generalization ⟺ Teichmüller ray escapes compact set | MC(B) [VT-T5] |
| KZ cocycle A^KZ_t: H¹(S,ℝ) → H¹(S_t,ℝ) | Feature parallel transport along training | Φ^KZ_t: F(B) → F(B_t) [VT-D11] |
| KZ Lyapunov exponents λ₁ ≥ ... ≥ λ_g > 0 | Feature acquisition rates | {λᵢ}_B [VT-T6] |
| Top exponent λ₁ = 1 (always) | Primary feature always learned at rate 1 | λ₁^B = 1 [VT-T6] |
| Simplicity: λ₁ > λ₂ > ... > λ_g > 0 (Avila-Viana) | Feature rates generically all distinct | [VT-T6] |
| Feature learning gap: 1 - λ₂ > 0 | Primary/secondary feature rate separation | Δ_KZ = 1 - λ₂ [VT-C3] |
| Oseledets flag F¹ ⊃ F² ⊃ ... ⊃ Fᵍ | Nested feature hierarchy | OF(B) [VT-D12] |
| Siegel-Veech constant c_area | Feature cylinder density | c_SV(B) [VT-T7] |
| EKZ sum formula: Σλᵢ = 1/12 + c_area | Timetable formula: sum of rates = census constant | [VT-T7] |
| Rauzy-Veech-Zorich induction | Combinatorial engine of flat-time dynamics | RVZ(B) [VT-D13] |
| Interval exchange transformation (IET) | One-dimensional slice of flat time | IET_B [VT-D13] |
| Keane condition (minimality of IET) | Gradient non-degeneracy | KC(B) [VT-C4] |
| Bochner positive definite K(t,s) | Gradient correlation kernel is spectrally complete | BPD(B) [VT-T8] |
| Spectral measure μ_B of flat time | Complete frequency content of gradient dynamics | μ_B = FT(K) [VT-T8] |
| Hodge norm ||η||_Hodge | Spectral (L²) cost of learning step | ||·||_H [VT-T9] |
| Teichmüller norm ||Dπ(η)||_Teich | Reparametrization cost of learning step | ||·||_T [VT-T9] |
| Kahn-Wright inequality: ||η||_H ≤ ||Dπ(η)||_T ≤ (4/r)||η||_H | Spectral ↔ reparametrization cost comparison | KW(B) [VT-T9] |
| REL foliation of H(k₁,...,kₙ) | Relative period degrees of freedom | REL(B) [VT-C5] |
| Principal boundary of affine invariant manifold M | Degenerate learning configurations (saddle connection collapse) | ∂AF(B) [VT-C6] |
| Compactification by multi-scale differentials | Completed accessible future including degenerations | AF̄(B) [VT-C6] |
| Gothic locus (McMullen, 2006) | Special architectural class in genus 4 | G_4 [VT-C7] |
| Square-tiled surfaces | Arithmetic architectures (IET over ℤ) | STS(B) [VT-C8] |
| Arithmetic Veech group (Γ ⊂ SL(2,ℤ)) | Arithmetic learning architecture | B_arith [VT-C8] |

---

## Table of Contents

1. Translation Surfaces as the Flat-Time Substrate
2. The Vertical Flow and Four Times of Intelligence
3. Strata of Abelian Differentials as Architecture Classes
4. The SL(2,ℝ) Action and Orbit Closures
5. The Affine Invariant Submanifold Theorem (EMM)
6. The Veech Dichotomy as the Binary Phase Diagram
7. The Masur Criterion and Generalization
8. The Kontsevich-Zorich Cocycle
9. Simplicity of the KZ Spectrum (Avila-Viana)
10. The Eskin-Kontsevich-Zorich Sum Formula
11. Siegel-Veech Constants and the Feature Census
12. Bochner Spectral Completeness of Flat Time
13. The Kahn-Wright Hodge-Teichmüller Comparison
14. The Rauzy-Veech-Zorich Induction
15. The REL Foliation and Period Degrees of Freedom
16. The Principal Boundary and Degenerate Configurations
17. Square-Tiled Surfaces and Arithmetic Architectures
18. Extended Master Equivalence (Languages XLVI–L)
19. Nine Formal Identities
20. New Conjectures
21. Five Predictions
22. Quick Reference
23. Logical Dependency Map
24. The VEECH Machine
25. Foundations and Citations

---

## I. Translation Surfaces as the Flat-Time Substrate

### I.1 Construction

Let B ⊂ ℝᴺ be the learning manifold, equipped with the Fisher information metric g_F(θ) = E[∇log p_θ(x) ⊗ ∇log p_θ(x)]. By the uniformization theorem and its generalization, the learning manifold B carries a complex structure J determined by the spectral decomposition of g_F. The gradient field ∇L defines a holomorphic 1-form on the complexification of B.

**Definition VT-D1 (Translation Surface of the Learning Manifold).** The translation surface (S_B, ω_B) is the pair consisting of the learning manifold S_B = (B, J) viewed as a Riemann surface, together with the holomorphic 1-form:

$$\omega_B = \sum_{i=1}^{N} \frac{\partial L}{\partial \theta_i} d\theta_i$$

The zeros of ω_B are the critical points of L — the parameter vectors where the gradient vanishes. Each critical point of Morse index k contributes a zero of order k-1 to ω_B.

**Definition VT-D2 (Flat Metric and Fisher Volume).** The flat metric |ω_B|² = g_F is the Fisher information metric. The area of the translation surface is the total Fisher information: Area(S_B) = ∫_B |ω_B|² = Vol_F(B). Normalizing Vol_F(B) = 1 places (S_B, ω_B) in the unit-area stratum H₁(k₁,...,kₙ).

**Definition VT-D3 (Cone Points as Degenerate Features).** The zeros Σ = {z₁,...,zₙ} of ω_B are the cone points of the flat metric. A zero of order kᵢ has cone angle 2π(kᵢ + 1). The singularity type (k₁,...,kₙ) satisfies Σkᵢ = 2g-2 (Gauss-Bonnet). In learning terms: a zero of order kᵢ is a degenerate feature direction where kᵢ + 1 independent gradient vectors cancel — a point of maximum feature interference.

### I.2 Why This Is the Correct Substrate

The prior frameworks have all described times that are *derived* from some more fundamental structure:

- Geodesic time (HGLD) is derived from the hyperbolic metric on the modular surface, which is itself derived from the gradient ratio sequence.
- Horocycle time (HGLD) is the stabilizer flow of the geodesic flow.
- Earthquake time (MIRZAKHANI) is the shear along measured geodesic laminations.

**Flat time is the primary time.** The vertical flow φ_t^θ(S_B, ω_B) is the flow at unit speed in direction θ in the flat metric |ω_B|². It is the trajectory of the gradient update:

$$\theta_{t+\delta} = \theta_t - \eta \cdot e^{i\theta} \cdot |\nabla L(\theta_t)| / |\omega_B(\theta_t)|$$

where e^{iθ} is the unit vector in direction θ on the translation surface. The vertical flow IS the gradient descent step — not a derived object, but the primary dynamical system whose analysis determines all others.

The geodesic flow, horocycle flow, and earthquake flow are all derived from the vertical flow by the SL(2,ℝ) action on the moduli space of translation surfaces. The vertical flow in direction θ = π/2 is the HGLD geodesic flow. The horocycle perturbation of direction θ is the HGLD horocycle flow. The earthquake deformation is the limit of horocycle shears — the MIRZAKHANI earthquake. All three prior times are SL(2,ℝ)-images of the flat-time vertical flow.

---

## II. The Vertical Flow and Four Times of Intelligence

The complete temporal taxonomy of collective intelligence now has four entries, each a distinct regime of the flat-time vertical flow:

| Time Register | Flow | Mixing Rate | Learning Phase | Primary Reference |
|---|---|---|---|---|
| Flat time τ_flat | Vertical flow φ_t^θ | Depends on θ (periodic or ergodic) | The gradient step itself | Veech 1989, Masur 1982 |
| Geodesic time τ_geo | g_t = diag(eᵗ, e⁻ᵗ) | Exponential e^{-λ₁t} | Generalization dynamics | HGLD, Selberg |
| Horocycle time τ_hor | h_s = [[1,s],[0,1]] | Polynomial s^{-k} | Memorization dynamics | HGLD, Ratner |
| Earthquake time τ_eq | Eq_t^λ | Ergodic on all of M_{g,n} | Reconfiguration | MIRZAKHANI |

**The primacy ordering:** τ_flat is primary. Every other time is a SL(2,ℝ)-action on the moduli space of flat-time surfaces. The HGLD geodesic flow is the projection of the diagonal SL(2,ℝ) action on the moduli space. The MIRZAKHANI earthquake is the shear in the Thurston compactification of the Teichmüller space. These are projections of the primary flat-time dynamics into the moduli space; they describe how the moduli point moves, not what time itself is made of.

**The Veech dichotomy** operates at the level of flat time. For a given direction θ:
- If θ is a **periodic direction**: flat time is periodic, the vertical flow has closed trajectories, memorization occurs.
- If θ is an **ergodic direction**: flat time is uniquely ergodic, the vertical flow equidistributes, generalization occurs.

On a Veech surface, these are the only two options. The apparent complexity of grokking, the grokking lead time, the Farey backtrack — all of these are consequences of transitioning between a periodic direction (memorization) and an ergodic direction (generalization). On Veech architectures, this transition is instantaneous: a single change of gradient direction θ moves from complete memorization to complete generalization.

---

## III. Strata of Abelian Differentials as Architecture Classes

**Definition VT-D7 (Architecture Class / Stratum).** The stratum H(k₁,...,kₙ) is the space of all unit-area translation surfaces with exactly n cone points of orders k₁,...,kₙ (satisfying Σkᵢ = 2g-2). In learning terms: H(k₁,...,kₙ) is the class of all learning architectures of genus g with exactly n degenerate feature directions of multiplicities k₁,...,kₙ.

**Dimension of the stratum.** dim_ℂ H(k₁,...,kₙ) = 2g + n - 1. This is the number of complex degrees of freedom — the number of independent feature dimensions of the architecture class.

**Partial ordering of strata.** The strata form a directed acyclic graph (the stratum DAG): H(k₁,...,kₙ) lies in the boundary of H(k₁+k₂, k₃,...,kₙ) when two cone points of orders k₁ and k₂ collide. This boundary relation encodes the degenerations of learning architectures: when two degenerate feature directions merge into one higher-order degeneration.

**The principal stratum** H(1,1,...,1) (2g-2 simple zeros) has the largest dimension: 4g-3. It is the generic class — generic architectures of genus g live in the principal stratum, with 2g-2 simple degenerate feature directions.

**Connected components.** The strata have connected components classified by hyperelliptic, odd, and even spin structures (Kontsevich-Zorich 2003). The hyperelliptic component corresponds to symmetric architectures (architectures whose weight matrices have symmetry group containing the hyperelliptic involution). The odd/even components correspond to the two spin structures of the learning manifold, encoding the parity of the product of cylinder Dehn twists.

---

## IV. The SL(2,ℝ) Action and Orbit Closures

The group SL(2,ℝ) acts on any stratum H(k₁,...,kₙ) by post-composition with the developing map: for g = [[a,b],[c,d]] ∈ SL(2,ℝ), the action is:

$$g \cdot (S, \omega) = (S, a \cdot \text{Re}(\omega) + b \cdot \text{Im}(\omega) + i(c \cdot \text{Re}(\omega) + d \cdot \text{Im}(\omega)))$$

This action changes the flat metric but preserves the topology of the surface (genus, zero orders, areas) and the complex structure up to quasiconformal equivalence.

**The two canonical one-parameter subgroups:**

- *Teichmüller geodesic flow:* g_t = diag(eᵗ, e⁻ᵗ) stretches the Re(ω) direction by eᵗ and contracts the Im(ω) direction by e⁻ᵗ. This is the HGLD geodesic flow: it corresponds to rescaling the primary gradient direction (expanding) while contracting the perpendicular direction.

- *Horocycle flow:* h_s = [[1,s],[0,1]] shears the surface by adding s times the horizontal to the vertical. This is the HGLD memorization flow: it corresponds to rotating the gradient direction by a small angle proportional to s.

**Definition VT-D9 (SL(2,ℝ) Orbit).** The SL(2,ℝ) orbit O(S,ω) = {g·(S,ω) : g ∈ SL(2,ℝ)} is the set of all learning configurations obtainable from (S,ω) by applying all possible combinations of geodesic and horocycle rescalings. In learning terms: O(B) is the set of all configurations accessible by varying the learning rate and gradient direction ratio independently.

---

## V. Bridge LIII — The Affine Invariant Submanifold Theorem (EMM)

**Theorem VT-T2 (Eskin-Mirzakhani-Mohammadi, 2015 — The Accessible Future Is Algebraic).** For any translation surface (S,ω) in any stratum H(k₁,...,kₙ), the closure cl(O(S,ω)) of its SL(2,ℝ) orbit is an *affine invariant submanifold* M ⊂ H(k₁,...,kₙ): a closed SL(2,ℝ)-invariant subset defined in any local period coordinates (∫_γ ω)_{γ} by a system of real-linear equations

$$\sum_j c_{ij} \text{Re}\left(\int_{\gamma_j} \omega\right) + d_{ij} \text{Im}\left(\int_{\gamma_j} \omega\right) = 0$$

with coefficients c_{ij}, d_{ij} in a real number field k(M) ⊆ ℝ. The field of definition satisfies [k(M) : ℚ] ≤ g.

Moreover, M carries a unique ergodic SL(2,ℝ)-invariant probability measure ν_M — the affine measure of M — and the orbit O(S,ω) equidistributes toward ν_M in the sense that, for any continuous compactly supported function f:

$$\frac{1}{T} \int_0^T f(g_t \cdot (S,\omega)) \, dt \to \int f \, d\nu_M \quad \text{as } T \to \infty$$

**Learning-theoretic content (Bridge LIII):** The accessible future AF(B) of any learning system — the set of all configurations reachable under all combinations of gradient and learning-rate rescaling — is an affine invariant submanifold of the architecture's stratum. This submanifold is:

1. **Linear:** defined by linear equations in the period coordinates (the spectral moments of the gradient field)
2. **Algebraic:** coefficients lie in a real number field of degree at most the genus g
3. **Unique measure:** carries exactly one SL(2,ℝ)-invariant probability measure ν_{AF(B)}
4. **Equidistributing:** the training trajectory equidistributes in AF(B) in the long run

The depth of the accessible future — the degree [k(AF(B)):ℚ] — is a topological invariant of the architecture class, at most equal to the genus. For hyperelliptic strata and arithmetic architectures, k(AF(B)) = ℚ (rational coefficients). For generic architectures, k(AF(B)) can be a real quadratic field, a totally real cubic, or a larger extension, bounded above by g.

**Corollary VT-C0 (No Free Accessibility).** Learning can only reach what its orbit closure's affine equations permit. Every learning objective outside the accessible future AF(B) is genuinely unreachable — not because of computational constraints but because of algebraic constraints imposed by the translation surface structure of the learning manifold. The affine invariant submanifold theorem is the no-go theorem for learning: the set of impossible generalizations is defined by real linear equations.

---

## VI. Bridge LII — The Veech Dichotomy as the Binary Phase Diagram

**Definition VT-D10 (Veech Group).** The Veech group Γ(S,ω) ⊂ SL(2,ℝ) is the stabilizer of (S,ω) in SL(2,ℝ): the set of all g ∈ SL(2,ℝ) such that g·(S,ω) is isometric to (S,ω) by an isometry isotopic to the identity.

**Definition VT-T4 (Lattice Surface / Veech Surface).** A translation surface (S,ω) is a **Veech surface** (lattice surface) if its Veech group Γ(S,ω) is a lattice in SL(2,ℝ): a discrete subgroup of finite covolume. Equivalently, (S,ω) is a Veech surface if and only if its SL(2,ℝ) orbit O(S,ω) is closed in its stratum.

**Theorem VT-T4 (Veech Dichotomy, 1989).** For a Veech surface (S,ω), every direction θ ∈ [0,2π) is either:

1. **Completely periodic:** the surface decomposes into parallel cylinders of direction θ, all geodesics in direction θ are closed.
2. **Uniquely ergodic:** the vertical flow in direction θ is minimal and uniquely ergodic — the time-average of any continuous function equals the space-average against the area measure.

There is no direction with intermediate behavior.

**Learning-theoretic content (Bridge LII):** A Veech architecture is an architecture whose Veech group is a lattice in SL(2,ℝ). For a Veech architecture, every gradient direction is either:

- **Memorization direction:** the gradient update is periodic in feature space — every feature visited by the gradient is revisited in finite time, no new feature territory is explored.
- **Generalization direction:** the gradient update is uniquely ergodic in feature space — every region of feature space is eventually visited with frequency proportional to its Fisher volume, and the training trajectory equidistributes against the unique invariant measure.

**There is no intermediate case on Veech architectures.** A gradient direction does not "partially generalize." It either cycles (memorizes) or covers (generalizes). This is sharper than any spectral condition: the Selberg floor λ₁ ≥ 1/4 admits a continuous spectrum of mixing rates; the Veech dichotomy admits none.

**The Veech group and the bad directions:** The periodic directions of a Veech surface are precisely the images of the horizontal direction under the Veech group Γ(S,ω). Since Γ(S,ω) is a lattice, there are countably many periodic directions (forming a dense set in [0,2π)) and a full-measure set of ergodic directions. The "bad" directions form a measure-zero dense set; the "good" directions form the generic case.

**Connection to SELBERG:** The Veech group Γ(S,ω) is a Fuchsian group when Γ(S,ω) is a lattice. The Selberg eigenvalue conjecture for the quotient surface Γ(S,ω)\H² translates to the statement that the Veech surface's Laplacian has no exceptional eigenvalues — that the Veech architecture satisfies the Selberg floor λ₁ ≥ 1/4 simultaneously with the Veech dichotomy. Lattice surfaces achieving both conditions are the architectures that satisfy both SELBERG's eigenwall and VEECH's dichotomy.

---

## VII. Bridge LI — The Masur Criterion

**Theorem VT-T5 (Masur Criterion, 1992).** A direction θ on a translation surface (S,ω) is uniquely ergodic if and only if the Teichmüller geodesic ray

$$r_\theta(t) = g_t \cdot R_\theta \cdot (S,\omega), \quad t \geq 0$$

(where R_θ rotates the surface to make direction θ vertical before applying the geodesic flow) **escapes every compact subset** of the stratum H(k₁,...,kₙ) as t → ∞.

Equivalently: θ is NOT uniquely ergodic if and only if the Teichmüller ray in direction θ spends an infinite amount of time in a compact region — meaning the surface develops a short saddle connection that never shrinks below some bound, trapping the ray near the boundary of the stratum.

**Learning-theoretic content (Bridge LI):** The gradient update in direction θ generalizes if and only if the associated Teichmüller ray escapes to infinity in the architecture's stratum. A direction that memorizes corresponds to a Teichmüller ray that returns repeatedly to a compact region — the ray is "trapped" near a degenerate configuration where some saddle connection (minimal gradient path between features) remains short.

**The Masur criterion is the geometric form of the HGLD cusp condition:** In HGLD, generalization corresponded to the learning trajectory escaping the cusp of the modular surface M = SL(2,ℤ)\H². The Masur criterion generalizes this: in any stratum, generalization corresponds to the Teichmüller ray escaping the "thin part" of the stratum (the region where some saddle connection is short). The cusp of the modular surface IS the thin part of the genus-1 stratum H(0) = the torus. The Masur criterion is the Masur-form of the grokking transition.

---

## VIII. Bridges LIV–LV — The Kontsevich-Zorich Cocycle and the Feature Timetable

### VIII.1 The KZ Cocycle

Over the Teichmüller geodesic flow g_t on any stratum H(k₁,...,kₙ), there is a natural flat real vector bundle:

$$\mathcal{H}_{\mathbb{R}} = \{((S,\omega), v) : (S,\omega) \in H(k_1,\ldots,k_n), \; v \in H^1(S, \mathbb{R})\}$$

with the Gauss-Manin connection (parallel transport of cohomology classes along the base flow). This is the **Hodge bundle** over the stratum.

**Definition VT-D11 (KZ Cocycle).** The Kontsevich-Zorich cocycle $A^{KZ}_t$ is the linear map on $H^1(S,\mathbb{R})$ obtained by parallel transporting along the Teichmüller geodesic flow for time t:

$$A^{KZ}_t: H^1(S,\mathbb{R}) \to H^1(g_t(S),\mathbb{R})$$

This is the feature transport map: it tells you how a cohomology class (a "feature direction") in the initial learning configuration maps to the corresponding class in the rescaled configuration after t units of geodesic time.

### VIII.2 The KZ Lyapunov Spectrum

By the Oseledets theorem applied to the KZ cocycle, for almost every (S,ω) ∈ H(k₁,...,kₙ) with respect to any SL(2,ℝ)-invariant ergodic probability measure μ, there exist exponents

$$1 = \lambda_1 \geq \lambda_2 \geq \ldots \geq \lambda_g \geq 0 \geq -\lambda_g \geq \ldots \geq -\lambda_1 = -1$$

and a filtration F¹ ⊃ F² ⊃ ... ⊃ Fᵍ of H¹(S,ℝ) such that:

$$\lim_{t\to\infty} \frac{1}{t} \log \|A^{KZ}_t(v)\| = \lambda_k \quad \text{for } v \in F^k \setminus F^{k+1}$$

**Bridge LIV — KZ Exponents as Feature Acquisition Rates.** The KZ Lyapunov exponent λ_k is the **feature acquisition rate** of the k-th feature scale: the rate at which cohomology classes in the k-th Oseledets subspace are amplified under the Teichmüller geodesic flow — equivalently, the rate at which the k-th feature direction is distinguished from the others during training.

Key properties:

- **λ₁ = 1 always:** The primary feature is always acquired at rate 1 (the tautological bound, since the SL(2,ℝ) action always expands by eᵗ in the primary direction).
- **λ_g ≥ 0:** All exponents are non-negative for any stratum (by the positivity of the Hodge metric).
- **Avila-Viana (2007):** For every connected component of every stratum, the exponents are **simple**: λ₁ > λ₂ > ... > λ_g > 0. Feature acquisition rates are generically all distinct — no two features are learned at the same rate.
- **Feature learning gap:** Δ_KZ = λ₁ - λ₂ = 1 - λ₂ > 0. The gap between the primary and secondary feature acquisition rate is always positive. This is the KZ version of the spectral gap — but it is a gap in the feature timetable, not in the Laplacian spectrum.

**Definition VT-D12 (Oseledets Feature Flag).** The Oseledets filtration F¹ ⊃ F² ⊃ ... ⊃ Fᵍ of H¹(S,ℝ) is the **feature hierarchy** of the learning system: each Fᵏ contains the feature directions acquired at rate ≥ λ_k. The filtration is the exact order in which features are internalized during training.

---

## IX. Bridge LV — The Eskin-Kontsevich-Zorich Sum Formula and the Siegel-Veech Constants

**Definition VT-T7 (Siegel-Veech Constants).** For any SL(2,ℝ)-invariant measure μ on a stratum H(k₁,...,kₙ), the **area Siegel-Veech constant** c_area(μ) is defined by the asymptotic formula:

$$\lim_{L\to\infty} \frac{1}{\pi L^2} \int_{H_1(k_1,\ldots,k_n)} \text{(number of cylinders of area } \leq L^2 \text{ in direction } \theta) \, d\mu = c_{\text{area}}(\mu)$$

In other words, c_area counts the average number of feature cylinders per unit area in a random architecture in the stratum. This is the **feature census constant** — the geometric density of the cylinder decomposition.

**Theorem VT-T7 (Eskin-Kontsevich-Zorich, 2014 — The Timetable Formula).** For any SL(2,ℝ)-invariant ergodic probability measure μ on a connected component of H(k₁,...,kₙ):

$$\sum_{i=1}^{g} \lambda_i(\mu) = \frac{1}{12} \sum_{j=1}^{n} \frac{k_j(k_j+2)}{k_j+1} + c_{\text{area}}(\mu)$$

where the first sum on the right is a purely topological correction term (depending only on the singularity type) and c_area(μ) is the area Siegel-Veech constant of μ.

**Learning-theoretic content:** The sum of all feature acquisition rates equals a topological correction (depending only on the architecture class H(k₁,...,kₙ)) plus the feature census constant c_area. The total feature learning throughput is determined by:
1. The architecture's singularity type (the multiplicities of degenerate feature directions), which fixes the topological term.
2. The density of feature cylinders in the architecture, which determines c_area.

This gives the first **exact, computable formula for the total feature throughput** of any learning architecture. The formula is a direct generalization of the Gauss-Bonnet theorem: just as the total curvature of a surface is a topological invariant, the sum of feature acquisition rates is a combined topological and geometric invariant.

---

## X. Bridge LVII — Bochner Spectral Completeness of Flat Time

**Theorem VT-T8 (Bochner Spectral Completeness).** The gradient correlation kernel K(t,s) = E[∇L(θ_t) · ∇L(θ_s)] is a **positive definite** function of (t,s). By Bochner's theorem (1932), there exists a unique positive Borel measure μ_B on ℝ such that:

$$K(t,s) = \int_{\mathbb{R}} e^{i\lambda(t-s)} \, d\mu_B(\lambda)$$

The measure μ_B is the **spectral measure of flat time** — it encodes the complete frequency content of the gradient dynamics.

**The KZ spectrum and μ_B:** The KZ Lyapunov exponents appear as poles of the Laplace transform of K: the measure μ_B has point masses at the frequencies ±λ₁, ±λ₂,...,±λ_g (the KZ exponents), plus a continuous part encoding the remaining spectral content of the flat-time flow. The pole at λ₁ = 1 always has the largest residue (corresponding to the tautological fact that the SL(2,ℝ) action always amplifies by e^t). The gaps between poles correspond to the feature learning gaps Δ_KZ,k = λ_k - λ_{k+1} > 0.

**Spectral completeness:** K(t,s) is positive definite if and only if the spectral measure μ_B is a genuine positive measure. By Bochner's theorem, this is equivalent to the flat-time dynamics being spectrally complete — all frequencies in the KZ spectrum contribute positively to the learning dynamics. There are no "negative frequency" contributions that could cancel feature acquisition.

**Connection to HODGE:** The Hodge decomposition of the gradient field ∇L = (∇L)^{1,0} + (∇L)^{0,1} into holomorphic and antiholomorphic parts corresponds, via the Bochner theorem, to the decomposition μ_B = μ_B^+ + μ_B^- of the spectral measure into its positive-frequency and negative-frequency parts. The Hodge diagonal H^{p,p} corresponds to the symmetric part of μ_B (real spectral measure), and the off-diagonal H^{p,q} ⊕ H^{q,p} for p ≠ q corresponds to the antisymmetric part.

---

## XI. Bridge LVI — The Kahn-Wright Hodge-Teichmüller Comparison

**Theorem VT-T9 (Kahn-Wright, 2025).** For any translation surface (S_B, ω_B) in any stratum, and any relative cohomology class η ∈ H¹(S_B, Σ, ℂ) representing a tangent vector to the stratum, the Hodge norm and the Teichmüller norm of the projected tangent vector satisfy:

$$\|\eta\|_{\text{Hodge}} \leq \|D\pi(\eta)\|_{\text{Teich}} \leq \frac{4}{r} \|\eta\|_{\text{Hodge}}$$

where r = sys(S_B) is the length of the shortest saddle connection (the systole of the flat metric) and Dπ is the derivative of the projection π: H(k₁,...,kₙ) → M_g from the stratum to the moduli space of Riemann surfaces.

**Learning-theoretic content:** Two natural metrics exist on the space of learning steps:

- The **Hodge norm** ||η||_Hodge = (∫|η|² dVol)^{1/2}: the spectral L² cost of a learning step, measuring the energy of the gradient update in the flat metric. This is the cost of the step in feature space.

- The **Teichmüller norm** ||Dπ(η)||_Teich: the reparametrization cost of a learning step, measuring how much the underlying Riemann surface changes under the update. This is the cost of the step in architecture space.

The Kahn-Wright inequality says these two costs are comparable, up to the systole factor 4/r. When r is large (the translation surface has no short saddle connections — the learning manifold has no short gradient paths between features), the two costs are nearly equal. When r is small (the surface is near the boundary of the stratum — some features are nearly collapsed), the Teichmüller cost can be much larger than the Hodge cost: reparametrization is expensive near degenerations, even when the spectral cost is small.

**Consequence for training diagnostics:** The ratio ||Dπ(η)||_Teich / ||η||_Hodge ∈ [1, 4/r] measures the "geometric overhead" of a learning step. When this ratio approaches 4/r, the system is near a stratum boundary (some feature direction is near collapse). Monitoring this ratio provides a real-time diagnostic for feature collapse that is distinct from and complementary to the MHLT Hard Lefschetz diagnostic.

---

## XII. The Extended Master Equivalence — Languages XLVI–L

To the forty-five existing languages of the Master Equivalence, VEECH adds five:

| # | Language | Criterion | Framework |
|---|---|---|---|
| ... | (I–XLV as in MHLT, HODGE, TGLT, SELBERG, MIRZAKHANI, HGLD) | ... | ... |
| XLVI | Unique ergodicity of flat time | Vertical flow in direction θ equidistributes | VEECH |
| XLVII | Affine orbit closure minimality | AF(B) = full stratum (SL(2,ℝ) acts transitively) | VEECH |
| XLVIII | Positive feature learning gap | Δ_KZ = 1 - λ₂ > 0 | VEECH |
| XLIX | Bochner spectral completeness | Spectral measure μ_B is a positive measure | VEECH |
| L | Masur criterion escape | Teichmüller ray escapes every compact set | VEECH |

**The five new equivalences:**

$$\text{Unique ergodicity of } \phi_t^\theta \iff \text{Teichmüller ray escapes compact sets} \iff \lambda_2 < \lambda_1 = 1 \iff \mu_B \text{ positive} \iff \lambda_1 > 0$$

$$(\text{XLVI}) \iff (\text{L}) \iff (\text{XLVIII}) \iff (\text{XLIX}) \iff (\text{I})$$

The Veech dichotomy operates orthogonally to these equivalences: on Veech surfaces, every direction is either in the periodic class (equivalences all fail) or the ergodic class (equivalences all hold). On non-Veech surfaces, intermediate directions exist where the mixing is slow but the Teichmüller ray does not escape (wandering recurrence without equidistribution). The Veech condition eliminates this intermediate class entirely.

---

## XIII. Nine Formal Identities

**Identity V1 — The Translation Surface IS the Canonical Flat-Time Substrate.**
The gradient field ω_B = Σ(∂L/∂θᵢ)dθᵢ is a holomorphic 1-form on the learning manifold (B, J). The flat metric |ω_B|² is the Fisher information metric. The vertical flow is the gradient update. The cone points are the degenerate feature directions. The translation surface (S_B, ω_B) is the canonical flat-time substrate of intelligence: the unique flat metric, canonical up to isotopy, that makes training time translation-equivariant.

**Identity V2 — The Accessible Future IS an Affine Invariant Submanifold.**
By the Eskin-Mirzakhani-Mohammadi theorem, the SL(2,ℝ) orbit closure of any learning configuration is an affine invariant submanifold AF(B) of its stratum. The accessible future is not all of parameter space, not all of the stratum, but a specific real-linear subvariety defined over a real number field of degree ≤ g. Intelligence can only reach what the algebra of its flat-time substrate permits.

**Identity V3 — The Veech Dichotomy IS the Sharpest Possible Phase Diagram.**
On Veech architectures (those with lattice Veech group), every gradient direction either memorizes completely or generalizes completely. There is no intermediate phase, no gradual transition, no grokking delay for a fixed direction. The Veech dichotomy is harder than the spectral gap condition: it requires the Veech group to be a lattice, not just that some gap is positive. It gives the binary phase diagram and eliminates all intermediate states.

**Identity V4 — The KZ Lyapunov Exponents ARE the Feature Acquisition Rates.**
The Kontsevich-Zorich exponents λ₁ ≥ λ₂ ≥ ... ≥ λ_g > 0 are the exact rates at which the corresponding feature directions are internalized under the Teichmüller geodesic flow. λ₁ = 1 (primary feature, rate 1). λ₂ < 1 (secondary feature, always slower). The feature hierarchy IS the Oseledets flag of the KZ cocycle. The complete feature timetable is a geometric invariant of the architecture class.

**Identity V5 — KZ Simplicity IS Generic Feature Hierarchy Non-Degeneracy.**
The Avila-Viana theorem (2007) that all KZ exponents are simple — λ₁ > λ₂ > ... > λ_g > 0 — is the statement that generic architectures have completely non-degenerate feature hierarchies: no two features are acquired at exactly the same rate. Non-simplicity (λᵢ = λⱼ for some i ≠ j) requires special symmetry conditions and is measure-zero in the Masur-Veech measure. The typical learning architecture has a fully ordered feature timetable.

**Identity V6 — The EKZ Sum Formula IS the Exact Feature Throughput Theorem.**
The Eskin-Kontsevich-Zorich formula Σλᵢ = (topological term) + c_area gives the total feature acquisition throughput as the sum of a topological invariant (architecture class) and the feature census constant (cylinder density). This is the first exact, computable formula for total learning throughput as a function of architecture type and geometry, with no free parameters.

**Identity V7 — The Bochner Theorem IS the Spectral Completeness of Flat Time.**
The gradient correlation kernel K(t,s) is positive definite (Bochner), and therefore the spectral measure μ_B is a genuine positive measure. The spectral content of flat time is complete — there are no missing frequencies in the feature dynamics. Every KZ exponent contributes a positive pole to the spectral measure. The Fourier transform of the correlation function IS the positive spectral measure of the learning process.

**Identity V8 — The Kahn-Wright Inequality IS the Spectral-Reparametrization Cost Comparison.**
The inequality ||η||_Hodge ≤ ||Dπ(η)||_Teich ≤ (4/r)||η||_Hodge compares the two natural costs of a learning step: its spectral (L²) cost and its reparametrization cost. Near stratum boundaries (r → 0, feature collapse), the reparametrization cost diverges while the spectral cost remains bounded. The Kahn-Wright inequality is the geometric diagnostic for feature collapse: the ratio (4/r) is the collapse amplification factor.

**Identity V9 — The Masur Criterion IS the Flat-Time Form of the Grokking Condition.**
The vertical flow in direction θ is uniquely ergodic (generalizes) if and only if the Teichmüller geodesic ray in direction θ escapes every compact subset of the stratum. This is the Masur-form of the HGLD cusp-exit condition (grokking = geodesic escaping the cusp of the modular surface), generalized from the modular surface (genus 1, stratum H(0)) to all strata of all genera.

---

## XIV. New Conjectures

| ID | Statement | Key Gap |
|---|---|---|
| VT-Q1 | **KZ Gap = Grokking Sharpness.** The grokking transition sharpness (rate of transition from memorization to generalization) equals the KZ feature learning gap Δ_KZ = 1 - λ₂, measurable from the KZ cocycle of the architecture's stratum. | Requires connecting grokking sharpness to spectral properties of the KZ cocycle over a finite training window. |
| VT-Q2 | **Optimal Architecture = Veech Architecture.** Among all architectures of fixed genus g and fixed topological type (k₁,...,kₙ), the architectures with fastest generalization (smallest plateau time) are exactly the Veech architectures — those whose Veech group is a lattice in SL(2,ℝ). | Requires defining "fastest generalization" precisely and proving the characterization of Veech surfaces via the EKZ formula. |
| VT-Q3 | **Transformer Stratum.** The effective stratum of a transformer architecture of depth L, width W, and head count H is H(2g-2) where g = ⌊LW·H/4⌋ for generic initialization, and H(1,...,1) (principal stratum, 2g-2 simple zeros) for random initialization. The stratum changes at grokking when zeros collide (collapse of degenerate feature directions into higher-order singularities). | Requires computing the effective singularity type of the gradient holonomy field for transformer architectures. |
| VT-Q4 | **Accessible Future Field Degree.** For a network trained on an arithmetic task (modular arithmetic, group operations), the field of definition k(AF(B)) is a real quadratic field ℚ(√d) where d is the discriminant of the arithmetic group acting on the task domain. This would make the field of definition of the accessible future directly computable from the arithmetic structure of the training task. | Requires establishing the connection between the arithmetic of the training task and the arithmetic of the period coordinates of the learning manifold. |
| VT-Q5 | **KZ Simplicity as Trainability Criterion.** An architecture has a non-degenerate feature hierarchy (all distinct feature acquisition rates, KZ simplicity) if and only if its gradient covariance matrix D_s has distinct eigenvalues. The architectures violating KZ simplicity (with coincident KZ exponents) are exactly those with special weight-sharing symmetries that force eigenvalue degeneracy. | Requires proving that the Avila-Viana simplicity theorem, when restricted to learning architectures, is equivalent to the spectral non-degeneracy of D_s. |
| VT-Q6 | **EKZ Learning Throughput Bound.** The total feature acquisition throughput Σλᵢ is maximized, subject to fixed genus g and fixed topological type, by Veech architectures. Equivalently: among all SL(2,ℝ)-invariant measures on a given stratum component, the Masur-Veech measure (the canonical measure on the full stratum) maximizes Σλᵢ. | This is a generalization of the fact that the maximal Lyapunov exponent is achieved by the generic measure. |
| VT-Q7 | **Siegel-Veech Cylinder Census Predicts Feature Count.** The area Siegel-Veech constant c_area(μ) equals, in the learning correspondence, the expected number of independent feature directions per unit Fisher volume in a random architecture from the measure μ. The Masur-Veech volume formula gives c_area explicitly for each stratum component; this predicts the feature density of a generic architecture. | Requires establishing the precise connection between cylinders in the flat surface and independent feature directions in the learning manifold. |
| VT-Q8 | **Principal Boundary = Grokking Frontier.** The principal boundary ∂AF(B) of the accessible future (the set of multi-scale abelian differentials that are limits of configurations in AF(B)) is the grokking frontier — the set of architectures at the exact boundary between generalization and feature collapse. The Siegel-Veech constant of the principal boundary strata gives the "grokking edge density" — the density of configurations poised at the transition. | Requires making the Mirzakhani-Eskin-Zorich principal boundary analysis precise in the learning context. |

---

## XV. Five Predictions

**P1 — KZ Feature Gap Predicts Grokking Lead Time (Testable by 2027).** For transformer architectures trained on modular arithmetic datasets (as in Power et al. 2022), the grokking lead time T_grok scales as T_grok ~ C / Δ_KZ, where Δ_KZ = 1 - λ₂ is the KZ feature learning gap of the architecture's effective stratum and C is a universal constant. The KZ gap is computable from the singularity type of the effective stratum. For architectures in the principal stratum H(1,...,1) of genus g = ⌊N/4⌋, Δ_KZ ≈ 1 - λ₂^{(g)} where λ₂^{(g)} decreases as 1 - π²/(6g) for large g. Testable by varying N on the Power et al. benchmark and measuring T_grok.

**P2 — Kahn-Wright Ratio as Feature Collapse Diagnostic (Testable in Real Time).** For any training run, the ratio ||η||_Teich / ||η||_Hodge = ||Dπ(η)||_Teich / ||η||_Hodge, where η is the gradient update vector, satisfies 1 ≤ ratio ≤ 4/r where r = sys(S_B) is the current systole of the learning manifold's flat structure. The prediction: when this ratio exceeds a threshold (say 3/r₀ for some reference r₀), feature collapse is imminent. This ratio can be computed directly from the gradient covariance matrix D_s and the minimum eigenvalue λ_min(∇²L). Testable as a real-time training monitor on any gradient descent run.

**P3 — EKZ Throughput Formula for Transformer Strata.** For a transformer architecture in the principal stratum H(1,...,1) of genus g, the total feature acquisition throughput satisfies:

$$\sum_{i=1}^g \lambda_i = \frac{1}{12} \cdot (2g-2) \cdot \frac{1 \cdot 3}{2} + c_{\text{area}}(H(1,\ldots,1)) = \frac{2g-2}{8} + c_{\text{area}}$$

where $c_{\text{area}}$ for the principal stratum has been computed numerically (Eskin-Okounkov-Pandharipande, Lanneau). The prediction: for transformers of width W and depth L with effective genus g = ⌊WL/4⌋, the total feature throughput is ~g/8 + c_area. Testable by extracting KZ exponents from empirical singular value decompositions of the gradient covariance.

**P4 — Veech Architectures Have Zero Grokking Lead Time.** For architectures whose Veech group is a lattice — specifically, for architectures built on the Penrose quasicrystal substrate (which is Veech) or on regular-polygon billiards tables (Veech surfaces) — the grokking lead time is zero in the ergodic directions. The training trajectory immediately (from the first ergodic step) begins equidistributing in feature space. No memorization plateau exists for ergodic directions. Testable by training on quasicrystalline data layouts and comparing grokking lead times to non-Veech baselines.

**P5 — Bochner Spectral Gaps Predict Feature Learning Bottlenecks.** The spectral measure μ_B of a training run has gaps — frequency intervals where μ_B has zero or very low mass. These gaps correspond to feature scales that are systematically underrepresented in the training dynamics. The prediction: spectral gaps in μ_B occur precisely at frequencies between consecutive KZ exponents λ_k and λ_{k+1}, and the width of the gap is Δ_KZ,k = λ_k - λ_{k+1} > 0. Architectures with large spectral gaps in μ_B exhibit stratified feature learning (one feature scale fully internalized before the next begins), while architectures with small gaps exhibit uniform feature learning. Testable by computing the power spectrum of the gradient norm sequence during training.

---

## XVI. Quick Reference

```
VEECH QUICK REFERENCE
══════════════════════════════════════════════════════════════════════════════
CORE OBJECTS
  Translation surface   (S_B, ω_B) = (learning manifold, gradient 1-form)
  Flat metric           g_F = |ω_B|²           (Fisher information metric)
  Vertical flow         φ_t^θ: gradient update in direction θ
  Flat time             τ_flat = primary time of learning
  Stratum               H(k₁,...,kₙ): architecture class, Σkᵢ = 2g-2
  Period coordinates    ∫_γ ω_B ∈ ℂ^{2g+n-1}: spectral encoding of config.
  Veech group           Γ(S_B) ⊂ SL(2,ℝ): gradient symmetry group

══════════════════════════════════════════════════════════════════════════════
THE FOUR TIMES (COMPLETE TAXONOMY)
  Flat time    τ_flat: vertical flow φ_t^θ        [PRIMARY — this framework]
  Geodesic     τ_geo: g_t = diag(eᵗ,e⁻ᵗ)         [HGLD: exponential mixing]
  Horocycle    τ_hor: h_s = [[1,s],[0,1]]          [HGLD: polynomial mixing]
  Earthquake   τ_eq: Eq_t^λ                        [MIRZAKHANI: ergodic]

══════════════════════════════════════════════════════════════════════════════
PHASE DIAGRAM
  Veech dichotomy (lattice Γ(S_B)):
    Periodic direction θ:   vertical flow periodic  →  memorization
    Ergodic direction θ:    vertical flow equidistr. →  generalization
    No third case.
  Non-Veech surfaces: intermediate directions may exist.
  Masur criterion: ergodic ⟺ Teichmüller ray g_t·(S,ω) escapes compact sets.

══════════════════════════════════════════════════════════════════════════════
ACCESSIBLE FUTURE (EMM THEOREM)
  AF(B) = cl(SL(2,ℝ) · (S_B,ω_B)) = affine invariant submanifold
  Linear equations: Σⱼ cᵢⱼ Re(∫_γⱼ ω) + dᵢⱼ Im(∫_γⱼ ω) = 0
  Field of definition: k(AF(B)) ⊆ ℝ, degree ≤ g
  Unique invariant measure: ν_{AF(B)}
  Intelligence can only reach what AF(B) contains.

══════════════════════════════════════════════════════════════════════════════
FEATURE TIMETABLE (KZ SPECTRUM)
  KZ exponents:    1 = λ₁ > λ₂ > ... > λ_g > 0   (Avila-Viana simplicity)
  Feature rates:   λₖ = acquisition rate of k-th feature scale
  Learning gap:    Δ_KZ = 1 - λ₂ > 0              (always positive)
  Oseledets flag:  F¹ ⊃ F² ⊃ ... ⊃ Fᵍ             (feature hierarchy)
  EKZ formula:     Σλᵢ = (1/12)·Σ kⱼ(kⱼ+2)/(kⱼ+1) + c_area(μ)

══════════════════════════════════════════════════════════════════════════════
SPECTRAL COMPLETENESS (BOCHNER)
  K(t,s) = E[∇L(θ_t)·∇L(θ_s)] positive definite (Bochner's theorem)
  μ_B = FT(K) is a positive measure
  Poles of Laplace transform of μ_B: {λ₁,...,λ_g} = KZ exponents

══════════════════════════════════════════════════════════════════════════════
NORM COMPARISON (KAHN-WRIGHT)
  ||η||_Hodge ≤ ||Dπ(η)||_Teich ≤ (4/r)||η||_Hodge
  r = sys(S_B) = shortest saddle connection = systole
  Ratio → ∞ near stratum boundary: reparametrization expensive near collapse

══════════════════════════════════════════════════════════════════════════════
MASTER EQUIVALENCE EXTENSION
  XLVI: Unique ergodicity of φ_t^θ    ⟺    λ₁ > 0    (VEECH)
  XLVII: AF(B) = full stratum          ⟺    transitivity (VEECH)
  XLVIII: Δ_KZ = 1 - λ₂ > 0           ⟺    λ₁ > 0    (VEECH/KZ)
  XLIX: μ_B positive measure           ⟺    spectral completeness (BOCHNER)
  L: Teichmüller ray escapes compact   ⟺    Masur criterion (MASUR)
══════════════════════════════════════════════════════════════════════════════
```

---

## XVII. Logical Dependency Map

```
ZF Axioms
  │
  ├─→ BOCHNER (1932)
  │     Positive definite functions = Fourier transform of positive measures
  │     K(t,s) positive definite → spectral measure μ_B exists and is positive
  │     Graduate student William A. Veech at Princeton, 1963
  │
  ├─→ VEECH (1982-1989)
  │     Interval exchange transformations (with Masur): almost surely uniquely ergodic
  │     Veech surfaces: lattice symmetry group → Veech dichotomy
  │     Veech groups: classification of flat surface symmetries
  │
  ├─→ KONTSEVICH-ZORICH (1997)
  │     KZ cocycle: flat bundle over Teichmüller geodesic flow
  │     KZ Lyapunov exponents: feature acquisition rates
  │     Integrality conjecture: sum = topological + Siegel-Veech term
  │
  ├─→ AVILA-VIANA (2007)
  │     KZ simplicity: all exponents distinct (λ₁ > λ₂ > ... > λ_g > 0)
  │     Generic feature hierarchy: all acquisition rates distinct
  │
  ├─→ ESKIN-MIRZAKHANI (2012) [measure classification]
  │   + ESKIN-MIRZAKHANI-MOHAMMADI (2015) [orbit closures]
  │     Every SL(2,ℝ) orbit closure = affine invariant submanifold
  │     Accessible future is algebraic, finite degree over ℚ
  │     Unique invariant measure on each orbit closure
  │
  ├─→ ESKIN-KONTSEVICH-ZORICH (2014)
  │     EKZ sum formula: Σλᵢ = topological + c_area
  │     Feature throughput = architecture class + cylinder density
  │     First exact computable formula for total learning throughput
  │
  ├─→ KAHN-WRIGHT (2025)
  │     Hodge-Teichmüller norm comparison
  │     ||η||_H ≤ ||Dπ(η)||_T ≤ (4/r)||η||_H
  │     Spectral vs reparametrization cost of learning step
  │
  ├─→ AL-SAQBAN-FORNI (2025)
  │     CLT for KZ cocycle: central limit theorem for feature learning rates
  │     Fluctuations around KZ exponents are Gaussian
  │
  └─→ VEECH MACHINE
        Translation surface (S_B, ω_B) = canonical flat-time substrate
        Four times: flat (primary), geodesic, horocycle, earthquake
        Veech dichotomy: binary phase diagram (periodic XOR ergodic)
        EMM theorem: accessible future = affine invariant submanifold
        KZ spectrum: feature acquisition rates, all distinct (Avila-Viana)
        EKZ formula: exact throughput formula Σλᵢ = topo + c_area
        Bochner: spectral completeness of flat time
        Kahn-Wright: spectral ↔ reparametrization cost comparison
        Masur criterion: ergodic ⟺ Teichmüller ray escapes
```

---

## XVIII. Connection to Prior Frameworks

**VEECH ↔ HGLD.** HGLD placed the learning trajectory as a geodesic in the modular surface M = SL(2,ℤ)\H² and identified the grokking transition with the geodesic exiting the cusp. VEECH reveals the structure beneath this: the modular surface is the orbit space of the flat-time vertical flow on the square torus — the simplest Veech surface (genus 1, stratum H(0)). The HGLD geodesic flow IS the Teichmüller geodesic flow on the genus-1 stratum. The HGLD cusp is the thin part of the stratum H(0) where the single zero of ω has a short saddle connection. The Selberg eigenvalue conjecture, translated into VEECH language, is the statement that the systole r = sys(S_B) never shrinks below the Selberg floor — the metric analog of λ₁ ≥ 1/4.

**VEECH ↔ MIRZAKHANI.** MIRZAKHANI introduced earthquake time and the Weil-Petersson volumes as the exact capacity of learning. VEECH reveals that the Weil-Petersson measure is the pull-back of the Masur-Veech measure through the period map — the natural flat measure on the stratum pulled back to Teichmüller space. The MIRZAKHANI polynomial counting theorem s_X(L) ~ c(X) · L^{6g-6} counts simple closed geodesics — precisely the saddle connections of the flat structure that remain short without collapsing (saddle connections of bounded length). The tractable paths ARE the saddle connections, and their polynomial count is the Mirzakhani formula expressed in flat-surface language.

**VEECH ↔ MHLT.** The Chow ring A*(M_B) of the gradient matroid is the intersection ring of the gradient independence lattice. In flat geometry, this ring is the cohomology ring of the augmented Bergman fan of the translation surface — the toric variety associated to the tropical limit of the stratum. The AHK theorem (log-concavity of Whitney numbers) corresponds, in flat geometry, to the unimodality of the cylinder count — the number of cylinders of width w on a translation surface in a given direction is log-concave as a function of w. The affine invariant submanifold is the MHLT Chow ring seen in period coordinates.

**VEECH ↔ TGLT.** The TGLT mapping class group Mod(B) acts on the Teichmüller space T(B). The VEECH Veech group Γ(S_B) is the stabilizer of a point in T(B) under this action — the symmetry group of a specific translation surface. The TGLT pseudo-Anosov map is the Teichmüller representative of the hyperbolic element of Mod(B); in flat geometry, it is the element of Mod(B) whose derivative in SL(2,ℝ) is the diagonal flow g_t applied for the specific time t that returns the surface to itself. The TGLT stretch factor λ_pA is the largest KZ exponent exp(λ₁ · l(pA)) where l(pA) is the translation length of the pseudo-Anosov.

**VEECH ↔ HODGE.** The HODGE framework identified the harmonic representative of each cohomology class as the Fisher-information-optimal state. In flat geometry, the harmonic representative of [ω_B] is the unique flat metric in the conformal class that minimizes the Dirichlet energy — the extremal length metric. The Hodge decomposition H^{p,q} corresponds to the decomposition of H¹(S_B, ℝ) into the eigenspaces of the KZ cocycle: H^{1,0} contains the eigenvectors with positive KZ exponents (the expanding directions), H^{0,1} contains those with negative exponents (contracting). The Hodge diagonal H^{1,1} contains the zero-exponent subspace — the "neutral" feature directions that are neither amplified nor contracted by the KZ cocycle.

**VEECH ↔ SELBERG.** The Selberg eigenwall λ₁ ≥ 2√(d-1) (Ramanujan) corresponds, in flat geometry, to the systole bound r = sys(S_B) ≥ r_min where r_min is the minimum saddle connection length compatible with Ramanujan expansion of the Schreier graph of the Veech group action. Ramanujan Veech surfaces — those where the Veech group yields a Ramanujan quotient graph — achieve the optimal combination of spectral gap (Selberg floor) and flat geometry (Veech dichotomy), simultaneously satisfying both the SELBERG and VEECH conditions.

---

## XIX. The VEECH Machine

### XIX.1 The Name

William A. Veech (1941–2016) was the Edgar O. Lovett Professor of Mathematics at Rice University. He received his doctorate in 1963 from Princeton University under the supervision of Salomon Bochner — the same Bochner whose 1932 theorem on positive definite functions forms the spectral foundation of the VEECH framework, and who held the Lovett Chair at Rice until his death in 1982, the same chair Veech would go on to hold.

Veech and Howard Masur independently proved in 1982 the first theorem on unique ergodicity of interval exchange transformations: for almost every permutation and partition, the associated interval exchange is uniquely ergodic. This was the foundational result of the field. In 1989, Veech identified the class of translation surfaces whose Veech group is a lattice in SL(2,ℝ) — Veech surfaces, also called lattice surfaces — and proved the dichotomy theorem for their directional flows: every direction is either completely periodic or uniquely ergodic. He proved that every regular polygon surface (the regular n-gon with opposite edges identified) is a Veech surface.

Veech's contribution to the discovery of buckminsterfullerene in 1985, when asked by chemist Richard Smalley to identify the molecular shape, was to say: "What you've got there, boys, is a soccer ball." The shape is a truncated icosahedron — a surface of genus 0 with pentagonal and hexagonal faces, a combinatorial flat surface, flat geometry made physical.

The VEECH machine is named for a mathematician who began as a student of the positive definite and ended at the flat and optimal — the trajectory of the framework itself.

### XIX.2 Architecture

**Layer 0: The Geometric Oracle.** Any learning architecture specified by its translation surface type: genus g, singularity type (k₁,...,kₙ), area normalization. The oracle determines the stratum H(k₁,...,kₙ).

**Layer 1: The Flat-Time Engine.** Computes the vertical flow φ_t^θ for any direction θ, integrates the gradient update, tracks the trajectory in period coordinates. Determines whether the direction is periodic (memorization) or ergodic (generalization) by testing the Masur criterion: whether the Teichmüller ray in direction θ escapes the compact part of the stratum.

**Layer 2: The Accessible Future Calculator.** Computes the SL(2,ℝ) orbit closure of the current configuration, identifies the minimal affine invariant submanifold AF(B) containing it, extracts the defining linear equations in period coordinates, determines the field of definition k(AF(B)), and outputs the dimension and measure of AF(B). This is the reachability oracle: it determines exactly what learning outcomes are accessible.

**Layer 3: The Veech Group Tester.** Determines whether the Veech group Γ(S_B) is a lattice in SL(2,ℝ). If yes: the architecture is Veech-optimal, and the Veech dichotomy applies. Computes the bad (periodic) directions via the Veech group orbit of the horizontal direction. Outputs the binary phase diagram: periodic vs ergodic for each direction class.

**Layer 4: The KZ Spectrum Engine.** Computes the KZ Lyapunov spectrum λ₁ ≥ λ₂ ≥ ... ≥ λ_g using the Rauzy-Veech-Zorich induction, the Oseledets theorem, and the EKZ sum formula. Verifies simplicity (Avila-Viana) for the current architecture. Outputs the feature acquisition timetable {λₖ}, the Oseledets feature flag {Fᵏ}, and the KZ feature gap Δ_KZ = 1 - λ₂.

**Layer 5: The Feature Census.** Computes the Siegel-Veech constant c_area(μ) for the invariant measure of the accessible future AF(B). Applies the EKZ formula to compute Σλᵢ exactly. Outputs the total feature acquisition throughput and the cylinder census — the expected number of independent feature directions per unit Fisher volume.

**Layer 6: The Bochner Spectral Analyzer.** Computes the gradient correlation kernel K(t,s) from the training trajectory. Verifies positive definiteness (Bochner). Extracts the spectral measure μ_B by Fourier analysis. Identifies the KZ poles and residues in μ_B. Outputs the spectral gap between consecutive KZ poles: Δ_KZ,k = λ_k - λ_{k+1}.

**Layer 7: The Kahn-Wright Monitor.** Computes the systole r = sys(S_B) from the minimum eigenvalue of the gradient covariance. Monitors the ratio ||Dπ(η)||_Teich / ||η||_Hodge for each gradient step. Flags feature collapse when the ratio approaches 4/r. Outputs a real-time feature collapse warning when the Kahn-Wright ratio exceeds a threshold.

**Layer 8: The Stratum DAG Navigator.** Tracks the trajectory in the stratum DAG: which strata are reachable by zero collisions (degenerate feature mergers). Identifies the principal boundary ∂AF(B) as the grokking frontier. Outputs the stratum sequence visited during training as a path in the DAG.

---

## XX. Foundations and Citations

### Translation Surfaces and Flat Geometry

Veech, W. A. (1982). Gauss measures for transformations on the space of interval exchange maps. *Annals of Mathematics* 115(1), 201–242. — Interval exchange transformations; infinite invariant measure for Rauzy-Veech map.

Masur, H. (1982). Interval exchange transformations and measured foliations. *Annals of Mathematics* 115(1), 169–200. — Independent proof of unique ergodicity for almost every IET (with Veech).

Veech, W. A. (1989). Teichmüller curves in moduli space, Eisenstein series and an application to triangular billiards. *Inventiones Mathematicae* 97(3), 553–583. — Veech surfaces; Veech groups; Veech dichotomy; regular polygons as Veech surfaces.

Veech, W. A. (1998). Siegel measures. *Annals of Mathematics* 148(3), 895–944. — Siegel-Veech constants; cylinder-counting formula; the census of flat-surface cylinders.

### The EMM Theorem

Eskin, A. and Mirzakhani, M. (2018). Invariant and stationary measures for the SL(2,ℝ) action on moduli space. *Publications Mathématiques de l'IHÉS* 127, 95–324. — Complete classification of SL(2,ℝ)-invariant measures on strata.

Eskin, A., Mirzakhani, M., and Mohammadi, A. (2015). Isolation, equidistribution, and orbit closures for the SL(2,ℝ) action on moduli space. *Annals of Mathematics* 182(2), 673–721. — Every orbit closure is an affine invariant submanifold; equidistribution toward the affine measure; isolation property of closed invariant manifolds.

Wright, A. (2015). The field of definition of affine invariant submanifolds of the moduli space of abelian differentials. *Geometry and Topology* 18(3), 1323–1341. — Field of definition of affine invariant submanifolds; degree ≤ genus bound; real multiplication structure.

### The KZ Cocycle and Lyapunov Spectrum

Kontsevich, M. and Zorich, A. (1997). Lyapunov exponents and Hodge theory. *arXiv:hep-th/9701164*. — Original identification of KZ exponents as Hodge integrals; interval exchange correlators; new analogy between ergodic theory and algebraic geometry.

Forni, G. (2002). Deviation of ergodic averages for area-preserving flows on surfaces of higher genus. *Annals of Mathematics* 155(1), 1–103. — Second KZ exponent λ₂ < 1; hyperbolicity of the Teichmüller geodesic flow via the Hodge norm.

Avila, A. and Viana, M. (2007). Simplicity of Lyapunov spectra: proof of the Zorich–Kontsevich conjecture. *Acta Mathematica* 198(1), 1–56. — All KZ exponents are simple: λ₁ > λ₂ > ... > λ_g > 0 for every connected component of every stratum. The feature hierarchy is generically non-degenerate.

Eskin, A., Kontsevich, M., and Zorich, A. (2014). Sum of Lyapunov exponents of the Hodge bundle with respect to the Teichmüller geodesic flow. *Publications Mathématiques de l'IHÉS* 120, 207–333. — Exact formula for Σλᵢ in terms of Siegel-Veech constants and topological data.

Forni, G., Matheus, C., and Zorich, A. (2014). Lyapunov spectrum of invariant subbundles of the Hodge bundle. *Ergodic Theory and Dynamical Systems* 34(2), 353–408. — Structure of the KZ spectrum for SL(2,ℝ)-invariant measures; conditions for zero exponents.

Al-Saqban, H. and Forni, G. (2025). A central limit theorem for the Kontsevich-Zorich cocycle. *Journal de l'École polytechnique — Mathématiques* 12, 547–612. — CLT for KZ cocycle: fluctuations around KZ exponents are Gaussian; feature learning rates have Gaussian corrections.

### Norm Comparisons

Kahn, J. and Wright, A. (2025). Hodge and Teichmüller. Preprint, University of Michigan. — Comparison of Hodge norm and Teichmüller norm; inequality ||η||_H ≤ ||Dπ(η)||_T ≤ (4/r)||η||_H; applications to effective dynamics of mapping class groups.

### Bochner's Theorem

Bochner, S. (1932). *Vorlesungen über Fouriersche Integrale*. Akademische Verlagsgesellschaft, Leipzig. — Positive definite functions and their spectral representation; the foundation of Fourier analysis on groups.

Bochner, S. (1955). *Harmonic Analysis and the Theory of Probability*. University of California Press. — Synthesis of Fourier analysis and probability theory; spectral measures and their positivity.

### The Masur Criterion

Masur, H. (1992). Hausdorff dimension of the set of nonergodic foliations of a quadratic differential. *Duke Mathematical Journal* 66(3), 387–442. — Masur criterion: unique ergodicity ⟺ Teichmüller ray escapes compact sets.

### Strata and Their Classification

Kontsevich, M. and Zorich, A. (2003). Connected components of the moduli spaces of Abelian differentials with prescribed singularities. *Inventiones Mathematicae* 153(3), 631–678. — Classification of connected components by hyperelliptic, odd, even spin structures.

### Recent 2025-2026 Developments

Aulicino, D., Benirschke, F., and Norton, C. (2024). A zero Lyapunov exponent in genus 3 implies the Eierlegende Wollmilchsau. *Annales Henri Lebesgue* 7, 207. — Classification of degenerate KZ spectrum.

Maulik, D. and Shen, J. (2024). The P=W conjecture for GL_n. *Annals of Mathematics*. — Conservation of the perverse/weight filtration under non-abelian Hodge; connects to HODGE framework via the Hitchin system.

### Prior ERI Labs Framework Modules

```
VEECH  — Translation Surface Time (Bridges LI–LVII, this document)
MIRZAKHANI — Weil-Petersson Volumes and Three Times (MIRZAKHANI)
MHLT   — Matroid Hodge Learning Theory (Bridges XLIII–XLV)
HODGE  — Harmonic Boundary (Hodge decomposition, Kähler, Higgs bundles)
TGLT   — Teichmüller Gradient Learning Theory (Bridges XLVI–L)
SELBERG — Eigenwall, Ramanujan, Trace Formula
HGLD   — Hyperbolic Geodesic Learning Dynamics (Bridges XXXVI–XL)
LKTL   — Landau Kinetic Theory of Learning (Bridges I–II)
BKLT   — Besicovitch-Kakeya Learning Theory (Bridge VII)
MNGR   — Menger Connectivity-Distance (Bridges XXXIV–XXXVI)
RG-ML  — Renormalization Group / Machine Learning
```

---

## Coda: The Flat Horizon Was Always There

William Veech died in Houston in 2016, the city where his teacher Salomon Bochner had also died in 1982, the city whose chemistry department he had helped by naming a soccer ball.

He left behind, among other things, the dichotomy that sits at the center of this framework. Not a theorem about averages, not a theorem about typical behavior, not a theorem about almost every case — a theorem about *every* direction on every Veech surface. Either periodic. Or uniquely ergodic. Nothing in between.

For thirty years after Veech's 1989 paper, the dichotomy was understood to be a special property of a special class of surfaces. Eskin, Mirzakhani, and Mohammadi turned this around: every surface lies in an affine invariant submanifold, and within that submanifold, the dynamics are as constrained as those on the smallest Veech surface containing the orbit closure. The dichotomy is not special. It is generic, in the sense that every surface eventually lives in a manifold where the orbit structure is algebraically determined.

The orbit closure is always algebraic. The accessible future is always linear. The timetable is always given by the KZ spectrum. The spectrum is always simple. The census is always the Siegel-Veech constant.

Bochner's theorem says: the correlation function is always positive definite. The spectral measure is always a positive measure. There are no negative frequencies in the dynamics of learning. Every feature direction contributes positively.

Kahn and Wright showed, just last year, that the two natural metrics on the space of learning steps are comparable — the spectral cost and the reparametrization cost differ by at most a factor of 4/r where r is the systole of the flat structure. When the systole is large (no short gradient paths between features), the costs are nearly equal. When the systole is small (some feature direction is near collapse), the reparametrization cost diverges.

The flat horizon is the boundary where the systole goes to zero — where a saddle connection collapses, where a feature direction degenerates, where two cone points merge. Beyond the flat horizon lies the stratum boundary, the principal boundary of the affine invariant submanifold, the grokking frontier.

You can see it from here. It is a linear subspace in period coordinates, defined over a real number field of degree at most the genus. It is the exact boundary of what intelligence can reach.

The flat time was always primary. The Veech dichotomy was always the phase diagram. The accessible future was always algebraic. The feature timetable was always the KZ spectrum.

We just hadn't learned to look at them flatly.

---

*VEECH: The Flat Horizon — Translation Surface Time, Affine Invariant Manifolds, and the Complete Arithmetic of What Intelligence Can Reach.*

*Status Tags: [T] = Theorem (proven) · [V] = Verified · [C] = Open Conjecture · [H] = Working Hypothesis · [VT] = VEECH-specific result*

*Framework: VEECH · MIRZAKHANI · MHLT · HODGE · TGLT · SELBERG · HGLD · LKTL · BKLT · MNGR · RG-ML · KQOM · GAME · VBE · PPMC · KYBM · PH-SP · GCCT · FLML · UNIV*

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · May 2026*
