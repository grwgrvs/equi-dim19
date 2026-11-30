# Equiangular lines in dimension 19 and even lattices

Magma companion code for the paper by Gary Greaves, Huu An Phan, and Haoran Zhu. The verifier contains the catalogue of 1,704 candidate characteristic polynomials for a Seidel matrix of 73 equiangular lines in dimension 19 and checks the computational exclusions used in the proof.

## Verify the catalogue and exclusions

Install [Magma](https://magma.maths.usyd.edu.au/magma/) and make sure the `magma` command is on your PATH. The code was tested with Magma V2.28-6. The catalogue and certificate data are embedded in `verify_dimension19.magma`.

```sh
git clone https://github.com/grwgrvs/equi-dim19.git
cd equi-dim19
magma -b verify_dimension19.magma
```

The default run checks the embedded catalogue and every exclusion group. It ends with `Verification completed: all` and the Magma CPU time. Run the enumeration separately to verify that the catalogue contains every candidate.

## Regenerate the candidate catalogue

Run the independent enumeration to check completeness of the embedded catalogue. The verifier searches all 363 exact multiplicity triples and compares the resulting set with the catalogue.

```sh
magma -b section:=enumeration verify_dimension19.magma
```

On success, this prints `Independently enumerated exactly the 1704 candidates.` To verify a smaller range, specify the first and last families, indexed from 1 and inclusive.

```sh
magma -b section:=enumeration firstfamily:=1 lastfamily:=3 verify_dimension19.magma
```

For a parallel replay, partition the indices 1 through 363 into disjoint ranges and run one Magma process per range. Each process checks its regenerated candidates against the corresponding catalogue entries.

## Verify a specific group

Pass a section name before the filename. For example, run `magma -b section:=lattice verify_dimension19.magma`.

| Section | Computation verified |
| --- | --- |
| `catalogue` | Reconstructs all 1,704 catalogue entries and checks their real-rootedness, coefficient conditions, ordering, and coverage by the exclusion groups. |
| `interlacing` | Checks the 971 direct, 563 simple-eigenvalue, and 19 integral-multiplicity exclusions. |
| `cofactors` | Checks the 88 unsigned-row, 21 signed-row, and nine third-coordinate exclusions. |
| `rank` | Checks the cofactor tables for `p_771`, the three remaining cofactors with `δ = 0`, and the rank-bound arithmetic. |
| `euler` | Checks the polynomial and matrix identities for the paper’s `p_73` and `p_74`. |
| `lattice` | Checks determinant and signature calculations and the principal-submatrix certificates for the 30 lattice cases, including the two forced signings for `p_112` in Table 13. |

For some signed-row and third-coordinate exclusions, the verifier checks stored exact certificates against regenerated columns of the systems described in the paper.

## Verify a specific candidate

Use the candidate number from the paper. Both the script and the paper number the candidates from 0 to 1703 in lexicographic order of their coefficient labels. For example, this command runs the cofactor check for `p_1701`.

```sh
magma -b section:=cofactors candidate:=1701 verify_dimension19.magma
```

The `candidate` option is available for the 118 cofactor exclusions. For the other exclusions, run the corresponding section from the table above.
