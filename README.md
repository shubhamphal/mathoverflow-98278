# Small Parallelograms with Sides from Different Plane Lattices (MathOverflow 98278)

Lean 4 and Mathlib (`v4.35.0-rc2`) formalization and companion 19-page AMS paper resolving
[MathOverflow question 98278](https://mathoverflow.net/questions/98278) (posed by `Jyrki Lahtonen`
on May 29, 2012, edited February 26, 2018).

## Mathematical Summary

For two unit-covolume plane lattices `Lambda_1 = B_1(Z^2)` and `Lambda_2 = B_2(Z^2)` in `R^2`
(`|det B_1| = |det B_2| = 1`) and radii `N_1, N_2 > 0`, let

```text
D_{B_1, B_2}(N_1, N_2) = inf { |det(v_1, v_2)| : 0 != v_i in Lambda_i, ||v_i||_2 <= N_i }
```

denote the minimum area of a parallelogram with nonzero sides of Euclidean norm at most `N_1` and
`N_2` drawn from the two lattices. While fixing a single short vector in one lattice and applying
Minkowski's theorem yields `D_{B_1, B_2}(N_1, N_2) = O(max(N_1, N_2)^{-1}) = O((N_1 + N_2)^{-1})`,
and algebraic or random pairs decay near `(N_1 N_2)^{-1}`, Question 98278 asks whether there exists
a positive rate function `f(N_1, N_2)` with `lim_{N -> infinity} N f(N, N) = 0` such that every
unit-covolume pair satisfies `D_{B_1, B_2}(N_1, N_2) <= K f(N_1, N_2)` for some `K > 0` and all
sufficiently large `N_1, N_2`.

We resolve Question 98278 in the negative and establish a complete structural theory in dimension
`2` together with its `U`-lattice generalization in `R^U` for all `U >= 2`:

1. **Negative resolution and exact rate characterization** (`prime_cascade_stage_lower_bound`,
   `arbitrary_gauge_sub_pigeonhole_obstruction`, `mathoverflow_98278`, `isUniversalUpperBound_iff`,
   `isUniversalUpperBound_rpow_and_asymmetric_iff`): no positive function `f` with `N f(N, N) -> 0`
   is a universal two-lattice upper bound, even among pairs with strictly positive parallelogram
   areas on all nonzero vectors. A positive `f` on `(0, infinity)^2` is universal if and only if
   `max(N_1, N_2) f(N_1, N_2) >= c > 0` eventually, equivalently `(N_1 + N_2) f(N_1, N_2) >= c' > 0`
   eventually; in particular, `N_1^{-alpha} N_2^{-beta}` is universal if and only if `alpha <= 1`,
   `beta <= 1`, and `alpha + beta <= 1`.
2. **Sharp lattice-independent Hermite and Gaussian constants**
   (`minParallelogramArea_attained_and_invariant`, `planeLattice_shortestVector_le_hermite`,
   `sharp_minkowski_inscribed_upper_bound`, `gaussian_prime_rotation_exact_area`,
   `rotational_square_supremum_constant_one`, `eisenstein_prime_hexagonal_exact_area`,
   `universal_hermite_supremum_constant`): for all unit-covolume pairs and all `N_1, N_2 >= sqrt(2)`,
   `D_{B_1, B_2}(N_1, N_2) <= (4/3)^{1/4} h_*(max(N_1, N_2))` with `N h_*(N) -> 1`. Eisenstein-prime
   rotations of the normalized hexagonal lattice achieve the exact universal asymptotic supremum
   constant `(4/3)^{1/4}`, and Gaussian-prime rotations of `Z^2` achieve the exact constant `1`.
3. **Topological versus metric dichotomy and real-quadratic `Theta(N^{-2})` family**
   (`baire_residual_oscillation_in_SL2`, `golden_quadratic_allScale_lower_bound`,
   `golden_quadratic_square_allScale_theta_inv_sq`, `ae_rotation_allScale_lower_bound`): a residual
   dense subset of `SL(2, R)` has global non-vanishing areas, beats `g(N_j) / N_j` infinitely often,
   drops below `Psi(N'_j)` infinitely often, and achieves `liminf = 1` and `limsup = +infinity` for
   `-log D(N, N) / log N`. Conversely, a hyperbolic `Q(sqrt(5))` family satisfies
   `D(N_1, N_2) >= 1 / (5 m^2 N_1 N_2)` for all `m >= 2` and `(5 q^4 N^2)^{-1} <= D(N, N) <=
   8 q^5 N^{-2}` for all `N >= 2` when `m = q^2 >= 4`, while Lebesgue-almost-every planar rotation
   satisfies `D(N_1, N_2) >= c(theta) / (N_1 N_2 (log N_1 log N_2)^{1 + eps})` for all
   `N_1, N_2 >= 2`.
4. **Multi-user `U`-lattice flag-Minkowski refinement, phase transition, and all-dimension cascade**
   (`multiUser_flag_minkowski_upper_bound`, `flagExponent_phase_transition`,
   `multiUser_prime_cascade_lower_bound`): for all `U >= 2` and `N_s >= sqrt(U)`, the explicit
   lattice-independent constant `C_U = sqrt(U!) * U^{gamma_U / 2}` with
   `gamma_U = sum_{m=1}^{U-1} (U - m)/m` refines the basis-dependent bound of Ernvall (2012) and
   Ernvall-Lahtonen-Lu-Vehkalahti (2015), giving universal sub-pigeonhole decay `o(N^{-(U - 1)})`
   if and only if `U >= 3`, while a two-pass backward-Babai Vandermonde-Lagrange prime-matrix
   cascade produces global non-vanishing determinant tuples in `SL(U, R)^U` violating
   `o(N^{-(U - 1)^2})` for every `U >= 2`.

## Repository Layout

- `Mathoverflow98278.lean` -- standalone formalization (8,306 lines, 2 selective Mathlib imports,
  22 public definitions and abbreviations, 19 exported theorems, and 74 private declarations in
  namespace `Mathoverflow98278`).
- `Challenge.lean`, `Solution.lean`, `comparator.json` -- self-contained theorem-statement
  specification, solution re-export, and `comparator` configuration for all 19 exported theorems.
- `paper/mathoverflow_98278.tex`, `paper/mathoverflow_98278.pdf` -- companion 19-page AMS paper
  with numerical tables and exact line-indexed declaration maps.
- `formalization.yaml` -- `v0.4` formalization metadata and statement alignment table.
- `lakefile.toml`, `lake-manifest.json`, `lean-toolchain`, `docbuild/` -- Lake package and
  `doc-gen4` configuration pinned to `leanprover/lean4:v4.35.0-rc2` and Mathlib `v4.35.0-rc2`.
- `scripts/`, `test/`, `.github/workflows/ci.yml` -- source hygiene checks, `formalization.yaml`
  validator and test suite, and continuous integration workflow.

## Exported Declarations

All public declarations live in namespace `Mathoverflow98278`:

| Declaration | Kind | Line | Description |
| :--- | :--- | :--- | :--- |
| `LatticeBasis` | `abbrev` | `#L32` | `U x U` real matrix basis of a lattice in `R^U` |
| `PlaneLattice` | `abbrev` | `#L35` | Plane-lattice basis `LatticeBasis 2` |
| `IsUnitCovolume` | `def` | `#L38` | Unit-covolume condition `\|det B\| = 1` |
| `latticePoints` | `def` | `#L42` | Lattice `B(Z^U) <= R^U` spanned by columns of `B` |
| `euclidNormSq` | `def` | `#L46` | Squared Euclidean norm `sum_i v_i^2` |
| `inDisk` | `def` | `#L50` | Closed Euclidean disk `v_0^2 + v_1^2 <= N^2` in `R^2` |
| `inBall` | `def` | `#L54` | Closed Euclidean ball `euclidNormSq v <= N^2` in `R^U` |
| `shortestVector` | `def` | `#L58` | First successive minimum `l_1(B)` |
| `parallelogramArea` | `def` | `#L62` | Planar parallelogram area `\|u_0 v_1 - u_1 v_0\|` |
| `minParallelogramArea` | `def` | `#L67` | Two-lattice minimum area `D_{B_1, B_2}(N_1, N_2)` |
| `IsUniversalUpperBound` | `def` | `#L74` | Universal two-lattice upper-bound rate predicate |
| `hermiteConst2` | `def` | `#L81` | Planar Hermite constant `(4/3)^{1/4}` |
| `inscribedHeight` | `def` | `#L86` | Optimal inscribed rectangle half-height `h_*(N)` |
| `stdLattice` | `def` | `#L90` | Standard integer lattice basis `I_U` |
| `rotMatrix` | `def` | `#L93` | Planar rotation matrix `R(theta)` in `SO(2)` |
| `hexLattice` | `def` | `#L100` | Unit-covolume hexagonal lattice `A_2^{unit}` |
| `SL2Set` | `def` | `#L106` | Special linear group `{A in M_2(R) : det A = 1}` |
| `goldenBaseLattice` | `def` | `#L111` | Unit-covolume `Z[phi]` lattice `B_{gold}` |
| `goldenTwistLattice` | `def` | `#L121` | Hyperbolically twisted lattice `diag(sqrt m, 1/sqrt m) B_{gold}` |
| `minBlockDet` | `def` | `#L133` | Multi-user `U`-lattice minimum block determinant |
| `flagExponent` | `def` | `#L139` | Flag-Minkowski exponent `gamma_U = sum_{m=1}^{U-1} (U - m)/m` |
| `flagConst` | `def` | `#L143` | Explicit universal constant `C_U = sqrt(U!) * U^{gamma_U / 2}` |
| `minParallelogramArea_attained_and_invariant` | `theorem` | `#L493` | Attainment, `GL(2, Z)` and `SO(2)` invariance, `U = 2` match |
| `planeLattice_shortestVector_le_hermite` | `theorem` | `#L706` | Sharp planar Hermite bound `0 < l_1(B) <= (4/3)^{1/4}` |
| `sharp_minkowski_inscribed_upper_bound` | `theorem` | `#L1023` | Uniform inscribed Minkowski-Hermite bound and `N h_*(N) -> 1` |
| `gaussian_prime_rotation_exact_area` | `theorem` | `#L1215` | Infinitely many Gaussian primes and exact area `1 / sqrt(p)` |
| `rotational_square_supremum_constant_one` | `theorem` | `#L1393` | Exact asymptotic supremum constant `1` on rotated `Z^2` |
| `eisenstein_prime_hexagonal_exact_area` | `theorem` | `#L1612` | Infinitely many Eisenstein primes and exact area `1 / sqrt(p)` |
| `universal_hermite_supremum_constant` | `theorem` | `#L1839` | Exact universal asymptotic supremum constant `(4/3)^{1/4}` |
| `prime_cascade_stage_lower_bound` | `theorem` | `#L4716` | Single-stage planar prime-cascade lower bound `c(K, Delta) / M` |
| `arbitrary_gauge_sub_pigeonhole_obstruction` | `theorem` | `#L4860` | Arbitrary-gauge global-NVD `D(N_j, N_j) > g(N_j) / N_j` |
| `mathoverflow_98278` | `theorem` | `#L4897` | Complete negative resolution of MathOverflow question 98278 |
| `isUniversalUpperBound_iff` | `theorem` | `#L4951` | Exact bidirectional rate criterion (`max` and `N_1 + N_2`) |
| `isUniversalUpperBound_rpow_and_asymmetric_iff` | `theorem` | `#L5073` | Monomial polytope and off-diagonal rigidity |
| `baire_residual_oscillation_in_SL2` | `theorem` | `#L5913` | Baire-residual `liminf = 1`, `limsup = +infinity` in `SL(2, R)` |
| `golden_quadratic_allScale_lower_bound` | `theorem` | `#L6023` | All-scale lower bound `1 / (5 m^2 N_1 N_2)` for `Q(sqrt(5))` |
| `golden_quadratic_square_allScale_theta_inv_sq` | `theorem` | `#L6303` | All-scale `Theta(N^{-2})` law for `m = q^2` (`N >= 2`) |
| `ae_rotation_allScale_lower_bound` | `theorem` | `#L6914` | Lebesgue-almost-everywhere rotational lower bound |
| `multiUser_flag_minkowski_upper_bound` | `theorem` | `#L7628` | Explicit lattice-independent multi-user flag-Minkowski bound |
| `flagExponent_phase_transition` | `theorem` | `#L8148` | `U = 2` vs. `U >= 3` sub-pigeonhole phase transition |
| `multiUser_prime_cascade_lower_bound` | `theorem` | `#L8265` | All-`U` global-NVD cascade violating `o(N^{-(U - 1)^2})` |

## Building and Verification

```bash
lake exe cache get
lake build
python3 scripts/check-lean-sources.py Mathoverflow98278.lean Solution.lean
ruby scripts/validate-formalization.rb formalization.yaml
ruby test/validate_formalization_test.rb
```

Every exported theorem is proved without `sorry`, `decide`, `native_decide`, heartbeat overrides,
or custom axioms, and depends only on `[propext, Classical.choice, Quot.sound]`.

## Authors and License

Authored by Shubham Milind Phal and Gemini (Google DeepMind), and released under the Apache
License, Version 2.0 (`LICENSE`).
