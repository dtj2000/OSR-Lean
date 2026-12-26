# The patches in this folder

`git am patches/*.patch` applies them in order on `2d2a2b5f`. They are commits of dtj2000, written by an AI agent (Claude Code).

- **0001 to 0023:** batches one to nineteen, described part by part below. That text was written for a pull request.
- **0024:** 57 rules of 7.1.3 to 7.1.5, 7.2.3 to 7.2.5, 7.3.1 and 7.3.4 as `…WithoutSelectionConditions`. 50 of them integrate by parts and have no condition left. Neither have 7.3.1 #1 and #2. 7.1.3 #5 and 7.3.4 #5, #97, #98 and #103 keep their equation between the coefficients.
- **0025:** 40 rules as `…WithoutSelectionConditions`: 37 of 3.1.3 to 3.1.5, 3.3 and 3.4 that integrate a logarithm by parts, without any condition, and 6.7.9 #7, #15 and #16, which keep their equation.
- **0026:** 28 rules of 3.1.4, 3.1.5, 3.2.3, 3.3, 3.4, 7.2.6 and 7.3.2 to 7.3.7 as `…DenominatorConditions`: only what the result divides by and the equations between the coefficients are left.
- **0027:** 10 reductions of 7.3.4 (#34, #38 to #40, #63, #64, #69, #72, #90, #100) as `…DenominatorConditions`: `q + 1 ≠ 0` in place of `q < -1`, and the like.

**How 0024 to 0027 were made:** a script proved each rule again without each single condition, and Lean decided which ones the proof needs. The proofs are those of the printed rules without the steps for the dropped conditions, so they contain no new mathematics. In nine cases two Rubi rules differ only in their tests and get the same statement; their notes say so. Rules whose new integral is only the old one were left out, because dropping a condition says nothing there.

---

## Unit

Claim issue: https://github.com/Sharom-Labs/OSR-Lean/issues/84. As csp256 offered there, this is one pull request for all nineteen batches. There are 23 commits: one per group of rules, so each can be read by itself, and one that only changes descriptions. No statement of an existing rule changes, and there are 412 new variants.

| Part | Rules |
|---|---|
| 1. Closed forms with roots off their complex cuts | 1.1.1.3, 1.1.2.3, 1.1.2.4, 1.1.2.7, 1.1.2.8, 1.1.3.3, 1.1.3.4: 24 rules |
| 2. Closed forms with cube and fourth roots | 1.1.3.1, 1.1.3.2, 1.2.1.2, 1.4.3: 10 rules |
| 3. Corrected elliptic and substitution rules | 1.1.3.2, 1.2.1.3, 1.2.1.9, 1.2.2.7: 5 rules |
| 4. EllipticPi, consecutive exponents, and a quartic trinomial | 1.1.2.9, 1.2.4.2, 1.3.4: 3 rules |
| 5. Negative integer exponents | 1.1.1.2, 1.1.1.3, 1.1.2.2, 1.1.3.1, 1.1.3.2: 10 rules |
| 6. Powers of x moved out of sums, for every exponent | 1.1.1.1, 1.1.3.2, 1.1.3.3, 1.1.3.4: 6 rules |
| 7. Roots of c x^q as the new variable, for every exponent | 1.1.3.1, 1.1.3.2: 3 rules |
| 8. Roots of (c x^q)^n as the new variable, for integers n and even q | 1.1.3.1, 1.1.3.2: 6 rules |
| 9. The quotient x/(a + b x^n)^(1/n), for every exponent | 1.1.3.1, 1.1.3.2: 6 rules |
| 10. The quotient x^(n/k)/(a + b x^n)^(1/k), for every exponent | 1.1.2.2, 1.1.2.4, 1.1.3.2, 1.1.3.3, 1.1.3.4: 7 rules |
| 11. The substitution y = x^n, and powers of x out of a sum, for every exponent | 1.1.3.1, 1.1.3.3, 1.1.3.4, 1.1.3.6, 1.2.3.4: 7 rules |
| 12. The substitutions y = x^n and y = x^(m + 1) in fourteen more rules | 1.1.3.2, 1.1.3.4, 1.1.3.6, 1.2.3.2, 1.2.3.4: 14 rules |
| 13. The same substitutions for sums of powers, polynomials, quotients and a root | 1.1.1.1, 1.1.3.8, 1.1.4.2, 1.1.4.3, 1.1.4.4, 1.2.3.6, 1.4.1, 1.4.3, and 1.2.3.2 and 1.2.3.4 of Rubi 4.16: 18 rules |
| 14. The same substitutions in functions of x^n, in chapters 3 to 7 | 3.1.4, 3.4, 4.1.12, 4.3.11, 4.5.11, 5.3.2, 6.1.12, 6.3.11, 6.5.11, 7.3.2: 27 rules |
| 15. The substitution y = 1/x for every exponent | 1.1.3.2 to 1.1.3.6, 1.2.3.1 to 1.2.3.4, 8.9: 18 rules |
| 16. Powers out of sums and half-integer powers, for exponents that are not integers | 1.1.1.4, 1.1.2.9, 1.2.1.1 to 1.2.1.3, 1.4.1, 4.7.5, 9.3, and 1.1.1.4 and 1.2.1.4 of Rubi 4.16: 14 rules |
| 17. Cardano's factors of a cubic, off the cuts | 1.3.1: 2 rules |
| 18. The scale inside the power in substitutions | 1.1.2.8, 1.1.2.9, 1.2.1.3, 1.4.1, 5.1.4, 5.5.1, 5.5.2, 7.1.2, 7.1.4, 7.1.5, 7.2.2, 7.2.4, 7.2.5, 7.5.1, 7.5.2: 26 rules |
| 19. Constants and denominators inside the powers in substitutions | 1.1.3.2, 1.1.3.4, 1.1.3.6, 1.1.3.8, 1.2.1.1, 1.2.1.2, 1.2.3.2, 1.2.3.4, 1.2.3.6, 3.2.1, 3.2.2, 5.3.4, 7.3.4: 23 rules |

In parts 1 to 4 and 17 the printed rules are refuted and get corrected or restricted variants. In parts 5 to 16, 18 and 19 the printed rules are proved, except 1.1.3.2 #70 and #72 in part 9, whose corrected forms are already proved on `main`. The variants hold for more parameters.

## Rules

### Part 1: Closed forms with roots off their complex cuts

The rules in the last four sections have new proofs files.

- 1.1.1.3: `ProofsRules001To025` (#21), `ProofsRules056To069AndVersion4_16Rule053` (#55, #69), `ProofsVersion4_16Rules049To069` (#70, #72)
- 1.1.2.3: `ProofsRules002To024` (#25), `ProofsRules033To050ByExpansion` (#26 to #30)
- 1.1.3.4: `ProofsRules041To048ByExpansion` (`Rule046`, `Rule047`, `Rule049`, `Rule050`, `Rule052`)
- 1.1.2.4: new `ProofsFourthRootQuotientsOverC` (#14, #16, #17)
- 1.1.2.7: new `ProofsLinearAndFourthRootOfQuadratic` (#49) and `ProofsLinearAndCubeRootOfQuadraticOverC` (#52)
- 1.1.2.8: new `ProofsLinearAndFourthRootOfQuadratic` (#85)
- 1.1.3.3: new `ProofsCubicBinomialCubeRootOverC` (#5) and `ProofsQuarticBinomialSquareRoot` (#37)

`X` stands for the full rule name. "Off the cuts" is the new variant `X` + `AwayFromBranchCutsNondegenerate`, with `_holds_complex` and `_applies_complex` (or an instance) for it: ℂ — → fully proved, ℝ — → unproved. Every printed rule below stays refuted.

| Rule | ℝ before → after | ℂ before → after | New variants |
|---|---|---|---|
| 1.1.1.3 #21, #55, #70, #72 | unproved → refuted | unproved → refuted | off the cuts |
| 1.1.1.3 #69 | already proved | unproved → refuted | off the cuts |
| 1.1.2.3 #25 to #30 | unproved → refuted | unproved → refuted | off the cuts |
| 1.1.3.4 `Rule046`, `Rule047` | unproved → refuted | unproved → refuted | off the cuts; `RealLogarithmsCorrected` (ℝ fully proved) |
| 1.1.3.4 `Rule049`, `Rule050` | unproved → refuted | unproved → refuted | off the cuts; `PositiveRatioRealLogarithmsCorrected` and `NegativeRatioRealLogarithmsCorrected` (ℝ fully proved) |
| 1.1.3.4 `Rule052` | unchanged | unproved → refuted | off the cuts |
| 1.1.2.4 #14, #16, #17 | unproved → refuted | unproved → refuted | off the cuts |
| 1.1.2.7 #49 | unproved → refuted | unproved → refuted | off the cuts; `ReciprocalArctangentCorrected` (ℝ fully proved) |
| 1.1.2.7 #52 | unchanged | unproved → refuted | off the cuts |
| 1.1.2.8 #85 | unproved → refuted | unproved → refuted | off the cuts; `ReciprocalArctangentCorrected` (ℝ fully proved) |
| 1.1.3.3 #5 | unchanged | unproved → refuted | off the cuts |
| 1.1.3.3 #37 | unproved → refuted | unproved → refuted | off the cuts; `RealLogarithmCorrected` (ℝ fully proved) |

The numbers for 1.1.3.4 are those of the declarations; the printed ones are 78, 79, 81, 82 and 84.

#### Witnesses of the counterexamples

Over ℝ and ℂ, unless one of them is named:

- **1.1.1.3 #21, #70:** a = 0, b = c = d = f = 1, e = 1/2, near x = 1. The coefficient contains (-1)^(1/3).
- **1.1.1.3 #55, #72:** a = b = d = f = 1, c = 0, e = 1/2, near x = 1. The coefficient contains (-1/2)^(1/3).
- **1.1.1.3 #69** (ℂ): a = c = e = i, b = d = f = 1, m = n = p = 1/2, near x = 0. There (c + d x)(e + f x) = -1, so the power of the product in the residual integral is not defined, while the powers of both factors are.
- **1.1.2.3 #25:** a = b = d = 1, c = -3. **#26:** a = d = 1, b = -1, c = 3. **#27:** a = b = d = 1, c = 9. **#28:** a = d = 1, b = -1, c = -9. **#29:** a = b = d = 1, c = 2. All at x = 0, where the integrand is defined and the printed result divides by x.
- **1.1.2.3 #30** and **1.1.2.4 #17:** a = -1, b = d = 1, c = -2, x = 2. The argument of the printed arctanh is 2/(√2 · 3^(1/4)) > 1.
- **1.1.2.4 #14:** a = b = d = 1, c = 2, x = 0. The argument of the printed arctanh is 2/√2 > 1. **#16:** the same point; the printed result divides by x.
- **1.1.2.7 #49** and **1.1.2.8 #85:** a = -1, b = 2, c = d = 1, x = 1 + √3. The argument of the printed arctan divides by √(-a) (c + d x) - c √(a + b x²) = 0.
- **1.1.2.7 #52** (ℂ): a = i/3, b = i, c = d = 1, x = 0. The printed (6 b² d²/c²)^(1/3) is (-6)^(1/3).
- **1.1.3.3 #5** and **1.1.3.4 `Rule052`** (ℂ): a = 2, b = c = d = 1, x = 0. The printed ((b c - a d)/c)^(1/3) is (-1)^(1/3).
- **1.1.3.3 #37:** a = -1, b = c = d = 1, x = 2. The argument of the printed arctanh is 10/√15 > 1.
- **1.1.3.4 `Rule046`:** a = 4, b = c = d = 1, x = 0. The argument of the first printed arctanh is 1.
- **1.1.3.4 `Rule047`:** a = -4, b = d = 1, c = -1, x = 2. The printed (d/c)^(1/3) is (-1)^(1/3).
- **1.1.3.4 `Rule049`:** a = b = d = 1, c = 10 - 6√3, x = 0. **`Rule050`:** a = b = -1, d = 1, c = 10 - 6√3, x = -2. In both, the printed square root of (b c - 10 a d)/(6 a d) = -√3 has no value.

The counterexamples that rest on a principal cube root of a negative number are about the transcription, which reads `Rt[u, 3]` as `u^(1/3)` (note =1671). Rubi itself may choose another cube root there.

#### What the variants add or change

- **Off the cuts:** the printed result. Left out are the cuts of its logarithms and inverse functions, and the poles of their arguments. Conditions are added only where a printed root of the coefficients may lie on a cut:
  - 1.1.1.3 #21, #70: b c ≠ a d and ((d e - c f)/(b e - a f))^(1/3) ≠ 0. #55, #72: (b (b e - a f)/(b c - a d)²)^(1/3) ≠ 0.
  - 1.1.2.3 #25 to #28: a^(1/3) is defined.
  - 1.1.2.7 #52: (6 b² d²/c²)^(1/3) is defined.
  - 1.1.3.3 #5 and 1.1.3.4 `Rule052`: ((b c - a d)/c)^(1/3) is defined.
  - 1.1.3.4 `Rule046`, `Rule047`: (d/c)^(1/3) is defined. `Rule049`, `Rule050`: (b/a)^(1/3) and the square root of (b c - 10 a d)/(6 a d) are defined.
- **`ReciprocalArctangentCorrected`** (#49, #85): the arctangent takes the reciprocal of the printed argument, and its coefficient changes sign. No new condition.
- **`RealLogarithmCorrected`** (#37): arctanh(z) becomes ln|(1 + z)/(1 - z)|/2. No new condition.
- **`RealLogarithmsCorrected`** (`Rule046`, `Rule047`): the result uses the real cube root k = (d/c)/((d/c)²)^(1/3), and the inverse hyperbolic tangents become logarithms. No new condition.
- **`PositiveRatio…` and `NegativeRatio…`** (`Rule049`, `Rule050`): the printed coefficients contain the square root of r = (b c - 10 a d)/(6 a d), where r² = 3. There is one variant for r > 0 and one for r < 0, which uses √(-r). Together they cover the printed conditions.

Rules I tried and left open, and why: none of these. Where a printed rule is refuted over ℝ and has no real variant here, main already has a real variant of it (`AbsoluteValueForm` or `RegularLogarithmicForm`).

### Part 2: Closed forms with cube and fourth roots

These are the ten rules csp256 gave me in the claim issue. All of them are in new proofs files.

- 1.1.3.1: `ProofsCubicBinomialCubeRootOverC` (#31)
- 1.1.3.2: `ProofsCubicBinomialCubeRootOverC` (#67)
- 1.2.1.2: `ProofsLinearAndCubeRootOfTrinomialOverC` (#83, #84, unreleased #131, #133) and `ProofsLinearAndFourthRootOfQuadratic` (4.16 #68)
- 1.4.3: `ProofsCubicBinomialLinearFractionsOverC` (#50, #52, #55)

`X` stands for the full rule name. "Off the cuts" is the new variant `X` + `AwayFromBranchCutsNondegenerate`, with `_holds_complex` and `_applies_complex` for it: ℂ — → fully proved, ℝ — → unproved. Every printed rule below stays refuted.

| Rule | ℝ before → after | ℂ before → after | New variants |
|---|---|---|---|
| 1.1.3.1 #31, 1.1.3.2 #67 | unchanged | unproved → refuted | off the cuts |
| 1.2.1.2 #83, #84, #131, #133 | unchanged | unproved → refuted | off the cuts |
| 1.2.1.2 4.16 #68 | unproved → refuted | unproved → refuted | off the cuts; `ReciprocalArctangentCorrected` (ℝ fully proved) |
| 1.4.3 #50, #52, #55 | unchanged | unproved → refuted | off the cuts |

#### Witnesses of the counterexamples

- **1.1.3.1 #31** and **1.1.3.2 #67:** a = 1, b = -1, x = 0. The printed b^(1/3) is (-1)^(1/3), on the branch cut.
- **1.2.1.2 #83, #131:** a = 1/3, b = -1, c = e = 1, d = 0, x = -1. **#84, #133:** the same with b = 1. Here everything printed has a value. The argument d + e x = -1 of one logarithm is on its cut, and the other terms are continuous there, so the printed antiderivative jumps and has no derivative.
- **1.2.1.2 4.16 #68** (ℝ and ℂ): a = -1, c = 2, d = e = 1, x = 1 + √3. The argument of the printed arctan divides by 1 + x - √(2 x² - 1) = 0.
- **1.4.3 #50:** a = c = d = 1, b = -1, x = 0. **#52:** a = -2, b = -1, c = d = f = 1, e = -1, x = -2. **#55:** a = -2, b = -1, c = d = 1, x = -2. The printed b^(1/3) is (-1)^(1/3).

The counterexamples of #31, #67, #50, #52 and #55 are about the transcription, which reads `Rt[b, 3]` as `b^(1/3)` (note =1671). Rubi itself may choose another cube root there.

#### What the variants add or change

- **Off the cuts:** the printed result. Left out are the cuts of its logarithms and inverse tangents, and the poles of their arguments. #31, #67, #50, #52 and #55 also get the condition that b^(1/3) is defined. The five rules of 1.2.1.2 get no new condition: their printed conditions already make the argument of the printed root positive.
- **`ReciprocalArctangentCorrected`** (4.16 #68): the arctangent takes the reciprocal of the printed argument, and its coefficient changes sign. No new condition, and it holds on the whole real domain of the integrand.

Rules I tried and left open, and why: none of these.

### Part 3: Corrected elliptic and substitution rules

These are the five rules csp256 gave me in the claim issue as the third batch. All of them are in new proofs files.

- 1.1.3.2: `ProofsRule066RootSubstitutionOverC` (#66)
- 1.2.1.3: `ProofsRule099EllipticPiOverR` (#99)
- 1.2.1.9: `ProofsSquareOfLinearOverC` (#5, #6)
- 1.2.2.7: `ProofsRule016RegularLogarithm` (#16, the closed form of 4.17)

Every printed rule below stays refuted. A new variant is named by what follows the full name of the printed rule.

| Rule | ℝ before → after | ℂ before → after | New variant |
|---|---|---|---|
| 1.1.3.2 #66 | already proved | unproved → refuted | `AwayFromBranchCutsCorrected` (ℂ fully proved) |
| 1.2.1.3 #99 | unproved → refuted | already proved | `ConstantFactorCorrected` (ℝ fully proved) |
| 1.2.1.9 #5, #6 | unchanged | unproved → refuted | `AwayFromBranchCutsCorrected` (ℂ fully proved) |
| 1.2.2.7 #16 | unproved → refuted | already proved | `RegularLogarithmCorrected` (ℝ fully proved) |

#### Witnesses of the counterexamples

- **1.1.3.2 #66** (ℂ): m = n = p = 1/2, c = -3 + 4 i, a1 = 1, a2 = -1, b1 = b2 = 2 (1 - 2 i)/5, x = -3 + 4 i. There x^n = 1 + 2 i, and the bases of the integrand are 3 and 1. But (c x)^n/c^n = -(1 + 2 i), so the integrand of the residual integral has the bases -1 and -3, on the cut of the square root.
- **1.2.1.3 #99** (ℝ): a = 0, b = c = d = 1, e = g = -1, f = 2, x = -2. The printed result takes the square root of b - √(b² - 4 a c) + 2 c x = -4.
- **1.2.1.9 #5** (ℂ): Px = 2 + x, a = c = 1, b = 2, d = e = f = 1, p = 1/2, q = 1, x = 1. The integrand is 18 and the derivative of the printed result is 6. **#6:** the same without e; 12 and 4. These are the witnesses the notes of the real variants already name.
- **1.2.2.7 #16** (ℝ): A = B = a = c = d = 1, e = -2, x = 1. The argument of the printed arctanh is √(5/4) > 1.

#### What the variants add or change

- **1.1.3.2 #66:** the substitution is y = x^(1/k), with k the denominator of m, and the factor (c x)^m/x^m stands before the integral. The factor is constant near every point off the cut of x. The conditions are the printed ones.
- **1.2.1.3 #99:** with q = √(b² - 4 a c), the four roots before the elliptic integral become the constant -4 c (e f - d g)/(g √(c (2 c d - e (b + q)) (2 c f - g (b - q)))). Three conditions are appended: c (e f - d g) < 0, c (2 c f - g (b - q)) > 0, and 2 c d - e (b - q) < 0. With them the arcsine and EllipticPi have values wherever the integrand has one. For these coefficients b - q + 2 c x is negative at every such x, so the printed result never has a value.
- **1.2.1.9 #5, #6:** the residual integral has the factor Px, and the cut of b + 2 c x is left out. Unlike the variants over ℝ, these keep b + 2 c x without an absolute value. The conditions are that k(p) is an integer, b² - 4 a c = 0, and c ≠ 0.
- **1.2.2.7 #16:** one logarithm of an absolute value and the difference EllipticF - EllipticPi, with the characteristic -2 A B d e/(A e - B d)². The logarithm has a value wherever the integrand has one. The conditions are the printed ones.

Rules I tried and left open, and why: none of these. The statuses of the printed 1.2.1.9 #5 and #6 over ℝ are not touched, because they weren't part of the claim; the same witnesses refute them there.

### Part 4: EllipticPi, consecutive exponents, and a quartic trinomial

These are the three rules csp256 gave me in the claim issue as the fourth batch. All of them are in new proofs files.

- 1.1.2.9: `ProofsRule094EllipticPiOverR` (#94)
- 1.2.4.2: `ProofsRule007ConsecutiveExponents` (#7)
- 1.3.4: `ProofsQuarticTrinomialSquareRoot` (#12)

Every printed rule below stays refuted. A new variant is named by what follows the full name of the printed rule.

| Rule | ℝ before → after | ℂ before → after | New variants |
|---|---|---|---|
| 1.1.2.9 #94 | unproved → refuted | already proved | `ConstantFactorCorrected` (ℝ fully proved) |
| 1.2.4.2 #7 | unproved → refuted | unproved → refuted | `ConsecutiveExponentsNondegenerate` (ℝ and ℂ fully proved) |
| 1.3.4 #12 | unproved → refuted | unproved → refuted | `RealLogarithmCorrected` (ℝ fully proved), `AwayFromBranchCutsNondegenerate` (ℂ fully proved) |

#### Witnesses of the counterexamples

- **1.1.2.9 #94** (ℝ): a = e = g = -1, c = d = 1, f = 2, x = -2. The printed result takes the square root of 2 c x - √(-4 a c) = -6.
- **1.2.4.2 #7** (ℝ and ℂ): a = -12, b = c = m = n = 1, q = -1, r = 3, p = 1/2, x = 2. The integrand is 2 √4. The residual integral has the exponents 0, 1 and 2 where the integrand has -1, 1 and 3, so its integrand is √(-12 + 2 + 4) = √(-6).
- **1.3.4 #12** (ℝ and ℂ): a = -1, b = d = 1, c = e = 2, x = 1. The integrand is √2/3 and the argument of the printed arctanh is exactly 2.

**Corrected note:** the counterexample in the note on 1.2.4.2 #7 used n = 2, p = 1/2 and m = -3/2, and then m + p (n - 1) - 1 = -2, while the rule asks for 0. As csp256 asked in the claim issue, the note has the witness above now, which satisfies every condition and is checked in Lean.

#### What the variants add or change

- **1.1.2.9 #94:** with q = √(-4 a c), the quotient of roots before the elliptic integral becomes the constant -4 c (e f - d g)/(g √(c (2 c d - e q) (2 c f + g q))). Three conditions are appended: c (e f - d g) < 0, c (2 c f + g q) > 0, and 2 c d + e q < 0. With them the arcsine and EllipticPi have values wherever the integrand has one, and 2 c x - q is negative at every such x. This is the case b = 0 of the variant of 1.2.1.3 #99 in the third batch. The other sign, c (e f - d g) > 0, isn't covered.
- **1.2.4.2 #7:** the condition q = n - 1 is appended. Together with the printed r = 2 n - q it makes the exponents of the integrand n - 1, n and n + 1, which are the ones the printed result has. The result is the printed one.
- **1.3.4 #12, ℝ:** arctanh z becomes ln|(1 + z)/(1 - z)|/2. The conditions are the printed ones. For a < 0 the printed result never has a real value where the integrand has one.
- **1.3.4 #12, ℂ:** the result is the printed one, and the cuts of the arctangent and the arctanh are left out. The square roots of b + √(b² - 4 a c) and -b + √(b² - 4 a c) must have values.

Rules I tried and left open, and why: none of these.

### Part 5: Negative integer exponents

These are the rules csp256 reserved in the claim issue for making conditions exact: closed forms whose conditions exclude every negative integer exponent. All of it is in new proofs files. No statement of an existing rule changes, and the ten rules stay proved as they are.

- 1.1.1.2: `ProofsRule044NegativeExponents` (#44) and `ProofsRule049AndVersion4_16Rule031NegativeExponents` (#49 and 4.16 #31)
- 1.1.1.3: `ProofsRules076AndVersion4_16Rule064NegativeExponents` (#76 and 4.16 #64) and `ProofsRule078AndVersion4_16Rule066NegativeExponents` (#78 and 4.16 #66)
- 1.1.2.2: `ProofsRule039NegativeExponents` (#39)
- 1.1.3.1: `ProofsRule043NegativeExponents` (#43)
- 1.1.3.2: `ProofsRule103NegativeExponents` (#103)

#49, 4.16 #31, #78 and 4.16 #66 weren't on the list in the claim issue. They are in the same two units, and their conditions exclude negative integers for the same reason. The two rules in each pair have the same statement, so the second one's theorems follow from the first one's.

A new variant is named by what follows the full name of the printed rule. The result is the printed one in all of them.

| Rule | `AwayFromBranchCuts` | `ArgumentBelowOne` |
|---|---|---|
| 1.1.1.2 #44 | ℝ and ℂ proved | ℝ and ℂ proved |
| 1.1.1.2 #49 and 4.16 #31 | ℝ and ℂ proved | ℝ and ℂ proved |
| 1.1.1.3 #76 and 4.16 #64 | ℝ and ℂ proved | ℝ and ℂ proved (`ArgumentsBelowOne`) |
| 1.1.1.3 #78 and 4.16 #66 | ℝ and ℂ proved | ℝ and ℂ proved (`ArgumentsBelowOne`) |
| 1.1.2.2 #39 | ℝ and ℂ proved | ℝ proved, ℂ refuted |
| 1.1.3.1 #43 | ℝ and ℂ proved | ℝ proved, ℂ refuted |
| 1.1.3.2 #103 | ℝ and ℂ proved | ℝ proved, ℂ refuted |

#### What the old condition lost

Below, z is the argument of the hypergeometric function: -d x/c in #44, -d (a + b x)/(b c - a d) in #49, -b x²/a in #39 and -b xⁿ/a in #43 and #103.

- **`AwayFromBranchCuts`** drops the condition on the exponent (n in #44 and #49, p in #39, #43 and #103) and leaves out the points where 1 - z is on the cut (-∞, 0]. So it covers every integer exponent, and the points left out are the ones where the result has no value: for the rules with ₂F₁ that is proved for every negative integer exponent (`…_result_undefined_on_cut`). For the Appell rules both arguments are treated like this, and the condition on p goes, too.
- **`ArgumentBelowOne`** leaves no point out. It allows a negative integer exponent if z stays below 1 wherever the integrand has a value:
  - #44: m ∉ ℤ and d/(b c) ≥ 0, or d = 0. The sample in the claim issue (n = -4, m = 1/2, b = 1, c = 2, d = 5/3) is one of these.
  - #49 and 4.16 #31: m ∉ ℤ and d/(b c - a d) ≥ 0, or d = 0.
  - #39: b/a ≥ 0.
  - #43: b/a ≥ 0 and n is even or not an integer, or b = 0.
  - #103: as #43, or b cⁿ/a ≥ 0 with n ∈ ℤ and m ∉ ℤ.
  - The Appell rules: for negative n, m ∉ ℤ and d/(b c - a d) ≥ 0, or d = 0. For negative p, m ∉ ℤ and f/(b e - a f) ≥ 0, or f = 0.

I believe that these last conditions are necessary for the rules with ₂F₁, too (over ℝ and ℂ for #44, #49 and 4.16 #31, over ℝ for the others): for other parameters the integrand has a value at some x with z = 2, or it has no value anywhere. That argument is in the notes, not in Lean. For the Appell rules they are sufficient only: where one exponent is not an integer or both are negative, the domain of the integrand is smaller, and I didn't look for the exact condition.

#### Where the samples mislead

Over ℂ, dropping the condition on p in #39, #43 and #103 failed in no sample, but it does fail: at a = b = c = 1, m = 0, n = 2, p = -1 and x = 2 i the integrand is -1/3, z is 4, and the result has no value. That is the refutation of `ArgumentBelowOne` over ℂ. The same happens in #44, for example at b = d = 1, c = -1, m = 1/2, n = -1 and x = 2, where z is 2. A random sample almost never lands on the cut. Off the cut the samples are right, which is `AwayFromBranchCuts`.

Rules I tried and left open, and why: none of these. For the Appell rules `AwayFromBranchCuts` always leaves out both cuts, although only the one that belongs to a negative exponent is needed.

### Part 6: Powers of x moved out of sums, for every exponent

These are the six rules csp256 reserved in the claim issue as the next group for making conditions exact: rules that move a power of x out of a sum and are printed for integer exponents p (and q). All of it is in new proofs files. No statement of an existing rule changes, and the six rules stay proved as they are.

- 1.1.1.1: `ProofsRule011ForEveryExponent`, `ProofsRule012ForEveryExponent` and `ProofsRule013ForEveryExponent` (#11, #12, #13, each also for a function u(x))
- 1.1.3.2: `ProofsRule005ForEveryExponent` (#5)
- 1.1.3.3: `ProofsRule002ForEveryExponent` (#2)
- 1.1.3.4: `ProofsRule005ForEveryExponent` (#5)

A new variant is named by what follows the full name of the printed rule. The six rules get the same four variants, and #11 to #13 also three of them with the ending `FunctionFactor`, for every function u(x) in place of the constant u: 33 variants.

| Variant | Exponents | Result | ℝ | ℂ |
|---|---|---|---|---|
| `PositiveVariable` | every p (and q), x > 0 | as printed | proved | refuted |
| `WithoutSignChange` | no point left out, conditions below | as printed | proved | refuted |
| `AbsoluteBases` | p ∉ ℤ (and q ∉ ℤ), no point left out | powers of the absolute values | proved | refuted |
| `AwayFromBranchCuts` | every p (and q), x off the negative real axis, conditions below | as printed | proved | proved |
| `WithoutSignChangeFunctionFactor` (#11 to #13) | as without the ending | as printed | proved | refuted |
| `AbsoluteBasesFunctionFactor` (#11 to #13) | as without the ending | powers of the absolute values | proved | refuted |
| `AwayFromBranchCutsFunctionFactor` (#11 to #13) | as without the ending | as printed | refuted | proved |

#### Conditions

- **`PositiveVariable`** (your "every p on x > 0 over ℝ") needs that the cut leaves a point where the integrand has a value:
  - the binomial rules: a > 0 or b > 0 (and c > 0 or d > 0). Without that, a power with an exponent that is not an integer has no value for x > 0.
  - #11 to #13: e > 0, a positive coefficient at one end (a or the last one), and the other exponents of x strictly between the first and the last one (r ≠ s in #11). There is no version for a function u(x), because u(x) may have values only for x < 0, and then the cut leaves nothing.
- **`WithoutSignChange`** keeps every point:
  - 1.1.3.2 #5: p ∈ ℤ, or m ∉ ℤ, or n ∉ ℤ, or n and n p even, or n odd with a ≤ 0 and b ≥ 0.
  - 1.1.3.3 #2 and 1.1.3.4 #5: p, q ∈ ℤ, or n ∉ ℤ (or m ∉ ℤ), or n and n (p + q) even. Only the sum has to be even, not n p and n q.
  - #11 to #13: the printed condition p r ∈ ℤ or e > 0, and one of: p ∈ ℤ, an exponent of x in the sum that is not an integer, m ∉ ℤ with e > 0, or r and p r even.
- **`AbsoluteBases`** is what you suggested for x < 0: for example xᵐ |x|^(n p) |b + a x⁻ⁿ|^p in 1.1.3.2 #5. In #11 to #13 it also needs no condition on e, and no constant in front.
- **`AwayFromBranchCuts`** is the region I could prove over ℂ:
  - the binomial rules: -1 ≤ n ≤ 1, real coefficients, and a > 0 or b > 0 (and c > 0 or d > 0).
  - #11 to #13: e > 0, no negative coefficient, r ≥ -1, and the other exponents of x between r and the smaller of 1 and r + 1.

I believe that the conditions of `WithoutSignChange` for 1.1.3.2 #5 are necessary over ℝ, except where the integrand has no real value at all (n even, a ≤ 0, b ≤ 0). That argument is in the notes, not in Lean. The other conditions are sufficient only.

#### Why the range of n is small over ℂ

For n = 4 and p = 1/2 the integrand (x⁴)^(1/2) is not x² at x = 1 + 2 i: x⁴ is -7 - 24 i, whose root is 3 - 4 i, and x² is -3 + 4 i. That one point refutes the first two variants over ℂ for all six rules. The absolute values fail at x = i. For -1 ≤ n ≤ 1 the argument of xⁿ stays below π, and a + b xⁿ lies between the directions of 1 and xⁿ if a and b are not negative.

Rules I tried and left open, and why: none of these. I didn't look for the largest region over ℂ for complex coefficients or |n| > 1.

### Part 7: Roots of c x^q as the new variable, for every exponent

These are the three rules csp256 reserved in the claim issue as the group after that: the substitution y = (c x^q)^(1/q), printed for an n that is not an integer, with n q ∈ ℤ. No statement of an existing rule changes; `PositiveCoefficient` and `LargeExponents` stay as they are.

- 1.1.3.1: new `ProofsMonomialRootForEveryExponent` (#53 and 4.16 #50, which are the same statement)
- 1.1.3.2: new `ProofsMonomialRootForEveryExponent` (#109, with a factor (d x)^m)

Each of the three rules gets the same four variants, 12 in all.

| Variant | Exponents | New variable y | ℝ | ℂ |
|---|---|---|---|---|
| `PositiveBase` | every n ∉ ℤ; every n if c > 0 and q is not an odd integer | as printed | proved | refuted |
| `AbsoluteBase` | every n that is not an odd integer | \|c x^q\|^(1/q) | proved | refuted |
| `AwayFromBranchCuts` | c x^q off (−∞, 0]; n q ∈ ℤ, or 1/q real from −1 to 1 | as printed | refuted | proved |
| `PositiveCoefficientOffCut` | c x^q > 0, for c > 0 and every n and q ≠ 0 | as printed | proved | refuted |

- **n q ∈ ℤ isn't needed over ℝ.** If n is not an integer, c x^q is positive wherever the integrand has a value, so y > 0 and y^(n q) = (c x^q)^n for every n.
- **1.1.3.2 #109 over ℂ** also needs m ∈ ℤ, or 1/q real from −1 to 1, as in `LargeExponents`.
- **`PositiveCoefficientOffCut`** also needs p ∈ ℤ or a > 0 or b > 0 (and m ∈ ℤ or d > 0 in #109), so that the cut leaves a point where the integrand has a value.
- **What is left over ℝ:** an odd integer n where c x^q < 0. There y^(n q) with the absolute value is −(c x^q)^n, so the formula would need another integral.

The refutations over ℂ of the first and the last variant, and the one over ℝ, are points where the integrand is −1 and y has no value. `AbsoluteBase` fails over ℂ because a constant C in the new integral adds C x/|x| to the result.

Rules I tried and left open, and why: none of these. The conditions are sufficient; I didn't look for the largest region over ℂ.

### Part 8: Roots of (c x^q)^n as the new variable, for integers n and even q

These are the six rules csp256 confirmed in the claim issue as the next group: the other substitutions in the same two sections. No statement of an existing rule changes; `SmallExponents` and `AbsoluteValueForm` stay as they are.

- 1.1.3.1: new `ProofsMonomialPowerRootForEveryExponent` (#55 and 4.16 #51, which are the same statement; #54 and unreleased #65, likewise)
- 1.1.3.2: new `ProofsMonomialPowerRootForEveryExponent` (#111 and #110, with a factor (d x)^m)

There are 12 new variants.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| #55, 4.16 #51, #111 | `WithoutSignChange` | every n ≠ 0, no point left out, unless n and q are integers and n q is odd (and not ±1) | proved | refuted |
| #55, 4.16 #51, #111 | `PositiveVariable` | every n ≠ 0, x > 0 | proved | refuted |
| #55, 4.16 #51, #111 | `AwayFromBranchCuts` | every n ≠ 0 off the cuts; n q ∈ ℤ, or 1/(n q) real from −1 to 1 | refuted | proved |
| #54, unreleased #65, #110 | `PositiveVariable` | every q, x > 0 | proved | refuted |

- **#55, 4.16 #51 and #111** substitute y = ((c x^q)^n/c^n)^(1/(n q)) and are printed for an n that is not an integer. The new variants need q ≠ 0 and a value of c^n. For integers n and q the base of y is x^(n q), so y is |x| for an even n q, and has no value for x < 0 and an odd n q, except for ±1.
- **#54, unreleased #65 and #110** substitute y with y^k = x, k the denominator of n. The proved form over ℝ leaves out even q, because x^(1/k) has no value for x < 0. On x > 0 every q is fine.
- **#111 over ℂ** also leaves out the cut of d y, so that (d y)^m has a value.
- **Conditions for ℝ with a factor (d x)^m:** m ∈ ℤ or d > 0. `PositiveVariable` of #55, 4.16 #51 and #111 also needs p ∈ ℤ or a > 0 or b c^n > 0, so that the cut leaves a point where the integrand has a value.

The refutations are points where the integrand has a value and y has none.

Rules I tried and left open, and why: none of these. I believe that the conditions of `WithoutSignChange` are exact for #55 and 4.16 #51, apart from parameters for which the integrand has no value; that is not proved in Lean. The other conditions are sufficient.

### Part 9: The quotient x/(a + b x^n)^(1/n), for every exponent

These are the four rules csp256 confirmed in the claim issue as the next group, and #70 and #72, which csp256 offered with them. No statement of an existing rule changes; `AbsoluteValueForm` and `AwayFromBranchCuts` stay as they are.

- 1.1.3.1: new `ProofsQuotientByRootForEveryExponent` (#33, #34)
- 1.1.3.2: new `ProofsQuotientByRootForEveryExponent` (#69, #71, and #70 and #72 in their corrected forms)

There are 10 new variants.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| #33, #34, #69, #71 | `PositiveBase` | every n ≠ 0, m and p, where a + b x^n > 0 | proved | refuted |
| #33, #34, #69, #71 | `SmallExponents` | a > 0, b ≥ 0, every real n ≠ 0 from −1 to 1, every m and p; over ℂ off the negative real axis | proved | proved |
| #70 and #72, corrected | `PositiveBase` | every n ≠ 0, m and p, where both bases are positive | proved | refuted |

- **The substitution** is y = x/(a + b x^n)^(1/n), printed for integers n and m and a p that is no integer. With s = p + (m + 1)/n the result has the factor a^s. #34 and #71 write it as (a/(a + b x^n))^s (a + b x^n)^s.
- **Conditions of `PositiveBase`:** a ≠ 0, and a > 0 or s ∈ ℤ. For a < 0 and any other s the result has no real value, for example at a = −1, b = 1, n = 2, m = 0, p = 1, x = 2, where the integrand is 3. For p ∈ ℤ also a > 0 or b > 0, so that the cut leaves a point where the integrand has a value.
- **`SmallExponents` over ℂ:** the argument of a + b x^n lies between 0 and n arg x, so that of y lies between 0 and arg x, and every power splits.
- **#70 and #72** have two bases with a₂ b₁ + a₁ b₂ = 0. Their product is a₁ a₂ + b₁ b₂ x^(2 n), so the proof for one base covers them, with 2 n for n.

The refutations are points where the integrand has a value and y has none.

Rules I tried and left open, and why: none of these. The conditions are sufficient. The notes name what is left out, above all a + b x^n < 0 with an integer p, which I didn't look at.

### Part 10: The quotient x^(n/k)/(a + b x^n)^(1/k), for every exponent

These are the seven rules csp256 reserved in the claim issue as the next group. No statement of an existing rule changes; #29's `AbsoluteValueForm` and `AwayFromBranchCuts` stay as they are.

- 1.1.3.3: new `ProofsQuotientByRootForEveryExponent` (#6)
- 1.1.3.2: new `ProofsQuotientOfRoots` (unreleased #107 and #108)
- 1.1.3.4: new `ProofsQuotientOfRoots` (#56)
- 1.1.2.2: new `ProofsQuotientByRootForEveryExponent` (#29, #33)
- 1.1.2.4: new `ProofsQuotientOfRoots` (#56)

There are 11 new variants.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| 1.1.3.3 #6 | `PositiveBase` | every n with n p + 1 = 0, where a + b x^n > 0 | proved | refuted |
| 1.1.3.3 #6 | `SmallExponents` | a > 0, b ≥ 0, every real n from −1 to 1; over ℂ off the negative real axis | proved | proved |
| 1.1.3.2 #107, 1.1.3.4 #56 | `PositiveVariableAndBase` | a > 0, every n ≠ 0, every m and s, rational p, where x > 0 and a + b x^n > 0 | proved | refuted |
| 1.1.3.2 #107, 1.1.3.4 #56 | `SmallExponents` | a > 0, a real b, every real n ≠ 0 from −1 to 1, every m and s, rational p; over ℂ where x and a + b x^n are off the negative real axis | proved | proved |
| 1.1.3.2 #108 | `PositiveVariableAndBases` | a₁, a₂ > 0, every n ≠ 0, every m and s, rational p, where x and both bases are positive | proved | refuted |
| 1.1.3.2 #108 | `SmallExponents` | a₁, a₂ > 0, a real b₁, every real n ≠ 0 from −1/2 to 1/2, every m and s, rational p; over ℂ where x and both bases are off the negative real axis | proved | proved |
| 1.1.2.2 #29 | `PositiveBase` | every m and p, where a + b x^2 > 0 | proved | refuted |
| 1.1.2.2 #33, 1.1.2.4 #56 | `PositiveVariableAndBase` | a > 0, every m and s, rational p, where x > 0 and a + b x^2 > 0 | proved | refuted |

- **The substitutions:** #6 and #29 use y = x/(a + b x^n)^(1/n), as in the last group. The others use y = x^(n/k)/(a + b x^n)^(1/k) with k = Denominator[p] and are printed for an integer s = p + (m + 1)/n, or p + (m + 1)/(2 n) with two bases. The variants drop that condition, and for the two #56 also the one that q is an integer.
- **a > 0** is needed for an s that is no integer, because the result has the factor a^s. For an integer s the printed rules allow every a ≠ 0 and have no cuts, so they are not special cases of the variants.
- **A real b over ℂ:** for −1 ≤ n ≤ 1 the arguments of x^n and a + b x^n differ by less than π, also for b < 0, because Im(x^n) Re(a + b x^n) − Re(x^n) Im(a + b x^n) = a Im(x^n). So every power of y splits. For 1.1.3.3 #6 this is not enough, because 1/n is at least 1 there, and for b < 0 the formula can fail.
- **q in the two #56:** for a q that is no integer, 1.1.3.4 #56 has c > 0 and a real d in `SmallExponents`. `PositiveVariableAndBase` has c > 0, or d > 0 and b ≥ 0, so that the cuts leave a point.
- **The quadratics** have n = 2, outside the range of `SmallExponents`, so they get only the variant over ℝ.

The refutations are points where the integrand has a value, and y or the new integrand has none, or where the new integrand has another value.

Rules I tried and left open, and why: none of these. The conditions are sufficient. The notes name what is left out, above all x < 0 and a + b x^n < 0.

### Part 11: The substitution y = x^n, and powers of x out of a sum, for every exponent

These are the seven rules csp256 reserved in the claim issue as the next group. No statement of an existing rule changes.

- 1.1.3.4: new `ProofsRule001ForEveryExponent` (#1) and `ProofsRule079ForEveryExponent` (#79)
- 1.1.3.6: new `ProofsRule001ForEveryExponent` (#1)
- 1.2.3.4: new `ProofsRules001To002ForEveryExponent` (#1, #2)
- 1.1.3.1: new `ProofsRule035ForEveryExponent` (#35)
- 1.1.3.3: new `ProofsRule072ForEveryExponent` (#72)

There are 20 new variants.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| 1.1.3.4 #1, 1.1.3.6 #1, 1.2.3.4 #1 and #2 | `PositiveVariable` | b > 0 (e > 0 in 1.2.3.4), every n ≠ 0 and every m, where x > 0 | proved | refuted |
| the same four | `SmallExponents` | b > 0 (e > 0 in 1.2.3.4), every real n ≠ 0 from −1 to 1 and every m; over ℂ off the negative real axis, over ℝ with no point left out | proved | proved |
| 1.1.3.1 #35, 1.1.3.3 #72, 1.1.3.4 #79 | `PositiveVariable` | every exponent, where x > 0 | proved | refuted |
| the same three | `WithoutSignChange` | the exponents for which nothing has to be left out | proved | refuted |
| the same three | `AbsoluteBases` | an exponent p (#35) or q that is no integer, with absolute values, for x < 0, too | proved | refuted |
| 1.1.3.1 #35 | `AwayFromBranchCuts` | −1 ≤ n ≤ 1, real a and b, a > 0 or b > 0, off the negative real axis | proved | proved |
| 1.1.3.3 #72, 1.1.3.4 #79 | `AwayFromBranchCuts` | −1 ≤ n ≤ 1, real c and d, c > 0 or d > 0, off the negative real axis over ℂ | refuted | proved |

- **y = x^n:** the four rules are printed for an integer (m + 1)/n. The result has the factor b^(r) with r = (m + 1)/n − 1, so b > 0 is needed over ℝ for any other r. Then (b x^n)^(p + r) = (b x^n)^p b^r x^(n r), and x^m = x^(n r) x^(n − 1) for x > 0. For −1 ≤ n ≤ 1 the argument of x^n is n arg x, so the same holds over ℂ off the negative real axis.
- **Powers of x out of a sum:** #35 is printed for an integer p, the other two for an integer q. The four variants are the same as for the six rules of part 6. In `PositiveVariable` of #72 and #79 one condition is new, for a p that is no integer: b ≥ 0, d ≥ 0 or a c > b d. Without it the cut x > 0 can leave no point: (1 − x)^(1/2) (1 − 1/x)^(1/2) has a value only for x < 0.
- **The conditions on c, d and so on in the `PositiveVariable` variants** are also only there so that the cut leaves a point where the integrand has a value.

The refutations are points where the integrand has a value, and the new integrand has none or another value.

Rules I tried and left open, and why: none of these. The conditions are sufficient. The notes name what is left out.

### Part 12: The substitutions y = x^n and y = x^(m + 1) in fourteen more rules

These are the fourteen rules csp256 reserved in the claim issue as the next group. No statement of an existing rule changes.

- 1.1.3.2 (#8, #9, #83, #84), 1.1.3.4 (#6, #63), 1.1.3.6 (#7, #26), 1.2.3.2 (#8, #32) and 1.2.3.4 (#11, #12, #85, #86): a new `ProofsSubstitutionsForEveryExponent` in each section

There are 27 new variants.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| y = x^n: 1.1.3.2 #8 and #9, 1.1.3.4 #6, 1.1.3.6 #7, 1.2.3.2 #8, 1.2.3.4 #11 and #12 | `PositiveVariable` | every n ≠ 0 and every m, where x > 0 | proved | refuted |
| the same seven | `SmallExponents` | every real n ≠ 0 from −1 to 1 and every m; over ℂ off the negative real axis, over ℝ with no point left out | proved | proved |
| y = x^(m + 1): 1.1.3.2 #83 and #84, 1.1.3.4 #63, 1.1.3.6 #26, 1.2.3.2 #32, 1.2.3.4 #85 and #86 | `PositiveVariable` | every m ≠ −1 and every n, where x > 0 | proved | refuted |
| the same without #84 | `SmallExponents` | every real m + 1 ≠ 0 from −1 to 1 and every n; over ℂ off the negative real axis, over ℝ with no point left out | proved | proved |

- **The idea:** the rules are printed for an integer (m + 1)/n or n/(m + 1), so that the powers of y are powers of x. That needs only (x^k)^s = x^(k s), with k = n or m + 1. It holds for x > 0, and for a real k from −1 to 1 off the negative real axis. Nothing is asked of the other parameters over ℂ; they can be any numbers.
- **1.1.3.2 #84** has a `SmallExponents` on `main` already, so there is only the variant for x > 0. Over ℝ the printed rule fails only for integers m and n with an n/(m + 1) that is no integer, so that is what the variant adds.
- **1.1.3.2 #9 and #83:** the `IntegerRatio` variants stay as they are.
- **The conditions on the coefficients** in `PositiveVariable` only see to it that the cut leaves a point where the integrand has a value: for an exponent that is no integer, one coefficient of its sum must be positive.
- **One more condition in 1.2.3.4**, for p and q that are no integers and an odd integer n: a > 0, or c > 0 and e ≥ 0. Without it there are integrands like (1 − x)^(1/2) (x^2 − 1)^(1/2), which have a value only for x < −1. It is sufficient, not exact; the notes have an example it loses.

The refutations are at x = i with n = 2 or m + 1 = 2: y = −1, and the new integrand contains (−1)^(−1/2) or (−1)^(1/2), which have no value.

Rules I tried and left open, and why: none of these. The conditions are sufficient. The notes name what is left out.

### Part 13: The same substitutions for sums of powers, polynomials, quotients and a root

These are the eighteen rules csp256 reserved in the claim issue as the next group. No statement of an existing rule changes.

- 1.1.4.2 (#6, #14), 1.1.4.3 (#1, #7), 1.1.3.8 (#4, #6, #26), 1.1.4.4 (#2, #7) and 1.2.3.6 (#5, #22): a new `ProofsSubstitutionsForEveryExponent` in each section
- 1.1.1.1 (#27): a new `ProofsRule027ForEveryExponent`; 1.4.1 (#62) and 1.4.3 (#62): a new `ProofsRule062ForEveryExponent` in each
- 4.16 rules: 1.2.3.2 (#6): a new `ProofsVersion4_16Rule006ForEveryExponent`; 1.2.3.4 (#11, #77, #78): a new `ProofsVersion4_16Rules011To078ForEveryExponent`

There are 36 new variants, two for each rule.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| y = x^n: 1.1.1.1 #27, 1.1.3.8 #6, 1.1.4.2 #6, 1.1.4.3 #1, 1.1.4.4 #2, 1.2.3.6 #5, 1.4.1 #62, 1.4.3 #62, 4.16 1.2.3.2 #6, 4.16 1.2.3.4 #11 | `PositiveVariable` | every n ≠ 0 and every m, where x > 0 | proved | refuted |
| the same ten | `SmallExponents` | every real n ≠ 0 from −1 to 1 and every m; over ℂ off the negative real axis, over ℝ with no point left out | proved | proved |
| y = x^(m + 1): 1.1.3.8 #4 and #26, 1.1.4.2 #14, 1.1.4.3 #7, 1.1.4.4 #7, 1.2.3.6 #22, 4.16 1.2.3.4 #77 and #78 | `PositiveVariable` | every m ≠ −1 and every n, where x > 0 | proved | refuted |
| the same eight | `SmallExponents` | every real m + 1 ≠ 0 from −1 to 1 and every n; over ℂ off the negative real axis, over ℝ with no point left out | proved | proved |

- **The idea** is that of the previous part: (x^k)^s = x^(k s), with k = n or m + 1.
- **1.1.4.x:** for (a x^j + b x^n)^p with j ≠ n and a p that is no integer, a > 0 or b > 0 is enough for a value at some x > 0. For the two powers in 1.1.4.3 there is one more condition, if p and q are no integers but j, k and n are: a, b ≥ 0 or c, d ≥ 0. It is sufficient, not exact; the notes have an example it loses.
- **Polynomials Pq(x^n):** the coefficients can be any numbers. In `SmallExponents` Pq can be any function. `PositiveVariable` keeps the condition `PolyQ`, which says that Pq has a value at x > 0.
- **1.4.1 #62:** if p and n/2 are no integers but n is one, e a c > 0 or e b d > 0. Sufficient, not exact, with an example in the note.
- **1.4.3 #62:** a > 0 or b > 0. The condition b c = a d of the printed rule is not needed.
- **1.1.1.1 #27:** the result contains a^((m + 1)/n − 1), so a > 0 is needed for an (m + 1)/n that is no integer. `SmallExponents` always asks for a > 0.

The refutations are at x = i with n = 2 or m + 1 = 2: y = −1, and the new integrand contains (−1)^(−1/2) or (−1)^(1/2), which have no value.

Rules I tried and left open, and why: none of these. The conditions are sufficient. The notes name what is left out.

### Part 14: The same substitutions in functions of x^n, in chapters 3 to 7

These are the 27 rules csp256 reserved in the claim issue as the next group. No statement of an existing rule changes.

- 3.1.4 (#28): a new `ProofsRule028ForEveryExponent`; 3.4 (#9, #30): a new `ProofsRules009And030ForEveryExponent`
- 4.1.12 (#29, #30, #69, #70), 4.3.11 (#1, #2, #9, #10), 4.5.11 (#1, #2, #9, #10), 5.3.2 (#9, #10), 6.1.12 (#23, #24, #59, #60), 6.3.11 (#9, #10), 6.5.11 (#9, #10) and 7.3.2 (#9, #10): a new `ProofsSubstitutionsForEveryExponent` in each section

There are 54 new variants, two for each rule.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| y = x^n: all but the next four | `PositiveVariable` | every n ≠ 0 and every m, where x > 0 | proved | refuted |
| the same 23 | `SmallExponents` | every real n ≠ 0 from −1 to 1 and every m; over ℂ off the negative real axis, over ℝ with no point left out | proved | proved |
| y = x^(m + 1): 4.1.12 #69 and #70, 6.1.12 #59 and #60 | `PositiveVariable` | every m ≠ −1 and every n, where x > 0 | proved | refuted |
| the same four | `SmallExponents` | every real m + 1 ≠ 0 from −1 to 1 and every n; over ℂ off the negative real axis, over ℝ with no point left out | proved | proved |

- **The idea** is that of the two previous parts: (x^k)^s = x^(k s), with k = n or m + 1. The other factor is a function of x^n, and the same function of y afterwards, with the same cuts. So `SmallExponents` asks nothing of the other parameters; p, q, r and s need not be integers.
- **Points x > 0 in `PositiveVariable`:** the trigonometric functions are periodic, so an integrand with a value anywhere has one at some x > 0. For the hyperbolic and inverse functions this holds for an integer p; for other p there is a condition that the base is positive somewhere. It is exact for sinh, arctanh and arccoth, and sufficient for the others, with a lost example in each note.
- **Logarithms:** 3.1.4 #28 needs c > 0. 3.4 #9 and #30 ask for c > 0 and d > 0 or e > 0, which is sufficient. An exponent of a second factor or of the logarithm that is no integer needs one more condition each; the notes have them.

The refutations are at x = i with n = 2 or m + 1 = 2: y = −1, and the new integrand contains (−1)^(−1/2) or (−1)^(1/2), which have no value.

Rules I tried and left open, and why: none of these. The conditions are sufficient. The notes name what is left out.

### Part 15: The substitution y = 1/x for every exponent

These are 18 rules with y = 1/x, which I proposed in the claim issue. No statement of an existing rule changes.

- 1.1.3.2 (#73, #74), 1.1.3.3 (#3), 1.1.3.4 (#57), 1.1.3.5 (#14), 1.1.3.6 (#21), 1.2.3.1 (#3), 1.2.3.2 (#27), 1.2.3.3 (#3, #4), 1.2.3.4 (#75, #76) and 8.9 (#6, #10, #21, #28, #34, #43): a new `ProofsReciprocalSubstitutionForEveryExponent` in each section

There are 18 new variants, one for each rule.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| 1.1.3.x and 8.9 | `DefinedInput` | every n and m, no condition | proved | proved |
| 1.2.3.x | `DefinedInput` | every n and m, with n2 = 2 n | proved | proved |

- **The printed rules** need a negative n (an integer, except in 8.9 #43) and an integer m. Some also have a condition such as b c − a d ≠ 0 that only chooses between rules.
- **The idea** is that of the `…DefinedInput` variants in 1.1.3.1, so I took that name: x^n = y^(−n) holds wherever x^n has a value, because 1/x is on the negative real axis only if x is. Every sum with x^n, and the product logarithm of a x^n, is then the same number on both sides. No point is left out.
- **The proofs** use `InterpretationLaws.substitution_reciprocal` and `InterpretationLaws.reciprocal_power`, so one theorem for each rule covers ℝ and ℂ.

Rules I tried and left open, and why: none of these.

### Part 16: Powers out of sums and half-integer powers, for exponents that are not integers

These are the 14 rules that csp256 reserved in the claim issue for exponents that are not integers. No statement of an existing rule changes.

- 1.1.1.4 (#41, and #39 of Rubi 4.16), 1.1.2.9 (#110) and 1.2.1.4 (#103 of Rubi 4.16): a new `ProofsHalfIntegerPowersForEveryExponent` in each section
- 1.4.1 (#31, #32, #33), 4.7.5 (#74, #75, #76), 9.3 (#12), 1.2.1.1 (#4), 1.2.1.2 (#23) and 1.2.1.3 (#26): a new `ProofsPowersOutOfSumsForEveryExponent` in each section
- `OSR/Toolkit/PowersOfFunctionsOutOfSums.lean`: the lemmas they share

There are 33 new variants.

| Rules | Variant | Parameters | ℝ | ℂ |
|---|---|---|---|---|
| half-integer powers (4) | `NonIntegerExponent` | n ∉ ℤ, no cut | proved | proved |
| the same | `AwayFromBranchCuts` | every n (for a constant base n ∉ ℤ), off the cut of the power | refuted | proved |
| 1.4.1, 4.7.5, 9.3 | `WithoutSignChange` | p ∈ ℤ, or an exponent of y that is no integer, or r and p r even | proved | refuted |
| all ten sums | `AbsoluteBases` | p ∉ ℤ, powers of absolute values | proved | refuted |
| 1.4.1 | `AwayFromBranchCuts` | coefficients ≥ 0, exponents between −1 and 1, off the negative real axis | refuted | proved |
| 4.7.5 | `NonnegativeCoefficients` | the same, with one exponent that is no integer, no cut | proved | proved |
| 1.2.1.1, 1.2.1.2 | `PositiveVariable` | b > 0 or c > 0 (and e > 0), for x > 0 | proved | refuted |

- **The printed rules** need an integer p (or a half-integer n).
- **The free factors** stay arbitrary functions of x, and so do F in 4.7.5 and u, v and w in 9.3. No factor that is only constant between two zeros of F or u goes in front of the integral.
- **4.7.5 has no cut:** F can be a negative constant, and then no point is off the cut. If one exponent is no integer, the integrand has no value there anyway.
- **9.3 has no range over ℂ:** v(x) is an arbitrary function, so a + u(x)^(−n) v(x) can have any argument.
- **Integer n in the half-integer rules:** over ℂ they are included. Over ℝ they can't be: at n = 1 and c + d x = −1 the integrand has a value and the root has none.

Rules I tried and left open, and why: a range over ℂ for 1.2.1.1 #4, 1.2.1.2 #23 and 1.2.1.3 #26 was not looked for.

### Part 17: Cardano's factors of a cubic, off the cuts

These are the two rules that csp256 reserved in the claim issue after batch sixteen, the last two without a result over ℂ. No statement of an existing rule changes.

- 1.3.1 (#5 and #16): the new `ProofsCardanoFactorsOffBranchCuts`
- `OSR/Toolkit/CardanoFactors.lean`: the lemmas about Cardano's formula

There are 8 new variants, and both printed rules are refuted over ℂ. Let D = 4 b³ d + 27 a² d², and z = −9 a d² + √3 d √D.

| Variant (for #5 and #16) | Roots in the result | ℝ | ℂ |
|---|---|---|---|
| `OffBranchCuts` | RUBI's own: √D, z^(1/3) | proved | proved |
| `OppositeCubeRootOffBranchCuts` | √D, −(−z)^(1/3) | proved | proved |
| `NegativeDiscriminantOffBranchCuts` | i √(−D), z^(1/3) | not stated | proved |
| `NegativeDiscriminantOppositeCubeRootOffBranchCuts` | i √(−D), −(−z)^(1/3) | not stated | proved |

- **Conditions:** d ≠ 0, and the cube root has a value. The other printed conditions are not needed. They hold for every exponent p.
- **Cuts:** over ℂ those of the two factors. Over ℝ there is no cut, because the quadratic factor is a sum of squares.
- **Together** the four cover every choice of the parameters that the printed rules allow over ℂ. Over ℝ the first two cover D ≥ 0 (with z ≠ 0), and `RealRootFactors` on `main` covers the rest.
- **Counterexample over ℂ:** a = d = 1, b = −1, p = 3/2, x = 0, and e = f = m = 1 for #16. The integrand is 1, and z = −9 + √69 is negative, so z^(1/3) has no value.

### Part 18: The scale inside the power in substitutions

These are the 26 rules that csp256 reserved in the claim issue after batch seventeen. No statement of an existing rule changes.

- One new file `ProofsScaleInsidePower` in each of the 15 sections

There are 26 new variants `ScaleInsidePower`, one for each rule, proved over ℝ and over ℂ.

| Rules | Substitution | What the printed rule asks for | What the variant asks for |
|---|---|---|---|
| 5.1.4 #41, 5.5.1 #9 #10, 5.5.2 #9 #10, 7.1.2 #4, 7.1.4 #21, 7.1.5 #4, 7.2.2 #4, 7.2.4 #39 #40 #46, 7.2.5 #4 #20, 7.5.1 #9 #10, 7.5.2 #11 #12 | y = arcsec(c x) and the like | an integer m or c > 0 | c ≠ 0, where the integrand allows c = 0 |
| 1.4.1 #69 #72 #74 #75 | y = c/x | an integer m (or 2 n) or c > 0 | c ≠ 0 |
| 1.1.2.8 #2 #3, 1.1.2.9 #11, 1.2.1.3 #12 | y = √(c + d x) | two integer exponents | d ≠ 0 |

- **The change:** the printed rules take the scale out of the powers in the new integral, (y/c)^m = y^m/c^m. The variants leave it inside. Then both integrands have the same powers of the same numbers, so no cut is needed.
- **What stays:** the conditions that have nothing to do with the scale. In the square root rules the exponent of the function under the root is still not an integer, because then the root has a value wherever the power has one.
- **Over ℝ** the variants of 7.2.2 #4, 7.2.4 #39 #40 #46, 7.5.1 #9 and 1.4.1 #74 add nothing: where the integrand has a value, the printed condition holds. Over ℂ they do. The notes say so.

### Part 19: Constants and denominators inside the powers in substitutions

These are the 23 rules that csp256 reserved in the claim issue after batch eighteen. No statement of an existing rule changes.

- One new file `ProofsScaleInsidePower` in each of 11 sections, and `ProofsQuotientInsidePower` in 3.2.1 and 3.2.2
- `OSR/Toolkit/ReciprocalRootBase.lean`: x = 1/(b y^k) under y = 1/(b x)^(1/k)

There are 23 new variants, one for each rule, proved over ℝ and over ℂ.

| Rules | Substitution | What the printed rule asks for | What the variant asks for |
|---|---|---|---|
| 1.1.3.2 #75 #76, 1.1.3.4 #58, 1.1.3.6 #22, 1.1.3.8 #22, 1.2.3.2 #28, 1.2.3.4 #77 #78, 1.2.3.6 #16 | y = 1/(c x)^(1/k) | an integer n or c > 0 | c ≠ 0 |
| 1.2.1.1 #18, 1.2.1.2 #81 | y = b + 2 c x | an integer p or 4 a − b²/c > 0, and b² ≠ 4 a c | c ≠ 0 |
| 3.2.1 #20 #21, 3.2.2 #10 #11 | y = (a + b x)/(c + d x) | integers m (and q) | nothing of m and q |
| 5.3.4 #43 #44 #107 to #110, 7.3.4 #107 #109 | y = arctan(c x) and the like | integers or half-integers m and q, or d > 0 | nothing of m and q |

- **The change:** in the new integral the constant or the denominator stays inside the power, for example ((4 a c − b² + y²)/(4 c))^p in 1.2.1.1 #18.
- **What stays:** e = ± c² d and the branch cut of the arctangent over ℂ in 5.3.4, m rational in the first row, and the integer n with mn = −n in 3.2.1 #21 and 3.2.2 #11. In 1.2.3.x the condition n2 = 2 n isn't needed any more.
- **5.3.4 #44, #108 and #110** have the same statements as the variants of #43, #107 and #109, under their own names, because those cover the half-integer exponents too.

## Checks

I ran the checks once, on the last commit (441ef3df), on top of `main` at 2d2a2b5f.

- **`just verify-changed`:** partly run. The forbidden-token scan, the build (19004, 8623 and 8314 jobs) and the export (13502 integration rules and 11946 fractional-power records) passed. It then stopped at its validate step, because `uv` isn't installed here, and there was no leanchecker replay (`--replay`). In place of the validate step I checked the 412 records of the new variants, not the rest of the export, against `schemas/ruleset.schema.json` and `schemas/fractional_powers.schema.json` with the Python `jsonschema` package: 0 errors.
- **`scripts/check_mine.py`** against `main`, and for the last commit: passed.
- **`scripts/check_instances.py`:** 0 without an instance.
- **`just scope`:** one complaint, as expected: rows of printed rules in `data/layout-v2.tsv` name the new proofs files now (parts 1 to 4 and 17).
- **`#print axioms`:** the new theorems use only `propext`, `Classical.choice` and `Quot.sound`. Two helper theorems of 1.1.1.3 (the `_thin` theorems of unreleased #70 and #72) are private, so `#print axioms` could not name them; the theorems that use them are in the list.
- No `sorry`, `admit`, `native_decide` or new axiom, and no generated file edited.
- Each counterexample has a docstring that names its witness. Each new variant has a note with an instance.
- An AI agent (Claude Code) wrote the proofs and this text. "I have read the statements" is for dtj2000 to confirm.

## Notes

- **Files:** as csp256 suggested in the claim issue, new variants are in new proofs files. Where a new file has a theorem about the printed rule, its row in `data/layout-v2.tsv` names that file.
- **Not changed:** `data/condition-ranges.tsv` still says "sufficient" for the rules of parts 5 to 16 that it lists, because contributors' changes don't cover that file. Their notes start with `strengthened:`, because the scope check wants that or `corrected:`.
- Part 1: **Toolkit files that may be useful elsewhere:** `BranchCutListedExpressions` (a list of cut expressions is thin when each one varies), `RootQuadraticReadings`, `ComplexCubeRootPowers` and `ThreeQuarterPowers` (where the powers 1/2, 1/3, 1/4, 2/3 and 3/4 are defined over ℝ and ℂ, and what they are).
- Part 1: **The other toolkit files** have the derivatives. `CubicBinomialSquareRoot`, `LinearFourthRootQuadratic` and `QuarticBinomialSquareRoot` have the algebra for any field, and files with `Complex…` and `Real…` in their names use it.
- Part 1: `data/rule-notes.tsv` says of the `AbsoluteValueForm` of 1.1.2.3 #28 that "the middle term must use the derivative of arctanh, not arctan". The rule as stated already has arctanh in that place, and the variant is proved with it. So the remark seems to be about an earlier reading. I didn't change it.
- Part 1: The check scripts needed small changes to run on Windows: `fcntl`, `:` in `LEAN_PATH`, and `\` in relative paths. I made those outside the repository. Tell me if you would like them as a separate pull request.
- Part 2: **Toolkit files that may be useful elsewhere:**
  - `ComplexCubicBinomialLinearFractions`: the derivatives of arctan((1 + 2 z/P)/√3) and ln(z - P) for any linear z and P = m (a + b x³)^(1/3), and a proof that they vary. The three rules of 1.4.3 are combinations of these.
  - `LinearFourthRootLogarithm`: (1 - z)/(1 + z) is off the cut exactly when 1 - z² is.
  - `ComplexCubeRootQuadraticTrinomial`: `not_hasDerivAt_add_log_of_neg_real`, for refuting a rule because one logarithm jumps while the other terms are continuous.
- Part 3: **Toolkit files that may be useful elsewhere:**
  - `ResidualIntegrandValue`: in a rule ∫ F = C(x) ∫ H, the value of F is C times the value of H at every point where C is differentiable. It refutes any such rule from two numbers.
  - `EllipticPiLinearRatio`: the real derivative of EllipticPi(n, arcsin(√X₂ √(f + g x)/(√Y₂ √(d + e x))), m), with its domain.
  - `QuarticRegularLogarithm`: a logarithm plus EllipticF - EllipticPi as the antiderivative of (1 + q² x²)/((d + e x²) √(a + c x⁴)) for c = a q⁴ and d e < 0, across the points where the usual form jumps.
- Part 4: **Toolkit file that may be useful elsewhere:** `QuarticTrinomialSquareRoot` has the antiderivative of √(a + b x² + c x⁴)/(d + e x⁴) for c d + a e = 0 over any field with derivatives, then over ℂ and ℝ, with the domain.
- Part 5: **Toolkit file that may be useful elsewhere:** `BinomialClosedFormsOffCut` has the derivative of the ₂F₁ antiderivative of a binomial for an integer exponent or a positive constant term, points on the real line that the cuts leave, and the step from a statement at a point off the listed cuts to a rule with heads, over ℝ and over ℂ.
- Part 6: **Toolkit file that may be useful elsewhere:** `PowersOfXOutOfSums` has when (x^r w)^p = x^(r p) w^p holds over ℝ and over ℂ, sums of terms in a sector of the complex plane, the statement of a reduction rule at one point, and the step from there to a rule off the cut x ≤ 0 or to a refutation.
- Part 7: **Toolkit file that may be useful elsewhere:** `RootsOfMonomials` has the rule for any new variable y with y' = y/x and y^(n q) = (c x^q)^n, and two ways to refute a substitution rule at a point.
- Part 8: **Toolkit file that may be useful elsewhere:** `RootsOfMonomialPowers` has both substitutions for an integrand that may leave points out, and when the cut x > 0 leaves a point over ℝ.
- Part 9: **Toolkit file that may be useful elsewhere:** `QuotientByRootForEveryExponent` has the substitution with one and with two binomials for an integrand that may leave points out, and the bound for the argument of a + b x^n over ℂ.
- Part 10: **Descriptions:** 51 of my variants in parts 4 and 6 to 9 named the number of the 4.17.3.0 release after "RUBI", where the printed rule has another number or "Rubi 4.17.3.0". One commit writes "Rubi 4.17.3.0" there instead, so that the number is unambiguous. No statement or proof changes in it.
- Part 10: **Toolkit files that may be useful elsewhere:** `QuotientOfRoots` has the substitution y = x^(n/k)/(a + b x^n)^(1/k) with one and with two binomials and with a further factor, and the bound for the arguments of two real binomials in x^n over ℂ (`abs_arg_binomial_sub_arg_binomial_lt_pi`). `QuotientByRootOverBinomial` has the one for (a + b x^n)^p/(c + d x^n).
- Part 11: **Toolkit files that may be useful elsewhere:** `PowerVariable` says when every power splits for y = x^n. `PositivePoints` has points x > 0 where binomials or a quadratic in x^n have a value, for exponents that need not be integers.
- Part 12: **Toolkit files that may be useful elsewhere:** `PowerOfPower` says when (x^k)^s = x^(k s). `PositivePointsOfProducts` has points x > 0 where a product of three binomials, or of a binomial and a trinomial in x^n, has a value.
- Part 13: **Toolkit files that may be useful elsewhere:** `PositivePointsOfPowerSums` and `PositivePointsOfQuotientsAndRoots` have points x > 0 where such an integrand has a value. `PolynomialHead` is for rules whose only head is `PolyQ`: a function that satisfies it has a value everywhere, and a rule can be refuted over ℂ with the constant 1 as the polynomial.
- Part 14: **Toolkit files that may be useful elsewhere:** `PositivePointsOfFunctions` and `PositivePointsOfInverseFunctions` have points x > 0 where a power of a + b F(c + d x^n) has a value, for the trigonometric, hyperbolic and inverse functions and the logarithm.
- Part 15: **The name** `DefinedInput` and the empty list of conditions follow the reciprocal variants of 1.1.3.1 on `main`.
- Part 16: **1.2.1.3 #26 has no `PositiveVariable`:** the powers of d + e x and f + g x may have values only for x < 0. `AbsoluteBases` is the printed form for x > 0.
- Part 17: **The proof:** L Q = d² (a + b x + d x³) holds for every u ≠ 0 with u³ = z, over any field of characteristic 0, so the factor in front of the integral has the derivative 0.
- Part 18: **The proofs** are those of the printed rules without the step that takes the scale out of the power.
- Part 19: **The proofs** are those of the printed rules without the step that takes the constant out of the power.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
