# MWMC: Lexicographic Minimum-Weight Minimum-Cardinality Length-Bounded Cuts

Code and separation instances for the paper "Lexicographic Minimum-Weight Minimum-Cardinality Length-Bounded Cuts: Applications in Network Optimization" (W. Wang, Y. Adulyasak, O. Arslan, J.-F. Cordeau, B. Wang; under review at *Computers & Operations Research*).

## Contents

| Archive | Content | Paper |
|---|---|---|
| `MWMC-LBC_1500.zip` | The 1,500 lb-cut separation instances and the Java code of the MWMC-LBC methods ([MW-LBC], [MWMC-LEX], [MWMC-LEX1], [MWMC-ε], [MWMC-Heuristic], ε-MIN, SPBA, SPBA-0.01 + cut-min) | Section 6.1 |
| `RSLP.zip` | Java code of the RSLP branch-and-cut algorithm (ALG2) and Slurm scripts | Section 6.2 |
| `NDSR.zip` | Java code of the path-based NDSR formulation with pre-generated lb-cuts and Slurm scripts | Section 6.3 |

Each archive contains a README with the input format, the command-line arguments, and the output format.

## Requirements

- Java 17 or later
- Gurobi 12.0 with its Java API (`gurobi.jar`) and a valid licence
- JGraphT (`jgrapht-core` and its dependencies) for `MWMC-LBC_1500` and `NDSR`

## Data that are not included

The road networks of the RSLP experiments (BE581, CA339, QC405, US420) and the NDSR benchmark instances of Balakrishnan et al. (2017) are taken from the sources cited in Sections 6.2 and 6.3 of the paper and are not redistributed here. The READMEs of `RSLP.zip` and `NDSR.zip` describe the input format expected by the code.

## Licence

The code is released under the MIT License (see `LICENSE`). The lb-cut instances are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0).

## Citation

If you use the code or the instances, please cite the paper above. The full reference will be added after publication.
