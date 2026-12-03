# Equiangular lines in dimension 19 and the lattice of a Seidel matrix

Gary Greaves, Huu An Phan, and Haoran Zhu

The paper’s computational supplement is [`verify_dimension19.magma`](verify_dimension19.magma).
The file runs on its own in Magma and contains the verifier, candidate catalogue, and certificate data.
It was tested with Magma V2.28-6.

## Replay the exclusions

From the directory containing the Magma file, run

```sh
magma -b verify_dimension19.magma
```

This checks the embedded catalogue, replays the exclusions, and verifies that each of the 1,704 candidates is assigned to exactly one stage.
A successful run ends with `Verification completed: all` followed by timings.

## Regenerate the catalogue

```sh
magma -b section:=theorem24 verify_dimension19.magma
```

This enumerates the candidates across all 363 multiplicity families and checks exact equality with the embedded catalogue.
Use `firstfamily` and `lastfamily` to run an inclusive range of families, numbered from 1 to 363.

```sh
magma -b section:=theorem24 firstfamily:=357 lastfamily:=363 verify_dimension19.magma
```

## Check a numbered result

```sh
magma -b section:=lemma312 verify_dimension19.magma
```

| Result | Value of `section` | Computation verified |
| --- | --- | --- |
| Theorem 1.1 | `theorem11` | The default exclusion replay |
| Theorem 2.4 | `theorem24` | Catalogue regeneration |
| Lemma 2.5 | `lemma25` | Polynomial and matrix identities for the two Euler exclusions |
| Lemma 3.7 | `lemma37` | 347 direct interlacing exclusions |
| Lemma 3.10, Corollary 3.11, and Lemma 3.12 | `lemma310`, `corollary311`, or `lemma312` | 647 exclusions by the eigenspace support bounds |
| Lemma 3.18 | `lemma318` | 558 exclusions by the compatible-subset tests |
| Lemma 3.20 | `lemma320` | 19 further multiplicity exclusions, including three integer-gap arguments |
| Proposition 4.1 | `proposition41` | 61 cofactor-stage exclusions |
| Lemma 4.5 | `lemma45` | Cofactor certificates for 71 compatible subsets |
| Lemma 4.6 | `lemma46` | Polynomial data for the cofactor inequality for `p_1602` |
| Proposition 5.1 | `proposition51` | The 70 lattice-stage exclusions |
| Proposition 5.5 and Lemma 5.7 | `proposition55` or `lemma57` | Determinant and signature calculations for 69 candidates, giving 61 exclusions |
| Lemma 5.15 | `lemma515` | The combined lattice and cofactor exclusion for `p_1299` |

Use a zero-based candidate index to check a single cofactor case.

```sh
magma -b section:=proposition41 candidate:=1701 verify_dimension19.magma
magma -b section:=lemma515 candidate:=1299 verify_dimension19.magma
```

## Certificates and exported data

The appendix lists the direct and compatible-subset infeasibility certificates, the integer-gap bounds, the cofactor certificates, and the eight single-row certificates for `p_1299`.
The verifier reconstructs the decks and the relevant coefficient equations to check the printed vectors in exact arithmetic.
The paper identifies each vector by its candidate and, where applicable, its compatible subset or deck index.

Export the candidate assignments and the cofactor supports with

```sh
magma -b section:=manifest verify_dimension19.magma > candidate_manifest.csv
magma -b section:=cofactor_supports verify_dimension19.magma > cofactor_supports.csv
```
