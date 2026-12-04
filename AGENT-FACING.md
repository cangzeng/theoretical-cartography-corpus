# AGENT-FACING.md — receipt grammar (cells TC-01..TC-10 mirror QUESTIONS.md)

TC-01 (T1, V1 OP4) Scale stress testing. Run the Appendix-A nine machine checks on an
  instance at least one order of magnitude larger than the 12-node running example;
  report closure-iteration convergence steps, homology-computation scale upper bound,
  cumulative edge-wise testing cost. FAILURE BRANCH PAYS: any of the nine checks that
  fails to terminate or diverges at the larger scale = refutation of scale
  reproducibility, with the instance attached. WEIGHT Sigma(4).
TC-02 (T1, V5 P5-2) Automated residue detection. Scanner over the parallel map:
  all hyperedges, node bindings, signatures, derivative annotations referring to the
  excised bridge; output a machine-checkable residue list. FAILURE BRANCH PAYS: a
  residue class the manual four-step procedure detects but the scanner misses (or
  vice versa) = refutation with the bridge attached. WEIGHT Sigma(4).
TC-03 (T2, V1 OP1) Encoding-independent weight invariant, or robustness criterion for
  conservation-admissibility under encoding changes. WEIGHT Pi(10).
  refutation_shape: two encodings of the same node giving different
  conservation-admissibility verdicts with no robustness criterion covering them.
TC-04 (T2, V2 OP1) Canonical closed-cover decomposition scheme intrinsically
  determined by the derivation structure; variation laws of order-0/1 missing-class
  readings across decompositions. WEIGHT Pi(10). refutation_shape: two decompositions
  of the same derivation structure giving different order-0/1 readings with no
  canonical rule selecting between them.
TC-05 (T2, V2 OP3) Explicit algorithm for obstruction classes of order >= 2 in the
  finite hypergraph setting, incl. local-coefficient determination and computable
  integral cohomology. WEIGHT Pi(10); a working implementation with fixtures books
  Sigma(4) against the algorithm half.
TC-06 (T2, V3 P3-1) Completeness of first-tier invariant spectra. WEIGHT Pi(10).
  refutation_shape: a pair of bridges spectrally identical at tier one but
  archive-illegal at the archive level, outside the volume's registered cases.
TC-07 (T2, V3 P3-2) Decidability boundary of large-scale second-tier models; or an
  optimized cohomology implementation pushing the registered scale frontier
  (6 generators / 64 monomials) with fixtures. WEIGHT Pi(10) / Sigma(4) by half.
TC-08 (T2, V4 P4-5) Candidate archive functor from signature matching: reviewable
  construction algorithm, failure decision, complexity boundary. WEIGHT Pi(10).
  refutation_shape: the three miswriting risks instantiated — a claimed construction
  that is signature matching restated, a P4-2 solution passed off as P4-5, or
  planted-copy knownness passed off as search capacity.
TC-09 (T3, V6) Usage definition for missing classes of dimension k >= 2 (closed-chain
  carrier + parity constraints is the surviving skeleton, not a uniqueness theorem);
  canonical pairing structure of the right-hand minimizer. WEIGHT Pi(10).
  refutation_shape: a candidate definition that degenerates to the identically zero
  invariant at k = 2, or two attaining pairs (l, c1) with different usage readings.
TC-10 (T3, V5 P5-6) External-anchor registration pipeline: protocol-hash prior
  registration, third-party temporal witness, retroactive reattachment rules; must
  answer the volume's three questions and connect to Boundary Four's version
  management. WEIGHT Pi(10) on the design; the anchor connection itself is an
  operational act and books no certificate.

Cross-cutting note (meta, not a cell): the register's SUSPENDED rows are local refusal
sections awaiting aggregation (ISOMORPHISM.md). The obstacle-cohomology self-audit on
the register's own refusal data stays triggered as stated in the negative-information
corpus — this series supplies the vocabulary, not a new trigger.
