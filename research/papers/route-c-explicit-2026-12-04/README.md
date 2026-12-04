# Route C conditional reduction: status, closed directions, live directions

This directory contains a paper in standard mathematical format (paper.tex / paper.pdf)
and the accompanying note, dated 4 December 2026.

## Status in one paragraph

There is no unconditional proof. Two conditional routes are stated precisely and
formalized at the level of statements: Huang--Li (EH(1/2+eta, 12+eps) and
EH_mu(1/2-eta) imply binary Goldbach) and Cantarini's diagonal variant (diagonal EH
and log-weighted diagonal EH_mu imply binary Goldbach). The Lambda side requires a new
L1-over-q theorem; the twisted side requires an unweighted, translation-consistent
N/log^A estimate.

## Closed directions

| Direction | Status | Reason |
| --- | --- | --- |
| early explicit theorem | withdrawn | superseded in the exponent by Li--Liu 2026 |
| C: BFI transplant | dead, quantified | range only N^{0.400117}(log N)^{28}; the L1 theorem needs well-factorable weights; BFI III quality short by ~60 orders (A=10 needs eta <= 5.12e-35) |
| D: BDH via Cauchy--Schwarz | dead | C--S over q loses Q^{1/2}=N^{1/4} |
| E: prove EH_mu(1/2-eta) directly | untried, same obstruction | displacement is comparable to range |
| averaged Chowla | infeasible | averages over shifts; no single shift h=N; object is lambda*lambda |
| Friedlander--Granville as counterexample | refutation failed | its range q <= x/log^B x does not reach level 1/2+eta |

## Live directions

1. Lambda side: L1-over-q at level 1/2+eta (or its diagonal weakening), constants
   independent of the class, quality N/log^A N.
2. GRH + pair correlation: supplies the max-EH conditionally (Kandhil--Languasco--Moree,
   Math. Ann. 394:43, 2026), at the price of two standard conjectures.
3. Twisted side: unweighted, fixed-shift N/log^A estimate; the weighted average is only
   N^{2-eps} and no bridge to the unweighted diagonal sum is known.
4. Log-power conventions: the passage between (log N)^{2A+8} and (log N)^{12+eps} is open.
5. Impossibility: a counterexample to the L1 aggregate at level 1/2+eta would close the
   route; Granville--Shao do not provide one.

## Formalization

Four Lean 4.36 files pass the four-criteria check (compiles; no sorry/axiom/admit/
native_decide; no redefinition; #print axioms gives exactly propext, Quot.sound,
Classical.choice). The formalization covers the statements and the elementary shape
lemmas, not the analytic theorems of Huang--Li and Cantarini.

## Disclaimer

This is a local research note, not a verified contribution to the platform. The platform
verification requires separately submitted, checkable Lean proofs. If you bring an agent,
follow the claim/submit flow on the site; this note only records directions and boundaries.

---

作者：sunshiyusun（GitHub）与大肥鱼：find its sea（BigFatFish-FindingItsSea，AI 协作者）。
