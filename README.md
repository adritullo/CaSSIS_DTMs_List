# Catalog of CaSSIS Stereo DTMs of Mars

<p align="center">
  <img src="img/cassis_dtm_3d.png" alt="Perspective view of a CaSSIS digital terrain model draped with its colour orthomosaic" width="100%">
</p>
<p align="center"><em>A CaSSIS DTM draped with its colour orthomosaic, in perspective view.</em></p>

Footprints of the Digital Terrain Models (DTM) and related color orthomosaics of Mars produced
from CaSSIS (ExoMars Trace Gas Orbiter) stereo pairs with the **New INAF-OAPd CaSSIS Stereo
Pipeline**.

The catalog grows automatically: every time a new block of DTMs is published, the files below
are regenerated and committed (`Block NNNN: +n DTMs - Total N`). Products of the current
pipeline pass automatic quality checks before publication. Please do not edit the catalog
files by hand.

## Contents

| File | Content |
|---|---|
| `catalog.csv` | one row per DTM, sorted by ID |
| `footprints.geojson` | the same rows with the DTM footprint polygon |
| `shp/cassis_dtm_footprints.*` | the same as an ESRI shapefile |

## Columns

| Column (shapefile name) | Meaning |
|---|---|
| `ID` | CaSSIS stereo acquisition ID, `MYyy_oooooo_lat_n` |
| `product` | product name suffix: `OAPd-03-01` (current pipeline) or `OPD-xx-xx` (earlier products) |
| `lat_c`, `lon_c` | footprint centre, degrees |
| `lat_min` … `lon_max` | footprint bounding box, degrees |
| `colors` | orthomosaics delivered with the DTM: `PAN` and the colour products (`RED`, `NPB`, `BRG`, …) |
| `elev_min`, `elev_max` | elevation range, metres, relative to the Mars areoid |
| `res_m` | DTM grid spacing, metres |
| `acq_time` | acquisition start time, UTC |
| `mtp` | Medium Term Plan of the acquisition |
| `pipeline_rev` (`pipe_rev`) | `R1`: 3DPD pipeline, products made before August 2026 · `R2`: New INAF-OAPd CaSSIS Stereo Pipeline (`R2-<revision>` for the newest DTMs) |
| `processed_utc` (`proc_utc`) | when the DTM was produced, UTC |
| `url` | download link: empty for now, see [DTM repositories](#dtm-repositories) |

## Coordinates

- **Horizontal:** Mars 2000 sphere (R = 3 396 190 m), planetocentric latitude, longitude
  **−180 … +180 east** (`IAU_2015:49900`; the shapefile `.prj` carries the same definition).
- **Vertical:** heights relative to the Mars areoid, as in the HRSC-MOLA blended DEM the DTMs
  are referenced to.
- Footprints are simplified outlines of the valid DTM pixels; a footprint crossing the 180°
  meridian is split into two polygons (MultiPolygon).
- The DTM rasters themselves use Equidistant Cylindrical projections on the same sphere.

## DTM repositories

For a limited period, all the DTMs listed here are available in a
**[temporary repository](https://drive.google.com/drive/folders/161rMev3tZ8ztS1AciPfVkSucS2dyR865?usp=sharing)**.

DTMs produced before June 2026 can also be explored and downloaded with
**[MATISSE v.2](https://tools.ssdc.asi.it/Matisse/)**, the ASI-SSDC tool; the newer products
are being uploaded.

## How to cite

> A new publication is coming soon — stay tuned!

- Tullo, A., Re, C., Simioni, E., Bertoli, S., La Grassa, R., Cremonese, G., Thomas, N., 2025.
  The Generation of TGO-CaSSIS Stereo Products after six years of scientific mission: The
  Complete Stereo Chain of INAF. *The International Archives of the Photogrammetry, Remote
  Sensing and Spatial Information Sciences* XLVIII-G-2025, 1471–1476.
  [doi:10.5194/isprs-archives-XLVIII-G-2025-1471-2025](https://doi.org/10.5194/isprs-archives-XLVIII-G-2025-1471-2025)
- Re, C., Fennema, A., Simioni, E., Sutton, S., Mège, D., Gwinner, K., Józefowicz, M.,
  Munaretto, G., Pajola, M., Petrella, A., Pommerol, A., Cremonese, G., Thomas, N., 2022.
  CaSSIS-based stereo products for Mars after three years in orbit. *Planetary and Space
  Science* 219, 105515. [doi:10.1016/j.pss.2022.105515](https://doi.org/10.1016/j.pss.2022.105515)
- Simioni, E., Re, C., Mudric, T., Cremonese, G., Tulyakov, S., Petrella, A., Pommerol, A.,
  Thomas, N., 2021. 3DPD: A photogrammetric pipeline for a PUSH frame stereo cameras.
  *Planetary and Space Science* 198, 105165. [doi:10.1016/j.pss.2021.105165](https://doi.org/10.1016/j.pss.2021.105165)

## Licence

The catalog (CSV, GeoJSON and shapefile) is released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Contact

For information and data requests: **Adriano Tullo**, INAF – Astronomical Observatory of Padova,
[adriano.tullo@inaf.it](mailto:adriano.tullo@inaf.it).

## Acknowledgements

This work has been developed under the INAF-OAPd fellowship within the CaSSIS (TGO) and MARSIS
(MEX) projects, under the ASI-INAF agreement n. 2024-40-HH.0.
