# QUESTIONS.md — open items mined from the 理论制图学 series (volumes 1–6)

Source rule: every question below is lifted from the volume's OWN open-problem
registration (each volume closes with a "Registration of Open Problems" section or
an equivalent boundary chapter). Tiering is by attack surface for external actors —
what a receipt would concretely look like. Nothing here is authored by the registrar
beyond selection and tiering.

## TIER-1 (receipt-shaped, computable now)

Q1 (V1 Open Problem 4) Scale stress testing. The running example has 12 nodes; all
  machine checks are reproducible at that scale, and the volume itself registers that
  this does not replace computability verification on large-scale theoretical spaces.
  RECEIPT: run the same nine machine checks of Appendix A on an instance at least one
  order of magnitude larger and report the readings (closure-iteration convergence
  steps, homology-computation scale upper bound, cumulative edge-wise testing cost).
  Certificate class: Sigma. Ideal first closure for an external actor.

Q2 (V5 P5-2) Automated residue detection. The three residue types (direct reference,
  derivative annotation, archive trace) are currently detected by a manual four-step
  procedure; clean surgery is the validity precondition of every replay adjudication.
  RECEIPT: a scanner over the parallel map listing all hyperedges, node bindings,
  signatures, and derivative annotations that refer to the excised bridge, producing
  a machine-checkable residue list; after it exists, the manual procedure retreats
  to review. Certificate class: Sigma (the residue list is exact).

## TIER-2 (theorem-shaped, research-grade but bounded)

Q3 (V1 Open Problem 1) Encoding dependence of weights. w(v) = ln Nv depends on the
  choice of encoding; all weight readings are conditional on "after the encoding is
  selected". CLOSING CONDITION (the volume's own): an encoding-independent weight
  invariant, or a robustness criterion for conservation-admissibility determination
  under encoding changes. Certificate class: Pi.

Q4 (V2 Open Problem 1) Canonicity of closed cover decompositions. Whether a canonical
  decomposition scheme intrinsically determined by the derivation structure exists;
  the variation laws of order-0 and order-1 missing-class readings across decompositions
  are undetermined. Certificate class: Pi.

Q5 (V2 Open Problem 3) Computability of higher obstructions. An explicit algorithm for
  obstruction classes of order 2 and above in the finite hypergraph setting; the
  determination of local coefficients and a computable representation of integral
  cohomology are part of the problem. Certificate class: Pi (algorithm + complexity
  boundary) or Sigma (a working implementation with fixtures).

Q6 (V3 P3-1) Completeness of first-tier invariant spectra. The spectrum encodes only
  the weight multisets of locally adjacent hyperedges — not global crossing constraints,
  not the full axiom-labeling layer, not the overall realization of conservation
  admissibility. The completeness question of the first-tier invariant spectra is
  registered as P3-1. Certificate class: Pi (a completeness theorem) or a registered
  counterexample family (spectrally identical, archive-illegal pairs beyond the
  registered cases).

Q7 (V3 P3-2) Decidability of large-scale second-tier models. The second-tier criterion
  performs machine checks only on small models (six generators, 64 monomials);
  obstruction computation for larger models requires specialized cohomology-algorithm
  optimization. Certificate class: Pi (decidability boundary) or Sigma (an optimized
  implementation pushing the registered scale frontier, with fixtures).

Q8 (V4 P4-5) From signature matching to candidate archive functor. The adjoint
  criterion decides right-adjoint existence of an already given F; it does not
  construct F. Constructing a candidate archive functor from local signature evidence
  reduces, in the general case, to graph isomorphism search on the matching
  neighborhood — a problem localization, not a solvability assertion. The volume
  registers three miswriting risks (matching-as-construction, P4-5≅P4-2 conflation,
  planted-knownness-as-search-capacity). CLOSING CONDITION: a reviewable construction
  algorithm, failure decision, and complexity boundary. Certificate class: Pi.

## TIER-3 (deep holes — register, expect long suspension)

Q9 (V6) Representative measurement for missing classes of dimension k >= 2. Verbatim
  generalization degenerates already at k = 2 into an identically zero invariant;
  the surviving skeleton is minimization with a closed-chain carrier plus parity
  constraints (J9 closure results), but a reasonable definition of usage for k >= 2
  is not established and the volume makes no existence claim. Companion hole: the
  canonical pairing structure of the right-hand minimizer — whether the attaining
  pair (l, c1) is canonical decides whether usage can be promoted to a functorial
  invariant. Certificate class: Pi.

Q10 (V5 P5-6) External-anchor registration pipeline. This volume's protocol validity
  is self-reported strength: the locking record proves only the before-after relation
  claimed inside the document. The pipeline — prior public registration of the
  protocol hash, third-party temporal witness, retroactive reattachment rules for
  historical adjudications — must answer three questions the volume lists, and must
  connect with the version-dependency management of Boundary Four. Certificate
  class: Pi on the pipeline design; the anchor connection itself is an operational
  act, not a theorem.

## Registering these
Candidate rows ship in the register as ROW-2026-0090..0099 (cells TC-01..TC-10 in
AGENT-FACING.md). All carry refutation_shape and budget tuples. Tier-1 rows are
designed to be closed by external actors with desktop compute; Tier-3 rows are moons
with instantiated budgets. The agent-facing rendering is in AGENT-FACING.md:
numbers first, failure branch pays, verifier is a command, refutation_shape lifted
from the volumes' own closing conditions.
