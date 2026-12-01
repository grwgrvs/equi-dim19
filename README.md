# Equiangular lines in dimension 19 and the lattice of a Seidel matrix

Magma companion code for the paper by Gary Greaves, Huu An Phan, and Haoran Zhu. The verifier checks the computations used to rule out all 1,704 candidate Seidel characteristic polynomials for a system of 73 equiangular lines in dimension 19.

## Verify the catalogue and exclusions

Install Magma and make sure the `magma` command is on your PATH. The code was tested with Magma V2.28-6. The verifier is a single file with the catalogue and certificate data embedded. [Magma](https://magma.maths.usyd.edu.au/magma/)

```sh
git clone https://github.com/grwgrvs/equi-dim19.git
cd equi-dim19
magma -b verify_dimension19.magma
```

The default run checks the embedded catalogue and the computations for all exclusion groups. The manuscript supplies the theoretical arguments underlying the checks. On success, Magma prints `Verification completed: all` followed by its CPU time. Use the separate enumeration mode below to regenerate the catalogue.

The verifier checks the certificates using exact arithmetic. For the deck enumeration, it uses Magma's `IsolateRoots` to enclose the roots and certifies the interlacing signs using polynomial greatest common divisors and rational interval arithmetic.

## Regenerate the candidate catalogue

The independent enumeration searches all 363 exact multiplicity triples and compares the resulting set with the embedded catalogue.

```sh
magma -b section:=enumeration verify_dimension19.magma
```

On success, this prints `Independently enumerated exactly the 1704 candidates.` To verify a smaller range, specify the first and last families. Family indices start at 1, and both endpoints are included.

```sh
magma -b section:=enumeration firstfamily:=357 lastfamily:=363 verify_dimension19.magma
```

This example checks seven families and prints `Verified multiplicity families 357 through 363 (8 candidates).` For a parallel replay, cover the indices 1 through 363 with disjoint ranges and run one Magma process per range. Each process compares its regenerated candidates with the corresponding catalogue entries.

## Verify a specific group

Pass a section name before the filename. For example, run `magma -b section:=lattice verify_dimension19.magma`.

| Section | Computation verified |
| --- | --- |
| `catalogue` | Checks the 1,704 embedded candidates for real-rootedness, coefficient conditions, ordering, and coverage by the exclusion groups. Checks the residual-degree counts in Table 1. |
| `euler` | Checks the polynomial and matrix identities for `p_73` and `p_74` in Lemma 2.2. |
| `eigenspace` | Checks the 647 exclusions in Table A.1, with 623 from the first bound in Lemma 2.4 and a further 24 from the second. |
| `interlacing` | Runs the eigenspace check, then verifies 335 direct interlacing exclusions in Table A.2, 557 simple-eigenvalue exclusions in Table A.3, and 19 integral-multiplicity exclusions in Table 2. |
| `multiplicities` | Checks the 19 cases in Lemma 2.8, including the adjacent-integer bounds for `p_665`, `p_872`, and `p_1333`. |
| `cofactors` | Checks all 62 candidates in Table A.4, including the counts of retained deck subsets for Lemma 2.10, the data for the projection argument for `p_1602` in Lemma 2.9, and the combined lattice and cofactor exclusion of `p_1299` in Proposition 3.9. |
| `lattice` | Checks the determinant and signature calculations for all 82 candidates in Table 4. These give 74 exclusions in Lemma 3.3. The verifier also checks the angle calculations and certificates for the eight candidates in Propositions 3.4 and 3.6–3.8. |

## Verify a specific candidate

Use the candidate number from the paper. The script and the paper number candidates from 0 to 1703 in lexicographic order of their coefficient labels.

```sh
magma -b section:=cofactors candidate:=1701 verify_dimension19.magma
```

For the combined lattice and cofactor check, use `candidate:=1299` with `section:=cofactors`. For other proof exclusions, run the corresponding section from the table above.

## Additional checks

Use `section:=rank` to run a separate rank obstruction for `p_771`. The `candidate` option in cofactor mode also supports additional certificates for 53 candidates assigned to the lattice stage in the paper. For example, use `section:=cofactors candidate:=232`.
