# Constraints and numbers

Numbers and constraints for the building model at Schiestraat 11, Rotterdam. Every item here comes from the course brief or from a cited document. Our own choices are listed separately in section 4.

How to read it:

- Section 1 is the course brief. The brief is the assignment, so these are requirements.
- Section 2 is the sunlight rule. The model implements it.
- Section 3 is zoning and other regulation. It is documented, **not enforced in the model**.
- The brief numbers may change during the course. Keep them as parameters, not hard-coded values.

---

## 1. Brief requirements

Source: course brief, TU Delft BK7956, 2026, pp. 8-9.

### Site

| Item | Requirement |
|---|---|
| Address | Schiestraat 11, Rotterdam (51.9257613, 4.4748983), next to the Schieblock |
| Railway | Runs along the north side of the site, to Rotterdam Centraal |
| Plot | About 8,000 m2, excluding the Biergarten |
| Keep clear | The Biergarten stays intact. Brief change (8 Dec 2026): it must get as much sun as possible May–Sep. In the model: box `04_VOLUME/protect_biergarten` (Kadaster S 4353 + S 4375, about 1,065 m²) and the Biergarten cut in `05_ENVELOPE` (`bier_sun_kept`, default: it keeps 90 % of its sun) |
| Keep clear | Truck access to the back of the Schieblock stays open |

Working area in this repo: 8,437 m2. It is built from the Kadaster parcels (about 8,266 m2, without the Biergarten) plus the low building by the tracks. Source: Kadaster BRK via PDOK, see the README.

Existing structures on the plot, protected in the model with boxes (source: BGT via PDOK, 3D BAG):

| Structure | Data |
|---|---|
| Car ramp | BGT, raised road. Real height is not in the data |
| Surface parking | BGT, parking bays |
| Kiosk | 3D BAG, 2.6 m high |
| Building by the tracks | 3D BAG, built 1950, 3.3 m high |

### Housing (primary program)

| Group | Minimum units | Size rules | Extra |
|---|---|---|---|
| Students | 400 | Self-contained studio of at least 25 m2 (own bathroom and kitchen), or a shared unit of up to 8 students with at least 25 m2 per student | |
| Elderly | 200 | 50-80 m2, single level. Split into an independent-living block and an assisted-living block | Assisted block links strongly to care and physio. All units reachable by elevator and wheelchair. Every unit has a sunny exterior space of at least 5 m2 (balcony or garden) |
| Starters | 200 | Couples or small families. The brief gives no size | |

General housing rules:

- More dwellings is better, as long as the rules hold.
- Every dwelling has windows with daylight.
- Any dwelling over 40 m2 needs at least 5 m2 of outdoor space. This covers all elderly units, most starter units and shared student units.
- Encourage positive interaction between the groups (helping each other, shared activities). Design for each group's specific needs.

### Other program

- At least 4 elements. There is no maximum.
- Examples in the brief: care centre, gym/sports, supermarket, arcade, co-working, gallery, cafe, restaurant.
- Place each one relative to the surroundings and to the other elements.

### Parking

| Type | Ratio |
|---|---|
| Resident bikes | 1.2 spaces per resident |
| Resident cars | 0.8 spaces per "appropriate dwelling" |
| Public bikes | 10 spaces per 200 m2 of other program |
| Public cars | 4 spaces per 200 m2 of other program |

Resident parking must be secure and residents-only.

Open question for the tutors: the brief does not define "appropriate dwelling". The car count depends on it.

### Greenery, water, solar

| Topic | Requirement |
|---|---|
| Greenery | Equal to the plot area (about 8,000 m2). Green roofs, green facades, terraces and so on |
| Rainwater | Collect and store the site's rain, ideally the neighbourhood's too. Reuse part of it in the building |
| Solar power | Enough to light the public spaces |

### Social control

- Public spaces (courtyards, corridors) must be visible from several dwellings.
- No blind facades on the ground floor.

### Design goals

- Minimise blocking sunlight on the neighbours (the solar envelope).
- Minimise noise (the railway).
- Maximise social integration.
- Balance privacy and community.
- Avoid wind problems.
- Keep the Biergarten.
- Keep truck access behind the Schieblock.

### Access

On foot, by (fat) bike or scooter, and by car. Connect to the existing roads, bike paths and public transport.

---

## 2. Sunlight rule used by the model

Source: Gemeente Rotterdam, "Afwegingskader bezonning" (2021), Gemeenteblad 2021 nr. 334864, 27 Sep 2021. Read from the primary document.
https://zoek.officielebekendmakingen.nl/gmb-2021-334864.pdf

### The rule

| Item | Content |
|---|---|
| When it applies | Only when the new building is taller than 1.5 times the average height of its surroundings, measured within a radius equal to the building height. In inner courtyards it applies from 10 m |
| Test day | 21 September, sunrise to sunset. Follows the 21 Mar - 21 Sep period in Rotterdam's high-rise policy |
| Norm | Neighbouring dwellings keep at least 2 hours of sun. Based on the "light" TNO norm |
| Where measured | First dwelling floor of a neighbour, middle of the outer facade, 0.75 m above the floor. Sun on all facades of that dwelling with windows is summed |
| Distance limit | Neighbours up to 3 times the new building's height, at most 500 m |
| Procedure | 3 steps. Steps 1-2 are quantitative. Step 3 is a qualitative weighing (densification, proportionality, typology). Falling short is not automatically fatal |

Background:

- The TNO norm is a national guideline from around 1960 (IPLO, https://iplo.nl/thema/licht/bezonning/). The light norm is at least 2 possible sun hours per day, 19 Feb to 21 Oct. The strict norm is at least 3 hours, 21 Jan to 22 Nov. It is measured at the middle of the inside window sill, and the hours need not be consecutive.
- It is a guideline, not law, and not in the Bouwbesluit/Bbl. Municipalities have room to weigh it. Court rulings on this were not read in full.
- The 150 m in Rotterdam's Hoogbouwvisie is a maximum building height, not a shadow distance. The shadow distance is the 3x / 500 m limit above.

### How the model implements it

The steps are in `05_ENVELOPE`. The settings are in `CONTROLS > 05 Envelope`.

1. `surrounding_height` checks whether the rule applies: our height compared with the footprint-weighted average height of the existing buildings within 1× our height (buildings as high or higher are left out, as the rule says). At 42 m the average is 14.2 m, so the rule applies (above 21.4 m).
2. `neighbour_facade_points` puts one test point on each ground-level neighbour wall: middle of the wall, 0.75 m above the ground from 3D BAG (maaiveld). Party walls, walls on our own plot and walls beyond the distance limit are skipped.
3. `rule_day_sun` samples the sun on the test day every `rule_step_minutes`, and `facade_sun_hours` checks for each step whether the point gets sun without our building (sun in front of the wall, not blocked by neighbours) and which of our voxels block it. Hours are summed, not required to be consecutive, as in the rule.
4. `choose_voxels_to_remove` (Python) repeatedly fixes the test point that is cheapest to fix (fewest blocking voxels), until every point keeps `rule_hours` of sun, or loses less than `rule_max_loss` of the sun it had (Step 2 of the rule).

### CONTROLS parameters

| Parameter | Default | Meaning | Rule source |
|---|---|---|---|
| `rule_day` | 264 | Day of year, 21 September | Test day |
| `rule_hours` | 2 | Hours of sun a neighbour must keep | Norm |
| `rule_max_loss` | 15 % | A point below the norm is still accepted if it loses less than this share of its sun | Step 2 |
| `rule_height_factor` | 1.5 | The rule applies when we are taller than this times the surrounding height | When it applies |
| `rule_surround_radius` | 1 | Radius for the surrounding height, times our height | When it applies |
| `rule_distance_factor` | 3 | Distance limit, times our building height | Distance limit |
| `rule_max_distance` | 500 m | Hard cap on the distance | Distance limit |
| `rule_step_minutes` | 10 | Time step for sampling the sun | Model setting |
| `rule_ground_tolerance` | 0.1 m | How close a wall base must be to the ground to count as ground level | Model setting |
| `rule_min_wall_width` | 2 m | Walls narrower than this get no test point | Model setting |

Check `CONTROLS` for any setting not listed here.

---

## 3. Site regulations (documented, not enforced in the model)

Nothing in this section limits the model today. Several items conflict with the brief. See "Open questions for the tutors" at the end of the section.

Status labels: verified, partly verified, not confirmed. Items marked "inference" are not source text.

### Which plan applies

- Most likely the bestemmingsplan "Schiekadeblok" (NL.IMRO.0599.BP1108Schiekadebl-va01, Rotterdam 2022). The "Rotterdam Central District" plan says Schiekadeblok gets its own plan.
- Since 1 Jan 2024 such plans are, as far as we know, part of Rotterdam's omgevingsplan "van rechtswege". Not verified.
- Not confirmed: which designation our exact parcel has on the map (verbeelding). Check it in the plan viewer (ruimtelijkeplannen.nl or the omgevingsloket) before using any number below as a hard constraint.

### 3.1 Height and zoning (partly verified)

Hoogbouwvisie 2019, as quoted in the Schiekadeblok toelichting, section 2.3.6:

| Item | Value |
|---|---|
| High-rise zone | Centraal Station to the Wilhelminapier, including Pompenburg. Buildings up to 250 m |
| "Hoogbouw" | More than 70 m |
| Tower coverage | Above the "Rotterdamse laag" (about 15-30 m), a tower covers at most 50% of its podium. Only applies to high-rise |
| Tower diagonal | At most 56 m. For 70-150 m buildings, at most 42 m from 70 m up |
| Wind | An orienting wind study is mandatory early in the design |

Schiekadeblok plan:

| Item | Value |
|---|---|
| Towers | Schieblocktoren up to 200 m. Perrontoren up to 70 m |
| Dwellings | At most 650 in the plan area |
| Provenierswijk sunlight rule | At most 1 hour of extra shadow, 21 Mar - 23 Sep, measured at 0.75 m (from the 2007 urban plan). A second sun rule, specific to this area, next to the city-wide one in section 2 |

Spoorstrook (likely "Gemengd-5", art. 8, probably our plot):

| Item | Value |
|---|---|
| Max height | "45 and 39 meter" (toelichting section 6.9). The article refers to the map value |
| Plinth | Ground and first floor mixed use. Offices only above (max 39,000 m2) |
| Dwellings | Not allowed (art. 8.1) |
| Facade line | Mandatory ("gevellijn"). Overbuilding allowed from 9 m. Cantilevers from 9 m or 15 m |
| Calamity route | 4.2 m high by 3.5 m wide, kept clear |
| Underground parking | Up to 9,000 m2 |

### 3.2 Aviation (partly verified)

Source: Luchthavenbesluit Rotterdam The Hague, annex "Obstakelvlakken en beperkingengebieden" (To70 for IenW, 3 Oct 2023; published 20 Mar 2026 as Bijlage 25).

- Reference altitude: -4.4 m NAP.
- Inner horizontal surface: +45 m, so about 40.6 m NAP, within 4,000 m of the runway.
- Conical surface: rises 5% from +45 m to +145 m.
- No binding cap at our site is confirmed. Check the RVO Luchtvaartbeperkingenkaart for the value.
- Not confirmed, inference: our site is about 4.2 km from the runway. That would put it in the conical zone with a limit of about 49 m NAP. The Schiekadeblok plan does not mention aviation.

### 3.3 Railway (partly verified)

| Item | Value |
|---|---|
| Protection zone | 6 m from the toe of the track embankment. Building there needs a Spoorwegwet permit from ProRail |
| Plan art. 16 | "vrijwaringszone - spoor" has a no-build rule. The plan itself notes the zone is missing from its map |
| Basisnet | The PR 10^-6 risk contour is at most 7 m from the track centre |
| Plasbrand zone | Within 30 m of the track, up to at least 30 m height: extra structural rules, and at least one exit facing away from the track |
| Toxic release | Within 120 m of the track (art. 18.1.1): a central ventilation system that can be shut off and leak-tight openings, or a temporary refuge |
| Noise, plan | Old Wet geluidhinder values: 55 dB preferred, 68 dB maximum |
| Noise, Bkl | Standard value 55 dB Lden. The limit is reported as either 65 or 70 dB Lden. Not confirmed which. See Bkl art. 5.78 and following on wetten.overheid.nl |

### 3.4 Wind (verified)

- NEN 8100 is a private standard, not designated in the Omgevingswet. Rotterdam requires a wind study.
- A detailed study (CFD or wind tunnel) is needed from 30 m height.
- Nuisance threshold: 5 m/s hourly mean. Danger threshold: reportedly 15 m/s (one secondary source).

### 3.5 Building code, Bbl (partly verified, secondary sources)

| Item | Value |
|---|---|
| Daylight | Equivalent daylight area of at least 10% of the floor area of each verblijfsgebied, and at least 0.5 m2 per room (art. 4.147; NEN 2057 / NEN-EN 17037) |
| Escape routes | About 30 m maximum walking distance |
| Lift | Required when a verblijfsgebied floor is above 12.5 m (art. 4.189). Space for a lift shaft is needed above 3 m (art. 4.182) |
| Outdoor space | No minimum found |

### 3.6 Parking policy (not confirmed)

The plan cites the "Beleidsregeling Parkeernormen auto en fiets gemeente Rotterdam 2022" with an area map, but gives no numbers. The brief's own ratios (section 1) apply.

### Open questions for the tutors

1. **Use.** The zoning plan does not allow dwellings on the spoorstrook (art. 8.1). The brief asks for housing. How should we treat this, for example as a plan change we assume?
2. **Height.** The plan gives 39-45 m on the spoorstrook. Aviation may limit the site (not confirmed). The Hoogbouwvisie allows up to 250 m in this zone. The model uses 42 m (14 floors), within the plan value. Is that the height we should design to?

---

## 4. Model assumptions (not fact-based)

These are team choices or approximations. They have no source. Change them freely, but know they are not requirements.

| Assumption | Value | Note |
|---|---|---|
| Max building height | 42 m (14 floors) | Team choice, from the scenario study in the README ("Why 14 floors") |
| Voxel size | 3 m | About one storey |
| Grid angle | 17.5 degrees | Follows the streets south of the site |
| Parking levels | 1 bike level, 2 car levels, under ground | Team choice |
| Area per bike space | 0.95 m2 | Rough gross area incl. aisles |
| Area per car space | 30 m2 | Rough gross area incl. aisles and ramps |
| Starter unit size | 50-75 m2 | The brief gives none |
| Protection box heights | Ramp 12 m, parking 9 m, kiosk 3 m, track building 6 m | Chosen to leave room over each structure |
| Facade test points | Every ground-level neighbour wall counts as a dwelling facade | 3D BAG has no use data |
| Ground-level wall | Wall base within 0.1 m of the 3D BAG ground | Stand-in for "first dwelling floor" (3D BAG has no floor data) |
| Minimum wall width | 2 m (`rule_min_wall_width`) | Filters out slivers |
| Per facade, not per dwelling | Each wall is tested on its own | The rule sums all facades of one dwelling, so we are stricter |
| Voxel removal | Greedy: give back the hours blocked by the fewest voxels | Our own method |
| Derived areas, counts | GFA estimates, voxel counts, resident numbers | Not in the brief |

---

## 5. References

Course

- Course brief and syllabus, TU Delft BK7956, 2026, pp. 8-9.

Sunlight

- Afwegingskader bezonning, Gemeenteblad 2021 nr. 334864: https://zoek.officielebekendmakingen.nl/gmb-2021-334864.pdf
- IPLO, bezonning (TNO norm): https://iplo.nl/thema/licht/bezonning/

Plans and regulations

- Schiekadeblok toelichting: https://www.ruimtelijkeplannen.nl/documents/NL.IMRO.0599.BP1108Schiekadebl-va01/t_NL.IMRO.0599.BP1108Schiekadebl-va01.html
- Schiekadeblok regels (art. 8, 16, 18): https://www.ruimtelijkeplannen.nl/documents/NL.IMRO.0599.BP1108Schiekadebl-va01/r_NL.IMRO.0599.BP1108Schiekadebl-va01.html
- Peutz, Windklimaatonderzoek Schiekadeblok, 2021: https://ruimtelijkeplannen.nl/documents/NL.IMRO.0599.BP1108Schiekadebl-va01/b_NL.IMRO.0599.BP1108Schiekadebl-va01_tb13.pdf
- Rotterdam Central District plan: https://www.ruimtelijkeplannen.nl/documents/NL.IMRO.0599.BP1033CentralDist-va01/vb_NL.IMRO.0599.BP1033CentralDist-va01.pdf
- Hoogbouwvisie 2019: https://repository.officiele-overheidspublicaties.nl/externebijlagen/exb-2020-2360/1/bijlage/exb-2020-2360.pdf
- Luchthavenbesluit obstakelvlakken (Bijlage 25): https://open.overheid.nl/documenten/26b01c98-308c-4a50-a272-108d8a11dc34/file
- IPLO, daylight (Bbl): https://iplo.nl/regelgeving/regels-voor-activiteiten/technische-bouwactiviteit/nieuwbouw/rijksregels/daglichttoetreding/
- IPLO, lift (Bbl): https://iplo.nl/regelgeving/regels-voor-activiteiten/technische-bouwactiviteit/nieuwbouw/rijksregels/lift-liftkooi/

Data

- Kadaster BRK and BGT via PDOK (plot outline, ramp, parking); 3D BAG, https://3dbag.nl (kiosk and track building heights). See the README, "Where the data comes from".
