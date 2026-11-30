# Equiangular lines in dimension 19 and even lattices

Magma companion code for the paper by Gary Greaves, Huu An Phan, and Haoran Zhu. The verifier contains the catalogue of 1,704 candidate characteristic polynomials for a Seidel matrix of 73 equiangular lines in dimension 19 and checks the computational exclusions used in the proof.

## Verify the catalogue and exclusions

Install [Magma](https://magma.maths.usyd.edu.au/magma/) and make sure the `magma` command is on your PATH. The code was tested with Magma V2.28-6. The catalogue and certificate data are embedded in `verify_dimension19.magma`.

```sh
git clone https://github.com/grwgrvs/equi-dim19.git
cd equi-dim19
magma -b verify_dimension19.magma
```

The default run checks the embedded catalogue and every exclusion group. It ends with `Verification completed: all` and the Magma CPU time.

## Regenerate the candidate catalogue

Run the independent enumeration to check completeness of the embedded catalogue. The verifier searches all 363 exact multiplicity triples and compares the resulting set with the catalogue.

```sh
magma -b section:=enumeration verify_dimension19.magma
```

On success, this prints `Independently enumerated exactly 1704 candidates.` To verify a smaller range, specify the first and last families, indexed from 1 and inclusive.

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
| `rank58` | Checks the cofactor tables and rank-bound arithmetic for the paper’s `p_771`. |
| `euler` | Checks the polynomial and matrix identities for the paper’s `p_73` and `p_74`. |
| `lattice` | Checks the determinant, signature, and principal-submatrix certificate calculations for the 30 lattice cases. |

## Look up a candidate

The script and the paper enumerate the same coefficient labels in different orders. The paper sorts the labels lexicographically. The script uses the row order of `D19CandidateLabels`. Both index candidates from zero.

For example, the paper’s `p_1701` has coefficient label `[12,4,0 | -5]` and index 5 in the script. To run only its cofactor check, use the script index.

```sh
magma -b section:=cofactors candidate:=5 verify_dimension19.magma
```

To look up another candidate with Python 3, replace `1701` with its index in the paper and run this from the repository directory.

```sh
python3 - 1701 <<'PY'
from ast import literal_eval
from pathlib import Path
import sys

source = Path("verify_dimension19.magma").read_text(encoding="utf-8")
labels = literal_eval(source.split("D19CandidateLabels :=", 1)[1].split(";", 1)[0].strip())
paper_index = int(sys.argv[1])
if not 0 <= paper_index < len(labels):
    raise SystemExit(f"Paper index must be between 0 and {len(labels) - 1}.")
label = sorted(labels)[paper_index]
print(f"Script index {labels.index(label)}")
print(f"Coefficient label {label}")
PY
```

The `candidate` option is available for the 118 cofactor exclusions. For the other exclusions, run the corresponding section from the table above.
