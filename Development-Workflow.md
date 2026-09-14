# Development Workflow

## Branches

- `ERF-Fire` is the main branch of this fork. Topic branches come off it and go back through
  pull requests with `--base ERF-Fire`.
- `development` tracks upstream ERF and is merged into `ERF-Fire` periodically
  (`git fetch upstream && git merge upstream/development` on a topic branch, resolve, PR).
  ERF-Fire is never merged back. Fixes to the shared atmospheric core go to upstream first,
  from a branch off `upstream/development`, and reach `ERF-Fire` with the next merge.
- Upstream squash-merges. After an upstream PR of yours lands, rebase dependent branches
  with `git rebase --onto`.
- Work in a git worktree (`git worktree add .worktrees/<branch> -b <branch> ERF-Fire`) with its
  own CMake build directory, so the main checkout stays clean on `ERF-Fire`.

## Conventions for model changes

- New physics is opt-in: a new input key with the previous behaviour as the default.
- Every fire-model change comes with a regression or canonical case comparing old and new,
  and the numbers go in the case README.
- A new capability is its own class with an explicit type test at each call site, asserts or
  aborts on invalid state, and a ghost-cell / fill / NaN audit.
- Reuse the existing selector or enum; never add a parallel input for the same choice.
- Session notes, plans and run outputs are never committed. Keep them under `Notes/`
  (git-ignored) or in this wiki.

## Before pushing

- Build with the Sphinx docs (`-DERF_ENABLE_DOCUMENTATION=ON` or `sphinx-build`) and fix
  every warning; a malformed RST table is dropped silently and CI stays green.
- Run `codespell` and the trailing-whitespace check from `.github/workflows/style`.
- Cross-check documented input names against the names the code reads, both ways.
- Run new CTest decks in a Debug MPI build without FFT first: no CI job builds FFT.
- For a new test, prove it fails on the old binary (or a mutant) before trusting that it passes.
- `git fetch` just before rebasing or pushing: `ERF-Fire` often merges several PRs in an hour.

## CI

`.github/workflows/ci.yml` on the fork runs the regression suite; the "Release" jobs are
Debug builds with floating-point traps, so a guarded `sqrt`/`pow`/division that is safe in
practice can still trap. MSVC jobs have no MPI. No CI job builds FFT.
