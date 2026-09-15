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
| Warning at start-up: the fire grid is not on the finest level | `erf.fire.anchor_level` set below the finest level | leave it unset: a finer level's average-down replaces the fire's heat under it |
| Abort: `erf.fire.anchor_level` is above the finest level | the key names a level the run does not have (a `max_level` with no refinement box stays single-level) | unset it, or add the refinement box |
| Abort: the fire grid's level "regrids it" | `erf.regrid_int > 0` with the fire on a refined level | static refinement boxes and `erf.regrid_int = -1` |
| Abort: the fire grid needs one rectangle | two refinement patches on the fire's level | one refinement box around the whole fire |
| Abort: Cannot decompose in z direction, on a refined level | refinement box given a z bound below the domain top | give `erf.<box>.in_box_lo/hi` in x and y only |
| Abort: dust layer with the fire on level 1 | dust and fire-dust coupling run on level 0 only | `erf.fire.anchor_level = 0`, or no dust |
| Fuel map rejected on a nested run | map sized to the whole domain | one code per fire cell of the refined region, from its lower corner, rows north first |
| Front stops at the edge of the refinement | nothing outside the fire grid burns | enlarge the refinement box; read the reach estimate printed at ignition |
| Restart stops: fire state on another level or region | refinement, `grid_ratio` or `anchor_level` changed since the checkpoint | restart with the settings the checkpoint was written with |
