# TiO₂ Polymorph Transformation Data

This dataset contains transformation barriers and pathways between TiO2 polymorphs,
computed using the Crystal Normal Form (CNF) algorithm with GrACE MLIP.

## Contents

### structures/
Crystal structures for 8 TiO₂ polymorphs in CIF format:
- `experimental/`: Anatase (mp-390), Brookite (mp-1840), Rutile (mp-2657)
- `theoretical/`: 5 computationally predicted or not naturally ubiquitous polymorphs
- `manifest.json`: Metadata including space groups and energies above hull

### barriers/
- `pairs.json`: Definition of polymorph pairs studied
- `best_paths.json`: Transformation barriers and CNF pathways for 23 connected pairs
  - `barrier_mev`: Barrier height in meV/atom
  - `energies`: Energy profile along the path (eV, total cell)
  - `coords`: CNF integer coordinates for each step
  - `elements`: Element symbols for each atom in the supercell
  - `xi`: Lattice discretization parameter
  - `delta`: Motif discretization parameter

### mlip_training/
- `dft_training_data.json`: DFT (PBE-GGA) single-point calculations
  used for fine-tuning the GrACE MLIP. Includes energies, forces, and stresses.

## Reconstructing Atomic Structures

The CNF coordinates in `best_paths.json` can be converted to atomic structures
using the Crystal Normal Form library. Each path entry contains the `elements`,
`xi`, and `delta` parameters needed for reconstruction.