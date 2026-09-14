# Input Gotchas

ParmParse never warns about a key nobody reads; a misspelt or obsolete key is a silent
no-op. AMReX prints a table of unused keys at exit: read it after every new deck.

| Symptom | Cause | Fix |
|---|---|---|
| Abort at start-up: fire needs a surface layer | `zlo.type` is a slip/no-slip wall | `zlo.type = surface_layer` with `erf.most.*` set |
| Coupled fire deck blows up in the first minutes | `fixed_dt` above the advective limit (about 0.4 s on 10 m cells) | `erf.cfl = 0.5`, or a fixed step of 0.2 to 0.3 s |
| Density about 30 kg/m^3, 8+ acoustic substeps | `input_sounding` surface pressure given in Pa | give it in hPa (e.g. `840.0`) |
| Near-ground cells fold on steep terrain, surface layer cannot find `zref` | default terrain-following mesh | `erf.terrain_smoothing` (STF gamma 0.3 or Sullivan); for very steep fire ground use a smoothed raster for the mesh and the sharp one for the fire |
| No plotfiles or missing variables | bare `erf.plot_int` / `erf.plot_vars` | use `erf.plot_int_1` and `erf.plot_vars_1` |
| Fuel map rejected | map size differs from the fire grid | regenerate at the fire-grid size; rows run north first |
| Spot fires arrive at the wrong time after restart | fire layer state not in an old checkpoint | rerun from a checkpoint written by the current code |
| Dust or smoke field absent from the plotfile | not listed in `erf.plot_vars_1` | add `rhoadv_dust*` / `smoke` explicitly; check the unused-keys table for a misspelt name |
