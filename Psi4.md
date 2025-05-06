## Content
1. [Psi4 Intro](#psi4-intro)
2. [State & TODOs](#state--todos)
3. [Building From Source Code](#building-from-source-code)

## Psi4 Intro
[PSI4](https://psicode.org/) is a C++/Python core that easily interfaces with and is extended by standalone community projects in our growing Software Ecosystem.

## State & TODOs
The PSI4 library needs to be edited so the output file generated from it can be formatted to contain only the data we need as well as including api calls to the FastAPI backend to store simple results (energy, etc.) directly into a column on the database.

Currently trying to make a local build from the forked [source code](https://github.com/UBCC3/psi4/tree/master) running into issues trying to import the python library, no issue using the library directly from the terminal. 

Planned workout for this is to try installing a Psi4 onto a fresh install of a Ubuntu machine and then trying to edit the source code from the installed path.

## Building From Source Code
1. Create and activate conda env: 

`*yaml` files can be found in [`UBCC3/psi4/devtools/conda-envs`](https://github.com/UBCC3/psi4/tree/master/devtools/conda-envs)
```shell
conda env create -n p4dev -f /path/to/os_conda_env.yaml --solver libmamba && conda activate p4dev
```
2. Configure psi4 against activated conda env:
```shell
cmake -S. -Bobjdir_p4dev -GNinja
```
3. Move to build dir and build
```shell
cd objdir_p4dev && cmake --build .
```
4. Prints the paths that should be executed
```shell
stage/bin/psi4 --psiapi
```
5. Run a test
```shell
psi4 ../tests/tu1-h2o-energy/input.dat 
```