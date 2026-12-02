# Equiangular lines in dimension 19 and the lattice of a Seidel matrix

Gary Greaves, Huu An Phan, and Haoran Zhu

The paper’s computational supplement is [`verify_dimension19.magma`](verify_dimension19.magma). It contains the verifier, candidate catalogue, and certificate data. The file runs on its own in Magma and was tested with V2.28-6.

## Replay the exclusions

From the directory containing the Magma file, run

```sh
magma -b verify_dimension19.magma
```

This checks the embedded catalogue, replays the exclusion stages, and verifies that each of the 1,704 candidates is assigned to exactly one stage.
A successful run ends with `Verification completed: all` followed by timings.

## Regenerate the catalogue

```sh
magma -b section:=theorem21 verify_dimension19.magma
```

This independently enumerates the candidates across all 363 multiplicity families and checks exact equality with the embedded catalogue. Use `firstfamily` and `lastfamily` to run an inclusive range of families, numbered from 1 to 363.

```sh
magma -b section:=theorem21 firstfamily:=357 lastfamily:=363 verify_dimension19.magma
```

## Check a numbered result

```sh
magma -b section:=corollary25 verify_dimension19.magma
```

| Result | Value of `section` | Computation |
| --- | --- | --- |
| Theorem 1.1 | `theorem11` | Default exclusion replay |
| Theorem 2.1 | `theorem21` | Catalogue regeneration |
| Lemma 2.2 | `lemma22` | Checks for the two Euler extension exclusions |
| Lemma 2.4 | `lemma24` | Eigenspace support bounds used in Corollary 2.5 |
| Corollary 2.5 | `corollary25` | 647 eigenspace exclusions |
| Lemma 2.6 | `lemma26` | 347 direct interlacing exclusions |
| Lemma 2.8 | `lemma28` | 558 exclusions using simple eigenvalues and the multiplicity equation |
| Lemma 2.9 | `lemma29` | 19 further multiplicity exclusions |
| Lemma 2.10 | `lemma210` | Computed inputs for the projection argument for `p_1602` |
| Lemma 2.11 | `lemma211` | 61 cofactor exclusions |
| Proposition 3.3 | `proposition33` | Determinant and signature calculations for 69 candidates |
| Proposition 3.5 | `proposition35` | Computations for the final nine exclusions |

To check the combined lattice and cofactor exclusion for `p_1299`, run

```sh
magma -b section:=proposition35 candidate:=1299 verify_dimension19.magma
```

## Export the verification data

```sh
magma -b section:=manifest verify_dimension19.magma > candidate_manifest.csv
magma -b section:=cofactor_supports verify_dimension19.magma > cofactor_supports.csv
```
