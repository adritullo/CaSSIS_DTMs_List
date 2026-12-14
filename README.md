# CaSSIS stereo DTMs - catalog

Digital terrain models of Mars produced from CaSSIS (ExoMars Trace Gas Orbiter) stereo pairs
with the INAF-OAPd stereo pipeline. This repository lists them; it is updated automatically
every time a block of new DTMs is published (commit message `Block NNNN: +n DTMs - Total N`).
Do not edit the catalog files by hand: they are regenerated in full at each update.

## Files

| File | Content |
|---|---|
| `catalog.csv` | one row per DTM, sorted by ID |
| `footprints.geojson` | the same rows with the DTM footprint polygon (valid-data outline) |
| `shp/cassis_dtm_footprints.*` | the same as a shapefile |

## Columns

| Column (shapefile name) | Meaning |
|---|---|
| `ID` | CaSSIS stereo acquisition ID `MYyy_oooooo_lat_n` |
| `product` | product name suffix: `OAPd-03-01` (current pipeline) or earlier `OPD-xx-xx` |
| `lat_c`, `lon_c` | footprint centre, degrees |
| `lat_min` ... `lon_max` | footprint bounding box, degrees |
| `colors` | orthoimages delivered with the DTM (`PAN`, `RED`, `NPB`, `BRG`, ...) |
| `elev_min`, `elev_max` | elevation range, metres, relative to the Mars areoid (the vertical datum of the HRSC-MOLA blended DEM the DTMs are referenced to) |
| `res_m` | DTM grid spacing, metres |
| `acq_time` | acquisition start time, UTC |
| `mtp` | Medium Term Plan of the acquisition |
| `pipeline_rev` (`pipe_rev`) | pipeline revision that produced the DTM (earlier products: `R1`/`R2`) |
| `processed_utc` (`proc_utc`) | when the DTM was produced, UTC |
| `url` | download link (empty for now) |

## Coordinates

- Horizontal: Mars 2000 sphere (R = 3396190 m), planetocentric latitude,
  **longitude -180 .. +180 east** (`IAU_2015:49900`; the shapefile `.prj` carries the same
  definition).
- Vertical: heights relative to the Mars areoid, as in the HRSC-MOLA blended DEM.
- Footprints crossing the 180 meridian are split into two polygons (MultiPolygon).
- Footprints are simplified outlines of the valid DTM pixels (holes and specks removed).
- DTM rasters themselves use Equidistant Cylindrical projections on the same sphere.
