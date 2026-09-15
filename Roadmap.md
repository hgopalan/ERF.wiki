# Roadmap

Snapshot as of September 2026. Details and numbers are in the PRs and case READMEs.

## Landed in 2026

- Level-set front: Osher-Sethian and HJ-WENO5-Z schemes, front-band viscosity, Hopf-Lax
  update for the FARSITE path (fixes the 2x overspeed), directional rate with the ellipse
  shape option, temporal acceleration with a front clock.
- Rothermel / BEHAVE: per-fuel spread from fuel maps (ESRI ASCII and FARSITE `.lcp`),
  Scott and Burgan 40 models with the dynamic transfer window, wind limit, wind adjustment
  factor, WRF-style wind coupling option.
- Fuel moisture: dead-fuel time-lag model with corrected EMC hysteresis, van Wagner EMC
  option, live-moisture model selection.
- Coupling: energy-consistent tendency default, canopy/fuel-bed flux partition, smoke tracer,
  prescribed ROS and heat options for verification.
- WUI: building obstacles, structure exposure, heat-flux diagnostics, near-wall behaviour.
- Ignition: threshold, polygon, polyline, perimeter and scheduled ignitions.
- Dust: emission from wind erosion, roads and blasts with CSV schedules, settling and
  deposition, PHREEQC geochemistry input, NAAQS/MSHA/STEL, silica and visibility
  diagnostics; fire-dust coupling through plume lofting and smoke, with mass-conservation
  and terrain cases. Documentation and the generated inputs table rewritten in September 2026.
- Real-terrain demonstrations: Marshall and Palisades, LANDFIRE fuel-map and HRRR wind tools,
  map animations.
- Verification suite with exact solutions and a plume case; CTest smoke tests for all fire decks.
- Nested runs: the fire grid on the finest AMR level by default (`erf.fire.anchor_level`), its
  heat reaching coarser levels by average-down; reach estimate and guard band at the fire-grid edge.

## Open

- Rerun Marshall and Palisades with the fuel maps and the 267-degree HRRR wind after the
  recent fixes; refresh the README numbers.
- Fire on a moving fine level: fire state that survives a regrid, then refinement that follows
  the front (the guard band is the trigger).
- Fire physics backlog: structure ignition, radiative fraction, canopy layers,
  embers, ensembles, live-moisture dynamics, rain, suppression; BURNUP deferred.
- Known defect recorded by the verification cases: the front wrapping a masked obstacle lags
  half a cell.
- Live-moisture default change and the BEHAVE dynamic deck await a decision.
- Dust: no exact-solution verification cases yet beyond settling and threshold; a wind-tunnel
  or field emission comparison is open.
- Host the Sphinx docs of the `ERF-Fire` branch (Read the Docs project on the fork).
