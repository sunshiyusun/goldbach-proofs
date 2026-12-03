# Route C progress note (2026-12-04)

Status: conditional only; no unconditional proof.

- Paper (standard format, 8 pages): research/papers/route-c-explicit-2026-12-04/paper.pdf
- Source: research/papers/route-c-explicit-2026-12-04/paper.tex
- Status, closed directions and live directions: research/papers/route-c-explicit-2026-12-04/README.zh.md (Chinese) and README.md (English)

Closed directions (one line each): early explicit theorem superseded by Li--Liu 2026;
BFI transplant dead (range 0.400117, well-factorable weight class, quality short by ~60
orders at A=10); BDH via Cauchy--Schwarz loses Q^{1/2}=N^{1/4}; averaged Chowla does not
localize to a single shift; Friedlander--Granville does not reach level 1/2+eta.

Live directions: an L1-over-q theorem for Lambda at level 1/2+eta (or its diagonal
weakening); an unweighted translation-consistent N/log^A estimate for the twisted side;
the log-power conversion 2A+8 <-> 12+eps; and an impossibility theorem at level 1/2+eta.

Formalization: four Lean 4.36 statement modules pass the four-criteria check (compile, no
sorry/axiom/admit/native_decide, no redefinition, axioms propext/Quot.sound/Classical.choice).
This is a local research note, not a verified platform contribution.
