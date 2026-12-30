# Building Generation: voxels on the site

A procedural Houdini model of the building site at Schiestraat 11, Rotterdam, next to the Schieblock and the train tracks to Rotterdam Centraal.
It loads the real ground and the real buildings around the site, and fills the plot with a grid of 3 × 3 × 3 m voxels, up to 14 floors (42 m).
Then it cuts that volume back: existing structures and the Schiestraat truck route stay free, the neighbours keep their sun (Rotterdam's sunlight rule), and the Biergarten keeps at least 90 % of its summer sun. Parking levels go under the ground, every voxel gets a list of its neighbours, and the streets and railway are drawn in. Finally the programme of the brief grows into the voxels: housing, cafe, gym, care centre, supermarket, and a cinema with a park on its roof.

Nothing is placed by hand. Change an input on `/obj/CONTROLS` (height, voxel size, grid angle, sunlight rule, Biergarten sun) and the whole model is generated again.

![The building at the default settings, seen from the railway side](docs/building_overview.png)

At the default settings: **5,690 voxels above ground (51,210 m²)** on 14 floors, plus 3 parking levels (3,296 bikes, 208 cars).

![Site plan at the default settings](docs/site_plan.png)

![The programme grown into the building (09_GROWTH)](docs/growth_result.png)

---

## Contents

1. [Quick start](#quick-start)
2. [Files](#files)
3. [Coordinates](#coordinates)
4. [How the model works](#how-the-model-works)
   - [CONTROLS: all the inputs](#controls-all-the-inputs)
   - [01_SITE: the ground](#01_site-the-ground)
   - [02_SURROUNDINGS: the buildings around the site](#02_surroundings-the-buildings-around-the-site)
   - [03_SUN_PATH: sun positions](#03_sun_path-sun-positions)
   - [04_VOLUME: the maximum building volume](#04_volume-the-maximum-building-volume)
   - [05_ENVELOPE: solar envelope and sun score](#05_envelope-solar-envelope-and-sun-score)
   - [06_MASSING: the building voxels](#06_massing-the-building-voxels)
   - [07_LATTICE: neighbours of every voxel](#07_lattice-neighbours-of-every-voxel)
   - [08_STREETS_AND_TRACKS: streets and railway](#08_streets_and_tracks-streets-and-railway-hand-drawn)
   - [09_GROWTH: the programme in the voxels](#09_growth-the-programme-in-the-voxels)
5. [Why 14 floors](#why-14-floors)
6. [Changing the model](#changing-the-model)
7. [Where the data comes from](#where-the-data-comes-from)
8. [Known limits](#known-limits)

---

## Quick start

1. Install Houdini (made with Houdini 22.0, the free Apprentice version works and opens `.hipnc` files).
2. Clone this repo, or download it as a ZIP.
3. Open `voxels_on_site.hipnc` in Houdini.
4. In the viewport you see (the growth takes about 15 seconds to cook):
   - the green ground (01_SITE),
   - the grey buildings around the site (02_SURROUNDINGS),
   - the building with its functions (09_GROWTH), one colour per function (see the table in [09_GROWTH](#09_growth-the-programme-in-the-voxels)). Drag *Growth Step* on `CONTROLS` → *09 Growth* to watch it grow.
   - 06_MASSING (the voxels coloured by sun, the working area in red, the protection boxes in orange, the parking levels under the ground) is hidden; turn on its display flag to see it.
   - the streets (grey) and the railway (brown) as flat stripes (08_STREETS_AND_TRACKS).
5. All inputs are on one node, `/obj/CONTROLS`. Click it and open its parameters: voxel size, height, grid angle, parking levels, the sunlight rule, the Biergarten, colours. Change a value and everything updates.
6. The first time, loading takes a few seconds: Houdini reads the 27 MB height map and turns it into 160,000 polygons.

All file paths in the Houdini file start with `$HIP` (= the folder the `.hipnc` file is in). Keep the `data` folder next to the `.hipnc` file and it works on any computer.

---

## Files

```
voxels_on_site.hipnc              the Houdini file
data/
  schieblock.TIF                  height map of the ground (AHN, 0.5 m pixels), given by the course
  surroundings_3dbag.obj          3D BAG buildings within 400 m of the site, made from the files below
  SunEarthTools_AnnualSunPath_2019_1575987141211.csv   sun position for every hour of the year in Rotterdam (SunEarthTools)
  program.csv                     the programme of 09_GROWTH: one row per function (area, starts, floors, minimum light, weights, colour)
  program_relations.csv           how strongly the functions want to be next to each other, 0-5 (bubble diagram, WS3)
  3dbag/
    page_000.json ... page_011.json   3D BAG data (CityJSON) as downloaded from the 3D BAG API
    convert_3dbag_to_obj.py          script that turns these pages into surroundings_3dbag.obj
docs/
  constraints.md                  numbers and constraints: course brief, the sunlight rule, zoning, our own assumptions, with sources
  building_overview.png           the building at the default settings (Houdini viewport)
  site_plan.png                   site plan drawn from the model: plot, protection boxes, Biergarten, streets, floors
  growth_result.png               the functions grown into the building (09_GROWTH)
  site_sync_check.png             check that the height map lines up with the 3D BAG buildings
```

---

## Coordinates

Everything in the model uses one local coordinate system:

| | |
|---|---|
| Origin (0, 0, 0) | Schiestraat 11, Rotterdam = RD New (EPSG:28992) **x 92247.5, y 437869.7** |
| Houdini X | east (metres) |
| Houdini Z | **south** (metres), so north is −Z |
| Houdini Y | up, in metres **NAP** (Dutch sea level). The ground on the site is about NAP −0.2 m |

The 3D BAG buildings and the height map are both moved into this system, so they line up with each other and with the voxels.
To go from Houdini to RD: `RD x = 92247.5 + X`, `RD y = 437869.7 − Z`.

---

## How the model works

The file has ten objects at `/obj`: the `CONTROLS` node and nine stages, numbered in the order they run. Each stage ends in an `OUT_...` null node, and the next stage reads that node with an Object Merge. (05_ENVELOPE and 06_MASSING also read a few inner nodes of 04_VOLUME: `plot_volume`, `working_area`, `all_protected_boxes`.)

```
/obj/CONTROLS          every input of the model (spare parameters)
/obj/01_SITE           ground (height map)                         -> OUT_SITE
/obj/02_SURROUNDINGS   buildings around the site (3D BAG)          -> OUT_SURROUNDINGS
/obj/03_SUN_PATH       sun positions for every hour of the year    -> OUT_SUN_PATH
/obj/04_VOLUME         working area + voxels + parking levels      -> OUT_VOLUME
/obj/05_ENVELOPE       solar envelope (Rotterdam rule) + sun score -> OUT_ENVELOPE
/obj/06_MASSING        envelope + parking = building voxels, stats -> OUT_BUILDING_VOXELS
/obj/07_LATTICE        neighbours of every voxel (for the growth)  -> OUT_LATTICE
/obj/08_STREETS_AND_TRACKS  hand-drawn streets and railway       -> OUT_STREETS, OUT_TRACKS
/obj/09_GROWTH         the programme grown into the voxels (WS5)   -> OUT_GROWN
```

Colours in the networks: **yellow** = input (a file, an Object Merge, a curve, a box), **blue** = an `OUT_` node (read by the next stage), **purple** = preview only (nothing downstream reads it).
Every object has a sticky note and coloured boxes that say what the nodes do.

### CONTROLS: all the inputs

`/obj/CONTROLS` is an empty null node. Its parameters (in folders) are the inputs of the whole model. The code in the other nodes reads them, so you never have to open the code to change a number.

| Folder | Parameter | Default | What it does |
|---|---|---|---|
| 04 Volume | `voxel_size` | 3 m | size of one voxel |
| | `max_height` | 42 m | maximum building height (14 floors, see [Why 14 floors](#why-14-floors)) |
| | `grid_angle` | 17.5° | turn of the grid (and of the protection boxes) |
| | `bike_levels`, `car_levels` | 1, 2 | parking levels under the ground |
| 03 Sun Path | `min_sun_elevation` | 0° | sun positions at or below this height are ignored |
| 05 Envelope | `first_day`, `last_day` | 50, 50 | period of the sun score (50 = 19 Feb) |
| | `rule_day` | 264 | test day of the Rotterdam rule (21 Sep) |
| | `rule_hours` | 2 | hours of sun a neighbour must keep |
| | `rule_distance_factor` | 3 | neighbours up to this many times our height are tested |
| | `rule_max_distance` | 500 m | upper limit of that distance |
| | `rule_step_minutes` | 10 | time step for the sun on the test day |
| | `rule_max_loss` | 15 % | a point below the norm is accepted if it loses less than this share of its sun (step 2 of the rule) |
| | `rule_height_factor` | 1.5 | the rule applies when we are taller than this × the surrounding height |
| | `rule_surround_radius` | 1 | radius for the surrounding height, × our height |
| | `rule_min_wall_width` | 2 m | smaller walls get no test point |
| | `rule_ground_tolerance` | 0.1 m | a wall counts as ground level when its bottom is this close to the ground |
| | `bier_sun_kept` | 90 % | share of its May–Sep sun the Biergarten must keep (100 = no shade from us) |
| | `bier_first_day`, `bier_last_day`, `bier_day_step`, `bier_point_spacing` | 121, 273, 7, 3 m | period (1 May – 30 Sep) and sampling of the Biergarten test |
| 06 Massing | `colour_mode` | sun ratio | colour the voxels by type or by sun ratio |
| | `area_per_bike`, `area_per_car` | 0.95, 30 m² | gross area per parking space |
| 09 Growth | `growth_step` | 3000 | most iterations of the growth loop; it stops by itself when done (461 steps at the defaults). Lower to watch it grow |
| | `growth_show_free`, `growth_colour_by` | off, function | show the free voxels; colour by function or by light |
| | `cinema_x`, `cinema_z`, `cinema_floors` | 12, 8, 3 voxels | size of the cinema (36 × 24 m, 9 m high) |
| | `cinema_top_floor` | 10 | the cinema may stand on floor 0 up to this floor |
| | `open_courtyard` | on | park on the cinema roof, open to the sky above it |
| | `growth_neighbourhood` | Moore (26) | which neighbours a function grows into: `nb_moore` or `nb_face` (Von Neumann, 6) |
| | `growth_fill` | on | after the growth, free voxels become gallery / arcade (floors 0–1) or storage / technical |
| | `light_depth` | 5 | daylight reaches this many voxels deep from the facade |
| | `w_relation` | 0.5 | bonus for a voxel next to a related function: weight × strongest relation (0–1); 0 = off |
| | `growth_new_parts` | on | a starting point that is boxed in starts a new part at the best free voxel of its function |
| | `growth_max_over` | 10 % | a function may grow this much over its area, but only once no function below its area can grow |

Not everything is on CONTROLS. The working area outline and the protection boxes are still edited in 04_VOLUME (see [Changing the model](#changing-the-model)), the programme is in `data/program.csv` and `data/program_relations.csv`, and some colours are still in the code.

### 01_SITE: the ground

```
load_site_tif -> crop_to_surroundings -> fill_building_holes -> make_lighter_2m -> to_polygons -> ground_green -> OUT_SITE
```

**`load_site_tif`** (Heightfield File) loads `data/schieblock.TIF`.
The TIF is an AHN height map of about 1.9 × 1.9 km around the site, with 0.5 m pixels. It has **no location data** inside it, so Houdini does not know where it belongs. With the default settings Houdini squeezes it into a 1000 m square around the origin, which puts it in the wrong place and at the wrong scale. The node therefore places it by hand:

| Parameter | Value | Why |
|---|---|---|
| Size Method | Grid Spacing | use the real pixel size instead of "fit into 1000 m" |
| Grid Spacing | 0.5 | the TIF has 0.5 m pixels |
| Center | 292.5, 52.5 | the middle of the image is 292.5 m east and 52.5 m south of the origin |
| Rotate | 90 | Houdini reads the image turned by 90°, this turns it back so north is north |
| Clamp Min | off | keep heights below 0 (the ground is around NAP 0, some parts are below) |

These numbers were found by matching the image with the 3D BAG buildings. In the TIF, buildings are holes (no value). These holes were compared with the 3D BAG building footprints at different scales and positions; the best match is at 0.5 m per pixel with the centre above, and then 97 % of test points have the same height in Houdini as in the TIF. `docs/site_sync_check.png` shows the result: the white holes sit exactly on the black 3D BAG outlines.

**`crop_to_surroundings`** (Heightfield Crop) keeps only 800 × 800 m around the origin, the same area as the 3D BAG buildings. This makes the model much lighter.

**`fill_building_holes`** (Python) fills the holes. In the TIF every building is a hole with the value `inf`. The real buildings come from 3D BAG, so here the holes simply become ground: they get the median ground height (about NAP 0). The code reads all heights into a NumPy array, finds the `inf` values and replaces them.

**`make_lighter_2m`** (Heightfield Resample, 0.25) goes from 0.5 m to 2 m cells. Enough detail for the ground, and 16 times fewer polygons.

**`to_polygons`** (Convert HeightField) turns the height field into polygons (400 × 400 cells = 160,000 polygons), and **`ground_green`** colours them green.

### 02_SURROUNDINGS: the buildings around the site

```
load_3dbag_buildings -> light_grey -> number_building_parts -> mark_ground_surfaces -> building_ground -> OUT_SURROUNDINGS
```

**`load_3dbag_buildings`** (File) loads `data/surroundings_3dbag.obj`: all 3D BAG buildings within about 400 m, at LoD 2.2 (with roof shapes), already in the local coordinates above. **`light_grey`** colours them grey.
05_ENVELOPE also uses these buildings: they are what the sun rays hit.

How the OBJ is made (`data/3dbag/convert_3dbag_to_obj.py`, run with `python3 convert_3dbag_to_obj.py` in that folder):

1. It reads every `page_*.json` (CityJSON pages from the 3D BAG API).
2. CityJSON stores vertices as whole numbers plus a `scale` and `translate`; the script turns them back into RD coordinates.
3. For every building it takes the LoD 2.2 geometry and writes each surface (outer ring only) as one OBJ face.
4. While writing, it moves each point to the local system: `X = x − 92247.5`, `Y = height (NAP)`, `Z = −(y − 437869.7)`.

### 03_SUN_PATH: sun positions

```
read_sun_csv -> to_sky_positions -> remove_low_sun -> OUT_SUN_PATH
```

This object comes from the BK solar envelope workshop. It makes one point per sunny hour of the year, with `day` (1 = 1 Jan) and `hour`.

- **`read_sun_csv`** (Python) reads `data/SunEarthTools_AnnualSunPath_2019_1575987141211.csv` (SunEarthTools, Rotterdam). The file path is written directly in the code (line 15). The workshop's second reader for The Hague was removed.
- **`to_sky_positions`** (Wrangle) turns elevation and azimuth into a point on a sphere around the origin. Only the direction from the origin matters; the radius (100 m) is just for display.
- **`remove_low_sun`** (Wrangle) deletes the sun positions at or below `min_sun_elevation` on CONTROLS (default 0°). The CSV has 84 hours a year with the sun on or below the horizon (the workshop note says "the sun is sinking below 0"). Rays towards such a sun are almost flat and make shadows hundreds of metres long. 4,414 points are left.

`OUT_SUN_PATH` is read by 05_ENVELOPE.

### 04_VOLUME: the maximum building volume

This stage makes the largest building we could have: voxels in the working area, without the existing structures, plus the parking levels. The next stages cut it back.

```
working_area ──> make_voxel_grid ──> inside_plot ──> keep_inside_plot ──> in_protected_box ──> delete_protected ──> add_parking_levels ──> OUT_VOLUME
     │                                   ▲                                       ▲
     └──> plot_volume ───────────────────┘                                       │
                                                                                 │
protect_ramp ────┐                                                               │
protect_parking ─┼──> all_protected_boxes ───────────────────────────────────────┘
protect_kiosk ───┤
protect_track_building ┤
protect_biergarten ────┤
protect_schiestraat ───┘

preview only (purple), nothing downstream reads it:

add_parking_levels ──> cube_on_every_point ──> voxels_and_plot ──> PREVIEW_VOLUME
                                ▲                   ▲   ▲
                 one_voxel_cube ┘      plot_red ─────┘   └───── protected_orange
```

**1. `working_area`** (Curve) is the outline of the area we build on, as a closed curve on the ground (Y = 0). It is the **whole plot we are given**: the cadastral parcels of the open plot (Kadaster, about 8,266 m², without the Biergarten, which has to stay), plus the low building next to the train tracks in the north-east corner (the outline runs straight along the tracks from (88.0, 20.6) to (111.2, 26.9), so we can build over that building too). Total about **8,437 m²**. The existing structures on the plot are not cut out of the outline; they are protected with boxes instead (see `protect_*` below), so we can build on top of them. The Kadaster corners (east, north in metres from the origin) are in `project/data/plot/plot_outline.json`; the curve uses them without the three notch corners (90.8, 12.6), (105.6, 17.2) and (110.9, 22.7).

**2. `make_voxel_grid`** (Python) makes one **point** for the centre of every voxel. Its inputs are at the top of the code, and they now come from CONTROLS:

```python
controls = hou.node("/obj/CONTROLS")            # all inputs live on /obj/CONTROLS
VOXEL_SIZE = controls.evalParm("voxel_size")   # metres; one voxel = one room-sized block (3 m ~ one storey)
HEIGHT = controls.evalParm("max_height")       # max building height (m) -> floors = HEIGHT / VOXEL_SIZE
ANGLE = controls.evalParm("grid_angle")        # degrees; turn of the grid so it follows the streets south of the site
ABOVE_GROUND_COLOUR = (0.85, 0.82, 0.75)   # neutral beige, so the parking levels stand out
```

What the code does, step by step:

1. It reads the corner points of the working area (the curve is wired into its input).
2. It makes two directions for a grid that is turned by `ANGLE`: `along_direction` (roughly east) and `across_direction` (roughly south). The streets south of the site run at about 17.5°, so the voxels line up with them instead of with north.
3. It measures how far the working area reaches in each of these two directions, and from that how many voxels are needed (`column_count` × `row_count`) to cover all of it. The number of floors is `floor_count = HEIGHT / VOXEL_SIZE` = 14.
4. Three loops (`floor`, `column`, `row`) make one point per voxel. The `+ 0.5` puts the point in the centre of the voxel, so floor 0 sits on the ground (its centre is at Y = 1.5 m).
5. Every point gets:
   - `floor`: the floor number (0 = ground floor),
   - `orient`: a rotation (quaternion) of `ANGLE` around the Y axis, so the cube placed on it is turned with the grid,
   - `Cd`: the colour `ABOVE_GROUND_COLOUR` (beige), so the blue and gray parking levels stand out.
6. It stores `voxel_size` on the geometry (Detail attribute), so other nodes can read it.

The grid covers the rectangle around the working area, so there are more voxels than needed (22,750). The next nodes remove the ones outside.

**3. `plot_volume`** (PolyExtrude) pushes the working area outline up and closes it at the bottom. The result is a tall closed solid in the shape of the working area. It works as a cutter, and 05_ENVELOPE also uses it to know which walls are on our own plot. Its height is `max_height + voxel_size` (45 m at the defaults), so it always reaches above the top voxels.

**4. `inside_plot`** (Group Create) puts every voxel point that lies **inside** `plot_volume` in the group `inside_plot` (Bounding Type: Bounding Object, with `plot_volume` on its second input). A voxel counts as inside when its centre is inside.

**5. `keep_inside_plot`** (Blast) deletes every point that is **not** in `inside_plot` (Delete Non Selected). What is left are only the voxels in the working area: **13,188 voxels** (942 per floor × 14 floors).

**Protecting what has to stay.** Four existing structures and the Schiestraat truck route have to stay free, but we can build **over** them. Each one gets a box (a Box node); every voxel whose centre is inside a box is deleted. Voxels above a box are kept, so the building can go on top. A sixth box marks the Biergarten, next to the plot.

| Box node | What it protects | Source | Height |
|---|---|---|---|
| `protect_ramp` | the raised oval car ramp (west) | BGT, raised road | 12 m (4 floors): road + space for cars. An estimate, the real height is not in the data |
| `protect_parking` | the surface parking lot (south) | BGT, parking bays | 9 m (3 floors): the lot stays open and high above the cars |
| `protect_kiosk` | the small kiosk | 3D BAG, 2.6 m high | 3 m (1 floor) |
| `protect_track_building` | the low building next to the train tracks (north-east corner) | 3D BAG, built 1950, 3.3 m high | 6 m (2 floors): its roof is at 3.3 m |
| `protect_biergarten` | the Biergarten, just outside the plot in the east notch of the working area | Kadaster parcels RTD06 S 4353 (687 m²) + S 4375 (378 m²), open ground in 3D BAG (PDOK Kadaster WFS) | 3 m (1 floor). It lies outside the plot, so it removes no voxels itself; its top is the shade proxy of 05_ENVELOPE (see *Biergarten* there) |
| `protect_schiestraat` | Schiestraat through the plot: truck access to the back of the Schieblock and the calamity route (4.2 m high, 3.5 m wide, `docs/constraints.md`) | the centre line of `08_STREETS_AND_TRACKS/schiestraat_line` (8 m street, parallel to the grid like its address points 9, 13-55 and 61-73) | 6 m (2 floors): one floor (3 m) is lower than a truck needs, so two floors stay open |

Each box has these parameters (click the node):

- **Size**: length along the grid, height, width across the grid. The length and width are the size of the structure **plus half a voxel (`voxel_size` / 2) on every side**. The test looks at voxel centres, so this margin makes sure every voxel that touches the structure is removed.
- **Center**: x (east), y (= half the height, so the box stands on the ground), z (south).
- **Rotate**: Y follows `grid_angle` on CONTROLS (17.5 at the defaults), the same angle as the voxel grid, so the box edges line up with the voxels.

Then:

- **`all_protected_boxes`** (Merge) puts the boxes together.
- **`in_protected_box`** (Group Create) puts every voxel point that lies inside one of the boxes in the group `protected` (Bounding Type: Bounding Object, the boxes on its second input). It works the same way as `inside_plot`.
- **`delete_protected`** (Blast) deletes the points in `protected` (1,690 voxels): **11,498 voxels** above the ground are left.
- The parking levels copy the ground floor after this step (see `add_parking_levels`), so there is no parking under a protected box either, also not under Schiestraat.
- **`protected_orange`** (Color) colours the boxes orange, so you see what is protected (preview).

This happens **before** `add_parking_levels`, so there is no underground parking under the existing structures (their foundations stay untouched).

**6. `add_parking_levels`** (Python) adds parking levels **under** the ground, with the same footprint as the ground floor. Its inputs are at the top of the code (the number of levels comes from CONTROLS):

```python
controls = hou.node("/obj/CONTROLS")                 # all inputs live on /obj/CONTROLS
BIKE_LEVELS = int(controls.evalParm("bike_levels"))  # number of bike parking levels
CAR_LEVELS = int(controls.evalParm("car_levels"))    # number of car parking levels (under the bike parking)
BIKE_COLOUR = (0.2, 0.4, 1.0)   # blue
CAR_COLOUR = (0.5, 0.5, 0.5)    # gray
```

1. It takes every voxel on floor 0 (348 voxels, after the protected ones are removed), so the levels follow the working area outline automatically.
2. For every level under the ground it copies these voxels `voxel_size` (3 m) lower per level. Each copy keeps the `orient` of the ground floor voxel and gets `floor` −1, −2 or −3.
3. The first `BIKE_LEVELS` levels are bike parking: colour `BIKE_COLOUR` and group `bike_parking` (348 voxels). The `CAR_LEVELS` levels below them are car parking: colour `CAR_COLOUR` and group `car_parking` (696 voxels).

Together with the floors above ground that gives **12,542 voxels**. The lowest level has its centre at Y = −7.5 m.

**`OUT_VOLUME`** (Null) is the end of the stage: the voxel points with `floor`, `orient`, `Cd` and the groups `bike_parking` and `car_parking`. 05_ENVELOPE and 06_MASSING read it.

**7. `one_voxel_cube`** (Box) is one cube. Its size is not typed in: it reads `voxel_size` from `make_voxel_grid` with the expression `detail("../make_voxel_grid", "voxel_size", 0)`, so the cubes always have the same size as the voxels and touch each other.

**8. `cube_on_every_point`** (Copy to Points) puts one cube on every voxel point. It uses the `orient` attribute to turn each cube with the grid, and copies `Cd` and `floor` from the points onto the cubes.

**9. `plot_red`** colours the working area outline red, and **`voxels_and_plot`** (Merge) puts the cubes, the outline and the orange protection boxes together. **`PREVIEW_VOLUME`** is the end of this chain. Steps 7 to 9 are only a preview of the maximum volume, in purple. Nothing downstream reads them. The model shows the cubes of 06_MASSING instead.

### 05_ENVELOPE: solar envelope and sun score

This stage cuts the maximum volume back so the neighbours keep their sun, and gives every voxel that is left a sun score.

The rule is Rotterdam's "Afwegingskader bezonning" (2021): neighbouring dwellings must keep at least 2 hours of sun on 21 September. The rule, its sources and our assumptions are in [`docs/constraints.md`](docs/constraints.md) (section 2). Here is how the nodes do it.

```
in_voxels ──> above_ground ──> count_before_envelope ───────────────────────────────> choose_voxels_to_remove ──> inside_rotterdam_envelope ──> drop_remove_flag ──> sun_score ──> OUT_ENVELOPE
                                        │                                                      ▲
                                        └──> voxel_ids ──> voxel_cubes ──┐                     │
                                                rule_cube ───────────────┤                     │
                                                                         ▼                     │
start_empty ──> surrounding_height ──> neighbour_facade_points ──> facade_sun_hours ───────────┘
                                                                         ▲   │
                                                   in_sun ──> rule_day_sun   └──> facade_status_colour ──> facade_markers ──> PREVIEW_FACADE_POINTS
```

`surrounding_height` and `neighbour_facade_points` read `in_buildings` and `in_plot`; `facade_sun_hours` and `sun_score` also read `in_buildings`.

**Inputs.** `in_voxels`, `in_sun`, `in_buildings` and `in_plot` (Object Merge) read `04_VOLUME/OUT_VOLUME`, `03_SUN_PATH/OUT_SUN_PATH`, `02_SURROUNDINGS/OUT_SURROUNDINGS` and `04_VOLUME/OUT_PLOT`. Nothing in the other objects is changed.

**Before the rule.**

- `above_ground` (Blast) removes the parking levels (`floor < 0`): 11,498 voxels are left.
- `count_before_envelope` (Wrangle) stores that number as `voxels_before_envelope`, for the stats table.

**The Rotterdam rule, in four steps.**

1. `surrounding_height` (Wrangle) checks whether the rule applies. The rule applies when our building is taller than `rule_height_factor` (1.5) × the average height of the existing buildings within `rule_surround_radius` (1) × our height. Buildings as high as ours or higher are left out of the average, as the rule says. Each building's height is its roof above its own ground (both from 3D BAG), and the average is weighted by footprint. At the defaults the average is **14.2 m** (17 buildings), so the rule applies above 21.4 m, and it applies to our 42 m. If it does not apply, no voxels are removed.
2. `neighbour_facade_points` (Wrangle) puts one test point on every ground-level wall of the neighbouring buildings, in the middle of the wall and 0.75 m above the ground. Rotterdam measures the sun at this place on the first dwelling floor. A wall counts as ground level when its bottom is within `rule_ground_tolerance` (0.1 m) of the building's ground from 3D BAG (computed in 02_SURROUNDINGS). It skips walls narrower than `rule_min_wall_width`, party walls (walls with another building right in front of them), walls on our own plot, and walls farther away than `rule_distance_factor` × `max_height` (at most `rule_max_distance`), which is 126 m at the defaults. At the defaults there are **319 test points**.
3. `rule_day_sun` (Wrangle) makes the sun positions on `rule_day` every `rule_step_minutes` (10 minutes, 73 steps from sunrise to sunset) by turning the CSV's hourly sun directions around the earth's axis. `facade_sun_hours` (Wrangle) checks every test point at every step. The sun must be in front of the wall, and a ray to the sun must not hit a neighbour; otherwise the point has no sun at that step anyway. If the way is free, it casts the ray against `voxel_cubes` (one cube per voxel; each cube face carries its voxel number `vox` from `voxel_ids`) and writes down which of our voxels block that step. Hours are summed over the day; they do not have to be consecutive, as in the rule.
4. `choose_voxels_to_remove` (Python) makes every point keep at least `rule_hours` hours. Step 2 of the rule accepts a point that ends below the norm if it loses less than `rule_max_loss` (15 %) of the sun it had. The code repeatedly fixes the point that is cheapest to fix (the fewest blocking voxels), then checks all the others again. The voxels it picks are marked, `inside_rotterdam_envelope` (Blast) deletes them, and `drop_remove_flag` removes the marker.

At the defaults, 16 of the 319 test points need space and **809 voxels** are removed by the Rotterdam rule. 169 test points get less than 2 hours even without our building (walls that face away from the sun, or are shaded by other buildings). These numbers are in the stats table in 06_MASSING and as Detail attributes on `choose_voxels_to_remove`.

**Biergarten.** The brief asks for as much sun as possible on the Biergarten from May to September. The box `04_VOLUME/protect_biergarten` is used as a proxy:

```
in_biergarten ──> biergarten_points ──> biergarten_sun_hours ──> choose_voxels_for_biergarten ──> inside_rotterdam_envelope
                                           ▲    ▲    ▲                  ▲                    (the Blast deletes both sets)
                          in_sun ──────────┘    │    │                  │
                          in_buildings ─────────┘    │      choose_voxels_to_remove
                          voxel_cubes ───────────────┘
```

1. `in_biergarten` (Object Merge) reads the box. `biergarten_points` (Wrangle) puts a test point every `bier_point_spacing` (3 m) on its top: **156 points**.
2. `biergarten_sun_hours` (Wrangle) does the same test as `facade_sun_hours`, for every sunny hour from `bier_first_day` to `bier_last_day` (121 to 273 = 1 May to 30 Sep), every `bier_day_step` (7th) day: skip the hours the neighbours already shade, and for the others write down which of our voxels block the ray. `PREVIEW_BIERGARTEN_SHADE` shows the points (green = keeps its sun with the full volume, red = all blocked by us).
3. `choose_voxels_for_biergarten` (Python) works like `choose_voxels_to_remove`: of the sun steps (point × hour) that our voxels still shade, it frees the cheapest one (fewest blocking voxels), checks again, and repeats until the Biergarten keeps at least `bier_sun_kept` (90 %) of the sun it has without us. Voxels the Rotterdam rule removes count as gone. It marks `biergarten_remove`; `inside_rotterdam_envelope` now deletes `@rotterdam_remove==1 @biergarten_remove==1`, and `drop_remove_flag` removes both flags.

At the defaults the full volume shades **53 %** of the Biergarten's sun (May to September). Getting that down to 10 % removes **4,999 voxels**. After both cuts, 11,498 voxels become **5,690**. How strict to be is a design choice (`bier_sun_kept`):

| Sun kept | Removed for the Biergarten | Voxels left above ground |
|---|---|---|
| 100 % | 7,776 | 2,913 |
| 95 % | 6,493 | 4,196 |
| 90 % (default) | 4,999 | 5,690 |
| 75 % | 2,228 | 8,461 |
| 50 % | 71 | 10,618 |

The voxels that shade the Biergarten are mostly the low ones near it, so the building gets wider towards the top: floors 1 to 3 have 109 to 210 voxels each, floors 9 to 13 about 565 to 605 each.

**`PREVIEW_FACADE_POINTS`** (purple, display flag off) shows the test points as small spheres: grey = under the norm even without us, green = fine, orange = we had to give sun back. Turn on its display flag to see them.

**Sun score.** `sun_score` (Wrangle) works on the voxels that are left. For every sunny hour between `first_day` and `last_day` (both 50 = 19 Feb by default) it casts a ray toward the sun. Output per voxel: `sun_hours` (hours not blocked) and `sun_ratio` (sun_hours / sunny hours in the period). The envelope tests 21 Sep and the score uses 19 Feb by default; both days are on CONTROLS.

**`OUT_ENVELOPE`** (Null) is the end of the stage: the voxels above ground that are left, with `sun_hours` and `sun_ratio`. 06_MASSING reads it.

Limits and next steps:

- The sun score only counts shadows from the neighbours, not from our own voxels.
- To see the score, set *Colour Voxels By* to sun ratio on CONTROLS (06 Massing), or check the numbers in the Geometry Spreadsheet on `sun_score` (Points).
- To loosen the envelope: lower `rule_hours` or `rule_distance_factor`, or raise `rule_max_loss`. To make it stricter: the opposite. `rule_step_minutes` sets the time resolution (60 gives the CSV's hourly steps).

### 06_MASSING: the building voxels

This stage is the building as it is now: the voxels that are left after the envelope, plus the parking levels under the ground. 07_LATTICE reads **`OUT_BUILDING_VOXELS`**.

```
in_envelope ──────────────────────────────┐
in_volume ──> parking_only ──> parking_has_no_sun ──> envelope_and_parking ──> colour_voxels ──> OUT_BUILDING_VOXELS ──┬──> building_stats <── in_working_area
                                                                                                                     │
                                         preview only (purple):                                                      └──> cube_on_every_point ──┐
                                         one_voxel_cube ─────────────────────────────────────────────────────────────────────┘                 │
                                         in_working_area ──> plot_red ───────────────────────────────────────────────────────────────────────┼──> cubes_plot_protected ──> OUT_MASSING
                                         in_protected_boxes ──> protected_orange ─────────────────────────────────────────────────────────────┘
```

**Inputs.** `in_envelope` (`05_ENVELOPE/OUT_ENVELOPE`), `in_volume` (`04_VOLUME/OUT_VOLUME`), `in_working_area` (`04_VOLUME/OUT_WORKING_AREA`) and `in_protected_boxes` (`04_VOLUME/OUT_PROTECTED_BOXES`) are Object Merges.

**Building voxels.**

- `parking_only` (Blast) keeps only the parking levels of `in_volume` (`floor < 0`). The envelope does not touch them, because they are under the ground.
- `parking_has_no_sun` (Wrangle) gives them `sun_hours` = 0 and `sun_ratio` = 0, so they have the same attributes as the other voxels.
- `envelope_and_parking` (Merge) puts both together: 5,690 + 1,044 = **6,734 voxels**.
- `colour_voxels` (Wrangle) colours the voxels above ground by `colour_mode` on CONTROLS: *type* keeps the colours from 04_VOLUME (beige above ground, blue bikes, gray cars), *sun ratio* (the default) goes from blue (no sun) to yellow (full sun). The parking levels keep their type colour in both modes.
- **`OUT_BUILDING_VOXELS`** (Null) is the end of the chain: one point per voxel with `floor`, `orient`, `Cd`, `sun_hours`, `sun_ratio` and the groups `bike_parking` and `car_parking`.

**`building_stats`** (Python, a side branch) is the table with simple numbers about the building. Input 1 is `OUT_BUILDING_VOXELS` (the voxels), input 2 is `in_working_area` (the outline). Inputs at the top of the code, now from CONTROLS:

```python
controls = hou.node("/obj/CONTROLS")                 # all inputs live on /obj/CONTROLS
AREA_PER_BIKE = controls.evalParm("area_per_bike")   # m2, two-tier bike racks
AREA_PER_CAR = controls.evalParm("area_per_car")     # m2, garage with an irregular outline
```

These are rough gross areas per parking space, including aisles, ramps and cores. The code:

1. works out the area of the working area outline with the shoelace formula (on x and z),
2. goes through all voxels once and counts the floors above the ground, the floors below the ground, the voxels above the ground and the voxels on the ground floor,
3. counts the voxels in the groups `bike_parking` and `car_parking`,
4. turns the counts into stats (voxel count × 9 m² for areas; for the spaces, the parking area ÷ area per space, rounded down),
5. replaces the voxels on this branch with the table: one point per row, with the attributes `stat`, `value` and `unit`.

Click the node and open the Geometry Spreadsheet (Points):

| stat | value | unit |
|---|---|---|
| working area | 8,436.6 | m2 |
| footprint | 2,907 | m2 |
| floors above ground | 14 | floors |
| building height | 42 | m |
| parking levels under ground | 3 | levels |
| gross floor area above ground | 51,210 | m2 |
| bike spaces | 3,296 | bikes |
| car spaces | 208 | cars |
| voxel size | 3 | m |
| voxels above ground before envelope | 11,498 | voxels |
| voxels above ground after envelope | 5,690 | voxels |
| kept by envelope | 49.49 | % |
| surrounding height (average within 1x our height) | 14.24 | m |
| sun rule applies above | 21.36 | m |
| sun rule applies (1 = yes) | 1 | |
| neighbour facades tested | 319 | points |
| facades below the norm even without us | 169 | points |
| facades that needed space | 16 | points |
| voxels removed by the sun rule | 809 | voxels |
| Biergarten: sun shaded by the full volume | 53.04 | % |
| Biergarten: sun shaded after the cut | 9.99 | % |
| voxels removed for the Biergarten | 4,999 | voxels |

The footprint is smaller than the full volume because the envelope also removes some ground-floor voxels. The parking numbers do not change: the parking levels are not cut by the envelope.

**Preview (purple).** `one_voxel_cube` (Box, its size is read from `OUT_BUILDING_VOXELS` like in 04_VOLUME) and `cube_on_every_point` (Copy to Points) put a cube on every building voxel. `plot_red` colours the working area outline red, `protected_orange` colours the protection boxes orange, and `cubes_plot_protected` (Merge) puts everything together. **`OUT_MASSING`** is the end of this chain and the node you see in the viewport. Nothing reads it.


### 07_LATTICE: neighbours of every voxel

This stage finds out which voxels touch each other. The growth algorithm needs this to walk from one voxel to the next, so it is calculated once here.

```
in_building_voxels ──> find_neighbours ──> below_and_above ──> OUT_LATTICE
                                                  │
                      preview only (purple):      └──> colour_by_face_count ──> face_neighbour_lines ──> PREVIEW_LATTICE
```

`in_building_voxels` (Object Merge) reads `06_MASSING/OUT_BUILDING_VOXELS`. `find_neighbours` (Wrangle) looks for the voxel centres close to each voxel. The radii follow `voxel_size` on CONTROLS: 1.05 × the voxel size finds the 6 voxels that share a face, 1.75 × finds all 26 around it (faces, edges and corners). `below_and_above` (Wrangle) finds the voxel straight under and over each voxel.

**`OUT_LATTICE`** (Null) has the same points as `OUT_BUILDING_VOXELS`, in the same order, with these new attributes on every point:

| Attribute | What it holds |
|---|---|
| `nb_face` | point numbers of the up to 6 voxels that share a face (4 sides, below, above) |
| `nb_moore` | point numbers of the up to 26 voxels around it (faces, edges and corners) |
| `nb_face_count` | number of face neighbours: 6 = inside the building, fewer = on the outside |
| `nb_below`, `nb_above` | point number of the voxel straight under / over it, -1 = nothing there |
| `vid` | the point number when the lattice was built. A check: if `vid` is not equal to `@ptnum`, the lists are wrong |

At the defaults: of the 6,734 voxels, 2,952 have 6 face neighbours, 2,108 have 5, 1,117 have 4, 459 have 3, 80 have 2, 15 have 1 and 3 have none (cut loose by the envelope; growth through face neighbours never reaches them).

**The rule: nothing may delete or reorder points between `OUT_LATTICE` and the growth.** The lists hold point numbers, so one deleted point makes them point to the wrong voxels. Mark voxels instead (an attribute like `i@used = 1`, or a group). An Object Merge keeps the order. In a Merge, put the lattice on the first input.

**`PREVIEW_LATTICE`** (purple) draws a line between every two face neighbours, coloured by `nb_face_count`: grey = 6, yellow = 5, orange = 4, red = 0 to 3. The object `07_LATTICE` is hidden when you open the file. Turn on its display flag to see it.

### 08_STREETS_AND_TRACKS: streets and railway (hand drawn)

Centre lines of the streets (access) and the railway (noise) around the site, for the growth stage. They are drawn by eye on a top view of the 3D BAG roofs, the plot outline and the Kadaster parcels, and checked against the PDOK address points. No extra data layer is loaded.

```
train_tracks_line ──> tag_train_tracks ──────────────────────> OUT_TRACKS ──┐
schiekade_line ─────> tag_schiekade ──────┐                                 ├──> streets_and_tracks ──> stripes ──> PREVIEW_STREETS_AND_TRACKS
schiestraat_line ───> tag_schiestraat ────┴──> all_streets ──> OUT_STREETS ─┘
```

| Line | What | Width of the stripe | How it was placed |
|---|---|---|---|
| `train_tracks_line` | the railway to Rotterdam Centraal | 30 m | the open band north of the plot; the plot's north-east edge runs along the tracks, so the centre is about 15 m north of the plot edge, parallel to it |
| `schiekade_line` | Schiekade, the boulevard east of the Schieblock | 20 m | between the Schieblock (Schiekade 189 at x 114, z 11) and the buildings east of it |
| `schiestraat_line` | Schiestraat | 8 m | enters from Schiekade between the track building and the Schieblock, runs west-south-west through the plot past its address points (Schiestraat 9, 13-55, 61-73), then turns south through the passage at the west end (Schiestraat 42-50 at x -42, z 73) |

- The lines are Curve nodes (the same type as `04_VOLUME/working_area`). Select one, press Enter in the viewport and drag its points, or type `x,0,z` per point in *Coordinates*.
- `tag_*` (Wrangle, primitives) gives each line `kind` (`street` or `train`), `name`, `width` and `Cd`.
- **`OUT_STREETS`** (Schiekade + Schiestraat) and **`OUT_TRACKS`** are what the growth reads, for example with `xyzdist` for the distance to the street and the train noise.
- `stripes` turns the lines into flat stripes of their width; **`PREVIEW_STREETS_AND_TRACKS`** (purple) is display only.
- Schiestraat runs through the plot today. The building can stand over it: `04_VOLUME/protect_schiestraat` keeps the two floors above the street free for trucks.


### 09_GROWTH: the programme in the voxels

This stage places the programme of the brief in the building voxels. It is built on the **WS5 growing-algorithm template** (`start_sim_03.hipnc`, `obj/GrowingTiles`): the node names, attributes and the growth loop are the template's, and only the parts the template leaves open (the score and the rules) are ours. Each node says in its code which workshop it comes from.

```
in_lattice ──> distance_to_street_and_train ──> create_attrs_pts ──> create_attr_detail
  in_streets ──┘   in_tracks ──┘                     program_import ──────┤
                                 relations_import ──> write_weights_into_array_attr ──┤
                                                                          ▼
depth_inside_building ──> cinema_and_park ──> depth_after_courtyard ──> light ──> criteria_range ──> score_weighted_sum
                                                                                                         │
find_max_grp ──> starting_points ──> [ foreach_begin1 ──> find_new_points ──> add_points_to_taken ──> foreach_end1 ] ──> leftovers ──> OUT_GROWN
                                                                                                                                  ├──> growth_stats
                                                                                                    preview (purple): colour_by_program ──> copytopoints1 ──> PREVIEW_GROWTH
```

| Node | From | What it does |
|---|---|---|
| `in_lattice`, `in_streets`, `in_tracks` | | read `07_LATTICE/OUT_LATTICE` and the drawn lines of 08 |
| `distance_to_street_and_train` | WS6 *Distance_to_Curves* (`xyzdist`) | distance to the streets and the railway, and the train noise (−3 dB per doubling of the distance, 75 dB at 10 m) |
| `create_attrs_pts` | WS5 template | every voxel gets `program` (−1 = none), `id`, `origin` (its starting point) and `taken` |
| `program_import`, `relations_import`, `write_weights_into_array_attr` | WS3 *CSV_import*, *weights_import* and its wrangle | read `data/program.csv` (one point per function) and `data/program_relations.csv` (strengths 0–5 → 0–1) |
| `create_attr_detail` | WS5 template | **the programme** as detail arrays: per function its area, number of starting points (`allowed_starts`), floors, minimum light and weights; `needed_voxels` = area / 9 m²; the relations as one row per function, `relations_<function>` |
| `depth_inside_building` | new | how deep inside the building a voxel is: 1 = on the facade, 2 = behind it, … |
| `cinema_and_park` | new | puts the cinema (12 × 8 × 3 voxels) in the darkest free block (largest total depth), the park on its roof, and keeps everything above the park open to the sky |
| `depth_after_courtyard`, `light` | new | depth again, now with the courtyard open; `light` = `sun_ratio` (05) × how far daylight gets in (full on the facade, none deeper than `light_depth`) |
| `criteria_range`, `score_weighted_sum` | WS5 *Weighted sum vs weighted product*, `fit()` from WS3 | criteria low, high, street, quiet, light, dark, each normalised to 0–1; `score` per function = Σ weight × criterion; −1 where the function may not go (wrong floor, too little light) |
| `find_max_grp` | WS5 template | sorts the voxels from best to worst score for every function (`argsort`, `reorder`, `reverse`) |
| `starting_points` | WS5 template | takes the best free voxels as starting points; the starting points of one function are at least 15 m apart; sets `growth_done` = 0 |
| `foreach_begin1` … `foreach_end1` | WS5 template (For-Each, feedback) | one iteration = one growth step; it stops when `growth_done` = 1 (Stop Attribute), at most `growth_step` iterations |
| `find_new_points` | WS5 template | for every starting point (origin): the free neighbour of its voxels with the highest score + `w_relation` × the strongest relation to the functions touching it (`nb_moore` = Moore, `nb_face` = Von Neumann, from 07), not already chosen this step (`cache_pts`). A boxed-in origin starts a new part at the best free voxel of its function with room to grow. A function grows to its `needed_voxels`, and on to `growth_max_over` % more only in a step where no function below its area found a voxel. `growth_done` = 1 when every function has its area or nothing grew |
| `add_points_to_taken` | WS5 template | marks the chosen voxels `taken`, with the program and origin of their group |
| `leftovers` | new | when nothing grows any more: the free voxels become gallery / arcade (floors 0–1) or storage / technical |
| `growth_stats` | new | table, one row per function: voxels, needed, most (needed + `growth_max_over`), parts (starting points + new parts), area, average floor, average light |
| `colour_by_program`, `copytopoints1`, `PREVIEW_GROWTH` | WS5 template (boxes on the taken voxels) | preview, one colour per function |

The programme (in `data/program.csv`) and the result at the defaults:

| Function | Colour | Area in the brief | Starts | Floors | Voxels / needed |
|---|---|---|---|---|---|
| senior housing | orange | 200 × 65 m² | 3 | 0–8 | **1,361 / 1,445** |
| student housing | blue | 400 × 30 m² | 4 | 2+ | 1,359 / 1,334 |
| starter housing | green | 300 × 62 m² | 5 | 2+ | 2,067 / 2,067 |
| cafe | pink | 450 m² | 1 | 0–1 | 50 / 50 |
| gym | purple | 1,000 m² | 1 | 0–3 | 112 / 112 |
| care centre | yellow | 700 m² | 1 | 0–1 | 78 / 78 |
| supermarket | dark red | 1,500 m² | 1 | 0–1 | 167 / 167 |
| cinema + roof park | teal + dark green | 12 × 8 × 3 voxels | placed | 0–10 | 288 + 96 |
| gallery / arcade, storage / technical | light pink, grey-brown | the leftovers | | | 1 + 24 |

The growth stops by itself after 461 steps. Only senior housing does not reach its area (94 %): the building is full, with no free voxels and only 24 leftovers. Senior housing may use floors 0–8 with a minimum light of 0.15. With floors 0–5 and 0.20 it could use only 1,189 voxels in the whole building. Students go 25 voxels over their area, at the end, when senior housing can no longer grow.

**`OUT_GROWN`** has every lattice voxel, in the same order, with `taken`, `program` (the index in the detail attribute `program_names`), `origin`, `score`, `light`, `depth`, `dist_street`, `dist_train` and `noise_db`.

---

## Why 14 floors

The height, the sunlight rule and the Biergarten shade pull against each other, so we tried 12 combinations: 10, 14 and 20 floors × normal or strict sunlight rule × Biergarten keeping 90 % or 75 % of its sun. A few of them:

| Floors | Sunlight rule | Biergarten sun kept | Voxels left | GFA m² |
|---|---|---|---|---|
| 10 | normal | 90 % | 3,892 | 35,028 |
| **14** | **normal** | **90 %** | **5,690** | **51,210** |
| 14 | strict (21 Jan, 3 h) | 90 % | 4,537 | 40,833 |
| 14 | normal | 75 % | 8,461 | 76,149 |
| 20 | normal | 90 % | 8,269 | 74,421 |
| 20 | strict (21 Jan, 3 h) | 90 % | 5,385 | 48,465 |

14 floors with the Biergarten keeping 90 % of its sun is the default: the housing of the brief alone needs about 4,850 voxels, the whole programme roughly 5,300, so it just fits. 10 floors is too small. 20 floors gives more, but it is far above the 39–45 m of the zoning plan, and with the strict rule it keeps hardly more than 14 floors. The Biergarten setting matters more than the strictness of the sunlight rule; keeping all of it (100 %) leaves only 2,913 voxels at 14 floors.

---

## Changing the model

Everything below updates the whole model automatically. Most inputs are on `/obj/CONTROLS`.

| What | Where | How |
|---|---|---|
| The area we build on | `04_VOLUME/working_area` | Select the node, press Enter in the viewport and drag the points, or type new coordinates in the *Coordinates* parameter (`x,0,z` per point; z = minus north). |
| Voxel size | `CONTROLS` → `voxel_size` | e.g. 1.5 for half-size voxels (8 × more voxels, and the envelope gets slower). The cubes follow automatically. |
| Building height | `CONTROLS` → `max_height` | number of floors = `max_height / voxel_size`. The plot cutter and the test distance of the sunlight rule follow. |
| Direction of the grid | `CONTROLS` → `grid_angle` | 0 = aligned with east-west; 17.5 = along the streets. The protection boxes turn with it. |
| Protect an existing structure | `04_VOLUME/protect_*` (ramp, parking, kiosk, track building, Biergarten, Schiestraat) | Change *Size* / *Center* of the box, or drag it in the viewport (select the node, press Enter). The voxels inside update automatically. |
| Add a protected structure | `04_VOLUME/all_protected_boxes` | Copy one of the `protect_*` boxes (Ctrl+C, Ctrl+V), set its size and centre, and wire it into `all_protected_boxes`. |
| Stop protecting one | `04_VOLUME/all_protected_boxes` | Disconnect its box from the merge (or bypass the box node). |
| Parking levels | `CONTROLS` → `bike_levels`, `car_levels` | number of bike levels (top) and car levels (below them) under the ground |
| Area per parking space | `CONTROLS` → `area_per_bike`, `area_per_car` | m² per space, including aisles and ramps |
| Colours of the voxels | `CONTROLS` → `colour_mode` | type (beige / blue / gray) or sun ratio (blue = shade, yellow = sun) |
| Colours in the code | `04_VOLUME/make_voxel_grid` → `ABOVE_GROUND_COLOUR`, `add_parking_levels` → `BIKE_COLOUR`, `CAR_COLOUR` | RGB values from 0 to 1 |
| Lowest sun that counts | `CONTROLS` → `min_sun_elevation` | in degrees; sun positions at or below this are ignored |
| Test day of the sunlight rule | `CONTROLS` → `rule_day` | day of the year (1 = 1 Jan); 264 = 21 Sep |
| Hours of sun a neighbour keeps | `CONTROLS` → `rule_hours` | 2 = the rule of Rotterdam. Higher = smaller building |
| How far we test | `CONTROLS` → `rule_distance_factor`, `rule_max_distance` | neighbours up to factor × `max_height`, but not farther than the maximum (m) |
| Smallest wall that gets a test point | `CONTROLS` → `rule_min_wall_width` | in m; filters out slivers |
| How much sun the Biergarten keeps | `CONTROLS` → `bier_sun_kept` | % of its May–Sep sun (without us) that it must keep; 100 = no shade from us at all, 90 = the default, 50 = loose. Period and sampling: `bier_first_day`, `bier_last_day`, `bier_day_step`, `bier_point_spacing` |
| Period of the sun score | `CONTROLS` → `first_day`, `last_day` | 50 to 50 = 19 Feb only (fast); 50 to 294 = 19 Feb to 21 Oct (slower) |
| The programme | `data/program.csv` | one row per function: area, starting points, floors, minimum light, weights, colour. To add a function, add a row here and a row and a column in `data/program_relations.csv`, in the same order. |
| How functions attract each other | `data/program_relations.csv`, `CONTROLS` → `w_relation` | strength 0–5 for every pair (the same both ways); `w_relation` = how much it counts, 0 = off |
| Overshoot, new parts | `CONTROLS` → `growth_max_over`, `growth_new_parts` | % a function may grow over its area; whether a boxed-in starting point starts a new part |
| Watch the growth | `CONTROLS` → `growth_step` | 0 = only the starting points; every step each starting point takes one voxel; the loop stops by itself when the growth is done |
| The cinema | `CONTROLS` → `cinema_x`, `cinema_z`, `cinema_floors`, `cinema_top_floor`, `open_courtyard` | size, highest floor, and the park with open sky on top |

Useful places to look in Houdini:

- **Geometry Spreadsheet** (tab next to the Scene View): click `OUT_BUILDING_VOXELS` in 06_MASSING and choose *Points* to see every voxel with its `floor`, `orient`, `Cd`, `sun_hours` and `sun_ratio`. The *Detail* view shows `voxel_size`. Click `building_stats` for the table.
- **Rule check**: turn on the display flag of `PREVIEW_FACADE_POINTS` in 05_ENVELOPE to see the test points. The *Detail* view of `OUT_ENVELOPE` shows how many were tested.
- **Maximum volume**: turn on the display flag of `PREVIEW_VOLUME` in 04_VOLUME to see the voxels before the envelope.
- **Neighbours**: click `OUT_LATTICE` in 07_LATTICE and choose *Points* to see `nb_face`, `nb_moore` and the other attributes.
- **Growth**: click `growth_stats` in 09_GROWTH for the table per function, or `OUT_GROWN` for every voxel. *Colour By* light on CONTROLS shows the light the functions use.
- **Frame the building**: select `09_GROWTH` at `/obj` level and press **F** in the viewport.

---

## Where the data comes from

| Data | Source |
|---|---|
| `schieblock.TIF` | Given by the course (BK7956, TU Delft). AHN (Actueel Hoogtebestand Nederland) ground height, 0.5 m. |
| `3dbag/page_*.json`, `surroundings_3dbag.obj` | [3D BAG](https://3dbag.nl) (TU Delft 3D geoinformation group), LoD 2.2 buildings. |
| `SunEarthTools_AnnualSunPath_2019_1575987141211.csv` | [SunEarthTools](https://www.sunearthtools.com/dp/tools/pos_sun.php?lang=en), annual sun path for Rotterdam (51.93 N, 4.48 E), from the BK solar envelope workshop. |
| Sunlight rule (05_ENVELOPE) | Gemeente Rotterdam, [Afwegingskader bezonning](https://zoek.officielebekendmakingen.nl/gmb-2021-334864.pdf) (2021, Gemeenteblad 2021 nr. 334864). See `docs/constraints.md`. |
| Working area, Biergarten | Kadaster cadastral parcels (BRK, via PDOK) for the plot and the Biergarten; BGT (large-scale topography, via PDOK) for the car ramp and the parking lot. |
| Streets and railway | Drawn by eye on the 3D BAG roofs and checked against the PDOK address points (Locatieserver). |
| `docs/*.png` | Made from the model itself (Houdini viewport, and a plan drawn from its geometry). |
| Growth method (09_GROWTH) | BK7956 workshops: WS5 growing-algorithm template and *Weighted sum vs weighted product* (J. Althuis, 2023), WS6 distance to curves, WS3 normalising with `fit()` and reading CSVs with `tableimport`. |
| `program.csv`, `program_relations.csv` | Our own, from the brief (areas, syllabus pp. 8–9 and the change of 8 Dec 2026). The relations for cinema, roof park, gallery and storage are estimates. |

---

## Known limits

- The height map was placed by matching it with the 3D BAG buildings, not from real location data. It is accurate to about half a metre, which is fine for 3 m voxels.
- A voxel is kept when its **centre** is inside the working area, so the edge of the building is a stair-step line, up to 1.5 m in or out of the outline.
- The 3D BAG buildings only cover about 400 m around the site; further away there is only ground.
- The building holes in the height map are filled with one ground height (the median), not with the height around each building.
- The sunlight rule protects dwellings, and 3D BAG has no use data. The test points therefore treat **every ground-level wall of every neighbouring building as a dwelling facade**, also the walls of offices, sheds and other buildings where nobody lives. "First dwelling floor" is replaced by "wall bottom below 3 m NAP", and the test point is 0.75 m above that bottom, not above a floor.
- A wall gets one test point, in the middle of the wall, and each wall is tested on its own. The rule sums the sun on all facades of one dwelling, so the model is stricter than the rule.
- Inner courtyards (where the rule starts at 10 m) are not treated differently.
- Only the quantitative part of the rule (the hours of sun) is in the model. The weighing of step 3 of the procedure is a decision for people. A neighbour that falls short is not automatically a "no".
- The test distance uses `max_height` (42 m, so 126 m), not the height that is really built after the envelope.
- The voxels to remove are chosen greedily (always the cheapest point to fix first). This is our own method: it removes enough voxels, but not always the smallest number.
- The envelope can leave a few voxels with no face neighbour (floating). Growth through face neighbours never reaches them.
- The envelope tests 21 Sep. The sun score uses the days on CONTROLS (19 Feb by default) and ignores shadows from our own voxels.
- The neighbour lists of 07_LATTICE are point numbers. They are only right while nothing deletes or reorders points after `OUT_LATTICE`. Check `vid` against `@ptnum`.
- The growth takes the best neighbour of every starting point, one step at a time (the WS5 method). It does not look ahead. A boxed-in starting point starts a new part elsewhere, so a function can end up in several pieces, and it still stops short when the building is full.
- `light` in 09 is an estimate: the sun from outside (05) times the distance to the facade. It does not trace rays through our own building.
- The train noise is a simple line-source formula from the drawn centre line, not a noise map.
- Zoning, height limits, aviation, railway and wind rules are written down in `docs/constraints.md`, but they are **not enforced** in the model. The default height of 42 m is within the 39–45 m that the zoning plan gives for the spoorstrook (see section 3 there).
