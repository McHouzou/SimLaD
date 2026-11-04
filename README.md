# SimLaD — Simulator for Lattice Damage

SimLaD is a C++ simulator for fracture and damage in 2D beam‑lattices, accompanied by Python scripts for input generation and post‑processing. It supports underconstrained, critical (Maxwell) and overconstrained lattices, includes bending and axial contributions, and uses a FIRE‑based relaxation scheme to resolve quasi‑static fracture events within a user defined tolerance.

## Experimentally validated code-base
Assumptions for how topological changes and micro-fractures are carried out given beam stresses, are based on the following two experimental studies. The simulated mechanics were also experimentally validated for Maxwell lattices:

[De Waal, L., Chouzouris, M., & Dias, M. A. (2025). Cracking down on fracture to functionalize damage. Physical Review Letters, 135(14), 148202.](https://journals.aps.org/prl/abstract/10.1103/s28l-zbpz)

For over-constrained lattices, the topological update rules follow experiments in:

[Lingua, A., Sanner, A., Hild, F., & Kammer, D. S. (2026). Breaking better: How defects activate multiple toughening mechanisms in lattice materials. Theoretical and Applied Fracture Mechanics, 105483.](https://www.sciencedirect.com/science/article/pii/S0167844226000492)


## Highlights
- Beam‑lattice mechanics 
with axial and bending contributions.
- Quasi‑static fracture via strain stepping and event‑driven topology updates.
- Input generators for triangular and kagome lattices.
- Post‑processing utilities for visualization and analysis.

## Repository structure
- src/lattice_fire.cpp — Main C++ simulator (FIRE relaxation + fracture/topology updates).
- analysis/ — Python tools for input generation and analysis.
	- InputCreator_triang.py — Triangular lattice input generator.
	- InputCreator_kagome.py — Kagome lattice input generator (CLI included).
	- read_output.py — Output readers for positions, bonds, and boundaries.
	- Vis_lattice.py — Visualization script for lattice state.

## Build
Build the simulator with a C++ compiler (e.g. clang++, g++), using optimization flags (e.g. -O3 or -O2). Example build command:
clang++ -O3 -march=native -o lf_exec lattice_fire.cpp

## Run
The simulator expects input files in a directory (nodes.inp, bonds.inp, bends.inp, sim.inp). Provide input and output directories using flags:

- -i path/to/input/
- -o path/to/output/

Example:
./lf_exec -i IO/triang/ -o IO/triang/

## Input generators
There is functionality for the creation of uniform, as well as disordered lattices, where noise can be added by random node displacements AND/OR random failure stress distributions, with a different failure stress for each beam. There is further functionality to place pre-cracks and decide the boundary conditions.

Example for generating triangular lattice inputs:
python3 analysis/InputCreator_triang.py <SR> <nmod>

Example for generating kagome lattice inputs:
python3 analysis/InputCreator_kagome.py <x_amp> <noise> --nx 10 --ny 10 --out-dir ../src/IO/kagome --plot

## Output files
The simulator writes:
- pos.txt — node positions per frame.
- bondnew.txt — bond stresses per frame.
- energy.txt — axial and bending energy per frame.
- bforce.txt — boundary forces and current lattice height.

## License
This project is licensed under the MIT License. See the LICENSE file for details.

## Citation
If you use this code or the datasets in your work, please cite the associated publication: [Chouzouris, M., de Waal, L., Sanner, A., Lingua, A., Kammer, D. S., & Dias, M. A. (2026). How geometry tames disorder in lattice fracture. Physical Review Applied, 26(1), 014011.](https://journals.aps.org/prapplied/abstract/10.1103/634w-nkwl)
