# Internal energy and force test set

[Download the extended XYZ archive](internal-test-set-xyz.tar.gz) for Fig. 2c,d.
It contains 49,138 held-out configurations with reference electronic energies
and atomic forces evaluated at the ωB97M-V/def2-TZVP level. Each XYZ file
contains one configuration and retains the basename of its ORCA output.

| Directory in the archive | Configurations |
| --- | ---: |
| `internal-test-set-xyz/DORTS/` | 18,451 |
| `internal-test-set-xyz/RGD1/` | 22,799 |
| `internal-test-set-xyz/T1x/` (Transition1x) | 7,888 |

Extract the archive with `tar -xzf internal-test-set-xyz.tar.gz`.
The second line of each file records the total electronic energy in eV
(`energy`), configuration ID (`mol_name`), and nonperiodic boundary conditions.
Each atom row gives the element, Cartesian coordinates in Å, and Cartesian
force components in eV/Å. Forces are the negative energy gradients.

SHA-256 of the compressed archive:

```text
a2c1c46a5b25cf40ebdb686ddb6ffab521a377d8b06f4312644c7e15545034d4
```
