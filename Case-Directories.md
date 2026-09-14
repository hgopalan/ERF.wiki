# Case Directories

## `Exec/CanonicalTests/Fire`

| Directory | What it holds |
|---|---|
| `Verification` | Cases with an independent answer: level-set geometry with a prescribed rate (circle, junction, polygon, merging fires, obstacle shadow), Snell refraction at a fuel interface, a speed gradient, Rothermel on a slope, the moisture time lag, and the calm plume against plume theory. Each has `run_<case>.sh` and `check_<case>.py`. |
| `Core_Physics` | Rothermel on flat and sloped ground, fuel models and moisture, wind adjustment factor and wind speed, terrain-wind coupling, vertical refinement. |
| `Fire_Behavior` | Rate-of-spread models, FARSITE elliptical spread, acceleration, crown fire, ignition patterns, spatial fuel, spotting. |
| `Fire_Atmosphere_Coupling` | Passive, lagged and synchronous coupling; the smoke tracer. |
| `Atmospheric_Boundary_Layer` | Fires under stable/unstable stratification and MRF boundary-layer settings. |
| `Heat_Flux_Diagnostics` | Flame temperature, heat flux and fireline intensity. |
| `WUI_Subdivision` | A grass fire running into three rows of houses: obstacles, exposure and heat-flux diagnostics together. |
| `Real_Terrain` | Event-scale fires on SRTM terrain with inflow/outflow boundaries: `Marshall_Fire`, `Palisades_Fire`. See [Real-Terrain Workflow](Real-Terrain-Workflow). |
| `Unit_Tests` | Python unit tests for the Rothermel kernel, FARSITE ellipse, ROS models, fuel map, ignition schedules, spotting, crown fire, acceleration, wind interpolation, terrain projection. |
| `Supporting_Files` | Shared fuel maps, ignition files and the animation script. |

## `Exec/RegTests/Fire*`

Quantitative regression decks registered with CTest (`add_test_fire`, 40 steps each, one
rank for the 20-cell decks). Examples: `FireLineFire` (Coen 2013 line fire, wind and no-wind,
one- and two-way), `FirePrescribed`, `FireDirectionalShape`, `FireAccelerationClock`,
`FireRestart`, `FireExposure`, `FireNearWall`, `FireHybridObstacles`, `FireHeatPlacement`,
`FirePerimeterIgnition`, `FireNoSurfaceLayer_abort`.

## `Exec/CanonicalTests/Dust` and `Exec/CanonicalTests/Hazard`

`Dust` covers threshold friction velocity, emission, transport, settling and deposition,
road and blast schedules, PHREEQC geochemistry input, NAAQS/MSHA diagnostics and output
controls. `Hazard` couples dust with terrain (Gaussian hill and pit, slopes) and with fire
(lofting, smoke, mass conservation, wind strength), plus health diagnostics (silica, STEL,
visibility). `inputs_dust_master_reference` is the annotated input list for dust.
