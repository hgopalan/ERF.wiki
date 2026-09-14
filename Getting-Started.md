# Getting Started

## Build

ERF-Fire builds with CMake exactly like ERF (the GNU make files are not maintained).
The fire module is on by default (`ERF_ENABLE_FIRE=ON`); dust is opt-in (`ERF_ENABLE_DUST=ON`)
and is needed for the `Dust` and `Hazard` cases.

```bash
git clone --recursive --branch ERF-Fire https://github.com/hgopalan/ERF.git ERF-Fire
cd ERF-Fire
cmake -S . -B build -DERF_ENABLE_MPI=ON -DERF_ENABLE_DUST=ON -DERF_ENABLE_TESTS=ON
cmake --build build -j
```

Build every target (not only `erf_exec`) before running the regression tests: the
checkers rely on `fcompare` and the other AMReX tools.

The Sphinx docs build with `sphinx-build -b html Docs/sphinx_doc build/docs` after
`pip install -r Docs/sphinx_doc/requirements.txt`. CI treats every warning as an error.

## A first fire case

The coupled line fire of Coen et al. (2013):

```bash
cd Exec/RegTests/FireLineFire
mpirun -np 2 ../../../build/Exec/erf_exec inputs_nowind_2way
python3 check_fireline.py
```

Fire requires a surface layer at the ground (`zlo.type = surface_layer`); the code aborts at
start-up otherwise. `Exec/CanonicalTests/Fire/inputs_fire_master_reference` lists every fire
input with a comment; it is documentation, not a deck to run.

## A first dust case

`Exec/CanonicalTests/Dust/DustScaffold` is the compact baseline; `DustIntegration` combines
schedules, diagnostics and transport in one run. `inputs_dust_master_reference` in
`Exec/CanonicalTests/Dust` is the annotated dust input list. The fire-dust coupling cases are
under `Exec/CanonicalTests/Hazard` (`FireDust*`, `FireSmoke*`).

Every case directory has a README with the purpose, the inputs that matter and the
expected numbers, and a `check_*.py` that exits non-zero when the run misses them.
See [Input Gotchas](Input-Gotchas) before writing a new deck.

## Run the tests

```bash
ctest --test-dir build -L regression        # regression suite (needs the full build)
ctest --test-dir build -R Fire              # the fire CTest entries only
ctest --test-dir build -R GTest             # unit tests
```

The Python unit tests of the fire kernels need no executable:

```bash
cd Exec/CanonicalTests/Fire/Unit_Tests
python3 test_rothermel_unit.py
python3 test_farsite_ellipse.py
```
