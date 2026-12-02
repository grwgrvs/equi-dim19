# Equiangular lines in dimension 19 and the lattice of a Seidel matrix

Computational supplement for the paper by Gary Greaves, Huu An Phan, and Haoran Zhu.
The Magma verifier checks the computations used to rule out all 1,704 candidate Seidel characteristic polynomials for a system of 73 equiangular lines in dimension 19.

## Release and verification

The revision archive `equi-dim19-referee-revision-v2.zip` and its accompanying SHA-256 checksum preserve the current referee supplement.
The archive contains the manuscript source, the complete Magma program with its embedded certificate data, the candidate and cofactor-support manifests, the independent SageMath catalogue code, and replay logs.
The archive `equi-dim19-referee-revision-v1.zip` preserves the earlier release and its original instructions.
From the extracted directory, verify the files and run the default checks.

```sh
shasum -a 256 -c SHA256SUMS
magma -b verify_dimension19.magma
```

The default run prints the Magma version, checks the catalogue entries and computational exclusions, and asserts that the exclusion classes partition the 1,704 indices.
The final accounting lists each proof stage with its excluded and remaining counts.
On success, the last line begins with `Verification completed: all` and reports elapsed and CPU time.
The original measured run with Magma V2.28-6 took 261.0 seconds elapsed and 253.4 CPU seconds, with 42.3 MiB peak resident memory.
See `logs/verification-v1.log` for that transcript and `logs/verification.log` for the current revision’s replay.

The manuscript supplies the theoretical arguments behind the checks.
The default run verifies stored certificates and recomputes the feasibility decisions in the simple-eigenvalue and multiplicity stages.
The separate enumeration mode establishes catalogue completeness. [Magma](https://magma.maths.usyd.edu.au/magma/)

## Regenerate the candidate catalogue

```sh
magma -b section:=theorem21 verify_dimension19.magma
```

This runs the specialization of Greaves and Syatriadi’s Algorithm 6 with order 73, prescribed factor `(x + 5)^54`, and congruence depth 73.
The exact multiplicities of `t + 1`, `t`, and `t^2 + t - 1` partition the search, and the moment and product inequalities leave 363 families.
For each family, the recursion starts with the prescribed leading coefficients and computes the admissible constant interval for each successive derivative from its critical values using Lemma 2.5 of Greaves and Syatriadi.
Magma isolates the critical points in rational intervals, encloses the critical values with a derivative bound, and rounds the outer bounds outwards.
Whenever the bounds leave an integer choice undecided, it checks real-rootedness by counting the real zeros of the square-free part.
As coefficients become determined, it checks the applicable congruences on the shifted polynomial, then checks all congruences through index 73 at every completed branch.
The last checks enforce the exact multiplicities, real-rootedness, and equality of the regenerated set with the stored catalogue. [Greaves and Syatriadi](https://arxiv.org/abs/2504.09241)

A successful full run prints `Independently enumerated exactly the 1704 candidates.`
The range options take inclusive family indices starting at 1.

```sh
magma -b section:=theorem21 firstfamily:=357 lastfamily:=363 verify_dimension19.magma
```

This example prints `Verified multiplicity families 357 through 363 (8 candidates).`
For parallel replay, cover the indices 1 through 363 with disjoint ranges and run one Magma process per range.
Each process asserts exact equality between its regenerated set and the corresponding part of the catalogue.
The original five-process catalogue run took 1,172.3 seconds of elapsed time.
The clean replay transcript in `logs/magma-enumeration.log` gives its own elapsed time, CPU time, and maximum individual process peak resident memory.

### Independent SageMath regeneration

```sh
sage -python sage-catalogue/verify_catalogue.py --manifest candidate_manifest.csv
```

The independent catalogue implementation was run with SageMath 10.7.
It uses algebraic real numbers for the critical values and determines the integer endpoints exactly.
It regenerated all 363 families and matched the Magma catalogue of 1,704 ordered coefficient labels.
The full command prints `All 1704 ordered coefficient labels match the Magma manifest.` and, after regeneration, `Regenerated exactly the 1704 candidates.`
Use `--first-family` and `--last-family` to replay an inclusive range, or `--section catalogue` to check the stored labels and coefficient conditions.
See `logs/sage-enumeration.log` for the full SageMath replay summary.
Magma verifies the exclusions in the revised manuscript.

## Verify a numbered result

Set `section` to the identifier for the numbered result.

```sh
magma -b section:=corollary25 verify_dimension19.magma
```

| Result | Section identifier | Computation verified |
| --- | --- | --- |
| Theorem 1.1 | `theorem11` | Runs the default verification of the supplied catalogue and all exclusion stages. |
| Theorem 2.1 | `theorem21` | Regenerates the 1,704 candidates and checks equality with the catalogue. |
| Lemma 2.2 | `lemma22` | Checks the polynomial and matrix identities for `p_73` and `p_74`. |
| Lemma 2.4 | `lemma24` | Runs the eigenspace support checks used in Corollary 2.5. |
| Corollary 2.5 | `corollary25` | Checks the 647 exclusions in Table A.1, with 623 from the first support bound and a further 24 from the second. |
| Lemma 2.6 | `lemma26` | Checks the 347 direct interlacing exclusions in Table A.2. |
| Lemma 2.8 | `lemma28` | Checks the 558 simple-eigenvalue exclusions in Table A.3. |
| Lemma 2.9 | `lemma29` | Checks the 19 further multiplicity exclusions in Table 2. |
| Lemma 2.10 | `lemma210` | Checks the computed inputs for the `p_1602` projection argument. |
| Lemma 2.11 | `lemma211` | Checks the 61 cofactor-stage exclusions in Table A.4, including the inputs for the `p_1602` projection argument. |
| Proposition 3.3 | `proposition33` | Checks the determinant and signature calculations for 69 candidates and the 61 exclusions they give. |
| Proposition 3.5 | `proposition35` | Checks the computations for the final nine exclusions, including the combined lattice and cofactor exclusion of `p_1299`. |

The counts follow the manuscript’s assignment of candidates to proof groups.
The retained-subset test already excludes 16 of the 19 further multiplicity cases.
The verifier reports the reason for each of those 16 exclusions and checks the adjacent-integer slices in the other three.
To check one of the 61 cofactor exclusions, supply its zero-based candidate index.

```sh
magma -b section:=lemma211 candidate:=1701 verify_dimension19.magma
```

To replay the combined lattice and cofactor exclusion of `p_1299` individually, run

```sh
magma -b section:=proposition35 candidate:=1299 verify_dimension19.magma
```

### Section aliases

The printed result names are also accepted as quoted arguments, such as `'section:=Corollary 2.5'`.
The short names `enumeration`, `euler`, `eigenspace`, and `multiplicities` invoke the checks for Theorem 2.1, Lemma 2.2, Corollary 2.5, and Lemma 2.9, respectively.
The `catalogue` mode checks the supplied entries, coefficient conditions, ordering, and exclusion partition.
The `interlacing` mode runs the eigenspace and three interlacing checks together.
The `cofactors` mode checks all 62 candidates in Table A.4, including `p_1299`, and accepts a single `candidate` index.
The `lattice` mode checks the determinant and signature table and the subsequent eight angle cases.

## Manifests and certificate indexing

The rows of `candidate_manifest.csv` give the candidate index, coefficient label, primary exclusion stage, manuscript table labels and proof number, certificate locator, and determinant data where applicable.
Candidate indices start at zero and follow lexicographic order of the coefficient labels.
The support export records the zero-based deck indices and the positions of the associated entries in the Magma certificate table.
It uses semicolons to separate indices within a list.
Use the manifests, verifier, and manuscript from the same revision for the following comparisons.
To regenerate the manifests and check the candidate data against the manuscript, run

```sh
magma -b section:=manifest verify_dimension19.magma > regenerated_candidates.csv
cmp candidate_manifest.csv regenerated_candidates.csv
magma -b section:=cofactor_supports verify_dimension19.magma > regenerated_supports.csv
cmp cofactor_supports.csv regenerated_supports.csv
python3 check_manifest.py candidate_manifest.csv equiangular-lines-dimension-19.tex --cofactor-supports cofactor_supports.csv
```

The verifier reconstructs the decks and equations in the shifted variable from the catalogue.
It isolates real roots in rational intervals, uses greatest common divisors and interval refinement to decide the interlacing signs, and rounds coefficient bounds outwards.
For cone membership, floating-point linear programming can propose witnesses.
A primal witness must satisfy the reconstructed equations with nonnegative rational entries, and a Farkas witness must satisfy the dual inequalities exactly.
When the proposed witnesses do not verify, the rational Phase I simplex algorithm decides the system.

- `D19DirectDirections` stores the Appendix B coefficient weights in increasing degree, starting with the constant coefficient.
- `D19Supports` reconstructs the retained subsets and runs the exact arithmetic and cone tests used for the simple-eigenvalue exclusions.
  `D19AdjacentSlices` identifies the three cases in which the verifier checks both adjacent integer slices and the half-integer slice between them.
- `D19MomentCertificates` stores tuples of the form `<candidate, support ordinal, stage, deck index, weights>`.
  Deck indices start at zero in lexicographic order of the coefficient sequences read from highest to lowest degree.
  The support ordinal starts at one in lexicographic order of the sorted deck-index lists.
  The `certificate_entries` column of `cofactor_supports.csv` gives one-based positions in `D19MomentCertificates`.
  A nonnegative deck index identifies the row type to exclude.
  The index `-1` specifies a final test of the shifted multiplicity equation on the surviving deck types.
- For a row of type `a`, the count variables are indexed by pairs `(b, G)`, where `b` is a surviving deck type and `G` is an admissible cofactor for `a` and `b`.
  The verifier constructs the columns by increasing `b` and sorts the cofactor feature vectors lexicographically within each `b`.
  It keeps a single copy of each repeated column within a deck type because the certificate inequality is checked on each column separately.
  A final multiplicity equation has one count variable and one column for each surviving `b`, also in increasing order.
- For each row certificate, the coordinates begin with the coefficients of the shifted deck polynomial in increasing degree, omitting the two degrees immediately below the leading term.
  Stages 1 and 2 append the cofactor values at the increasing repeated integral roots and then their squares, with `-10` omitted at stage 1.
  Stages 4–6 use coefficient vectors in increasing degree and append, in order, the cofactor, the weighted cofactor terms for the indicated stage, and the square of the cofactor.
  Stage 4 uses the two unweighted identities, stage 5 adds the weighted term for `r = 2`, and stage 6 adds the term for `r = 3`.
  Each stored functional is checked for nonnegativity on the regenerated columns and strict negativity on the right-hand side.
- The support export shows all 30 retained deck indices for `p_1299`, the 24 that reach the row certificates after `D19P1299LatticeSupport`, and the positions of the eight row certificates and final multiplicity certificate.
- `D19VerifyLattice` stores the final lattice functionals with their residue classes and certificate margins.
  `D19LatticeFunctional` applies these weights to the leading coefficient and then the coefficients below the two prescribed subleading coefficients, in descending degree.
  The verifier checks the inequalities or the specified congruence against every deck type in the corresponding retained subset and against the shifted multiplicity target.

## Additional checks

Use `section:=rank` to run a separate rank obstruction for `p_771`.
The `candidate` option in cofactor mode also supports additional certificates for 53 candidates treated in the lattice section.
For example, use `section:=cofactors candidate:=232`.
