# Real-Terrain Workflow

The two event-scale cases, `Marshall_Fire` (Boulder County, 30 December 2021) and
`Palisades_Fire` (Los Angeles, 7 January 2025), are demonstrations rather than
reconstructions: real SRTM terrain, idealised wind, one fuel model unless a fuel map is added.
Each directory README records the configuration and the numbers from the committed deck.

## 1. Terrain

`gen_<case>.py` in the case directory builds the terrain raster from SRTM1 tiles
(needs `rasterio`, `pyproj`, `scipy` and a tile cache), places the domain square in UTM
around the ignition, blends the outer 1.5 km of each face to that face's height, and writes
`<case>_domain.json` with the square's size and south-west corner. The other tools read that file.

Palisades shows the pattern for steep ground: one raster smoothed to the atmospheric cell
for the fitted mesh (`erf.terrain_file_name`) and the sharp 30 m raster for the fire slope
(`erf.fire.terrain_file_name`), with `erf.most.zref` raised so the surface layer finds its
query height on every column. Sea cells are clamped to the datum and masked as non-burnable.

Every terrain-fitted run sets `erf.terrain_smoothing` (STF with gamma 0.3, or Sullivan);
the basic terrain-following default folds the near-ground cells on steep canyons.

## 2. Fuel

The committed decks use one Anderson fuel model everywhere (grass for Marshall, chaparral
for Palisades). `Exec/Tools/make_landfire_fuel_map.py` replaces that with LANDFIRE's
Scott and Burgan 40-model map on the fire grid:

```bash
cd Exec/CanonicalTests/Fire/Real_Terrain/Marshall_Fire
python3 ../../../../Tools/make_landfire_fuel_map.py --fetch LF2016 --dx 25
```

It fetches from the public LANDFIRE Product Service (`lfps.usgs.gov`, no account), writes the
ESRI ASCII map `erf.fire.fuel_map.file` reads, exactly one code per fire cell, rows from the
north edge down. The reader aborts if the map size does not match the fire grid. Use
`erf.fire.ros_model = rothermel_per_fuel` so each cell spreads with its own model. Behind a
TLS-inspecting proxy the script falls back to `curl` for the download.

The FARSITE `.lcp` reader is the alternative for landscape files from the LANDFIRE
download tool (fuel is band 3; rows north first).

## 3. Wind

The inflow profiles are neutral log laws anchored at 10 m above ground. ERF reads inflow
file heights as absolute, so each inflow face gets its own file anchored at that face's ground.

`Exec/Tools/hrrr_point_winds.py --domain <case>_domain.json` pulls HRRR analysis winds
(10 m, 80 m, gust, PBL height) at the west face, upstream of it, the ignitions and the
domain centre, rotated from grid-relative to earth-relative. For Marshall at 18 UTC the
10 m wind at the west face is from 267 degrees, not the 285 in the committed deck.

Soundings: the surface pressure in `input_sounding` is in hPa. A value in Pa gives a
density near 30 kg/m^3 and far too many acoustic substeps.

## 4. Time step

Coupled fire decks are advection-limited near the ground. Marshall runs at a fixed slow step
of 0.3 s with automatic acoustic substepping, Palisades at 0.2 s; `fixed_dt = 1.0` crashed
every coupled deck. Set `erf.cfl = 0.5` and let the step float when unsure.

## 5. Run and animate

```bash
mpirun -np 8 ../../../../../build/Exec/erf_exec inputs_marshall_fire
python3 make_gif.py                                   # burned area over shaded relief
python3 ../../../../Tools/make_map_movie.py --fetch usgs   # same frames over USGS imagery
```

`make_map_movie.py` caches the basemap tiles; a new real-terrain case needs an entry in
its `CASES` table.
