# Chicago Street-View Green View Index (GVI) Dataset

Point-level and image-level street-view **Green View Index (GVI)** records for Chicago, Illinois, organized in a grid of 1 km × 1 km cells. There is one Excel workbook per cell (683 workbooks) and one summary table for the whole grid (`grid_summary.csv`).

Every image in the dataset was produced the same way. Each panorama was downloaded with one setting, cut into four 512 × 512 views with one projection, and segmented with one fixed vegetation model. Image size and viewing geometry are therefore the same everywhere in the city.

These are the per-grid records used in the manuscript

> *Sampling and aggregation change which areas are flagged for low street greenery: A case study of Chicago*.

The manuscript uses the records to test how sample size, spatial sampling design and the aggregation rule change which grid cells are flagged as having low visible greenery.

The repository contains GVI records only. It does **not** redistribute Google Street View images; access to them remains subject to the provider's terms.

> **Version note (December 2026).** This release replaces the earlier files, which came from two processing batches with different image sizes (640 × 640 and 512 × 512) and heading conventions. All 683 grid cells were re-downloaded and re-processed with a single uniform workflow. The earlier files remain available in the git history.

## Dataset at a glance

All counts below are computed from the files in this repository and match Table 1 of the manuscript.

| Item | Value |
|---|---|
| Grid cells (workbooks) | 683 square cells, 1 km × 1 km, WGS 84 / UTM zone 16N (EPSG:32616) |
| Requested sampling points | 158,504 (road-based, nominal 50-m spacing) |
| Complete points (all four directions processed) | 148,812 |
| Incomplete points (no panorama in the date window) | 9,692 |
| Directional images at complete points | 595,248 |
| Image geometry | 512 × 512 px, 90° field of view, 0° pitch, headings 0°/90°/180°/270° relative to the panorama |
| Capture months | June 2017 to October 2026, May–October only |
| Distinct panorama IDs at complete points | 138,613 (some requested points share a panorama) |
| Cells with ≥ 100 / 1–99 / 0 complete points | 543 / 133 / 7 |
| Complete points in the 543 cells with ≥ 100 | 143,931 |
| Cells with ≥ 50 / ≥ 20 complete points | 582 / 634 |
| Equal-weight mean reference GVI of the 543 main cells | 21.530% |

The 543 cells with at least 100 complete points form the main analysis cohort of the manuscript. The cells with at least 50 and at least 20 complete points form its sensitivity cohorts.

## How the data were produced

1. **Sampling frame.** Sampling points were placed along the road network at a nominal 50-m spacing and assigned to full 1-km UTM cells (not clipped to the city boundary).
2. **Panorama selection.** For each point, the most recent Google Street View panorama captured in May–October of 2017–2026 was selected. Points with no such panorama are kept in the records as incomplete.
3. **Download.** The full equirectangular panorama was downloaded at zoom level 2.
4. **Projection.** Each panorama was corrected for camera tilt using its own pitch and roll metadata. It was then projected into four perspective views of 512 × 512 px, with a 90° field of view and 0° pitch. The four headings (0°, 90°, 180°, 270°) are relative to the panorama and correspond to the forward, right, rear and left views of the capture vehicle; they are **not** compass bearings. The panorama's own compass heading is stored in `pano_heading_deg`.
5. **Segmentation.** Every view was segmented with the same pretrained model at its native 512 × 512 resolution (see *GVI definition*).
6. **Records.** Image results were joined back to the sampling points and written to one workbook per cell. SHA-256 hashes of the processed image files are recorded for provenance.

## Files

| File | Content |
|---|---|
| `UTM16N_<easting>_<northing>.xlsx` | one workbook per cell; easting and northing are the EPSG:32616 coordinates (metres) of the cell's southwest corner |
| `grid_summary.csv` | one row per cell: planned and complete points, reference GVI, capture-month range, cohort flags |

Seven cells (for example `UTM16N_423000_4647000`) have no panorama in the date window. Their workbooks list the planned points, but no GVI values.

### Workbook sheets

**`Images`**: one row per requested direction of every sampling point (four rows per point).

| Column | Content |
|---|---|
| `grid_id`, `point_id`, `heading_deg` | cell, sampling point, and viewing direction (0, 90, 180, 270; relative to the panorama) |
| `status` | `processed` or `unresolved` |
| `image_gvi` | vegetation pixels / all pixels of the image (ratio 0–1; blank if not processed) |
| `capture_month` | capture month of the panorama (`YYYY-MM`), not the download date |
| `longitude`, `latitude` | requested sampling coordinates (WGS 84), not verified camera positions |
| `road_id`, `pano_id` | road segment of the sampling point and panorama identifier |
| `reason` | why a direction is unresolved (`no_panorama_in_date_window`) |
| `filename`, `sha256` | name and SHA-256 hash of the processed image file (images are not included) |
| `pixel_count`, `vegetation_pixel_count` | pixel counts behind `image_gvi` (512 × 512 = 262,144 pixels) |
| `model` | segmentation checkpoint |
| `pitch_deg`, `fov_deg`, `width_px`, `height_px` | view parameters and image size (0, 90, 512, 512) |
| `pano_heading_deg` | compass heading of the panorama's forward direction, from its metadata |
| `gvi_calculated_at_utc` | time of the GVI calculation |

**`Points`**: one row per sampling point.

| Column | Content |
|---|---|
| `point_id`, `longitude`, `latitude`, `road_id` | sampling point and its requested location |
| `processed_headings` | number of processed directions (0–4) |
| `point_gvi` | mean of the four directional GVIs; blank unless all four are processed |
| `status` | `complete` or `incomplete` |

**`Summary`**: cell identifier, planned sampling points, complete four-heading points, image source and projection, segmentation model, and vegetation classes.

### `grid_summary.csv`

| Column | Content |
|---|---|
| `grid_id`, `sw_easting_m`, `sw_northing_m` | cell and its southwest corner (EPSG:32616) |
| `planned_points`, `complete_points` | requested and complete sampling points |
| `reference_gvi` | arithmetic mean of the complete-point GVIs (ratio 0–1, rounded to six decimals; blank if none) |
| `first_capture_month`, `last_capture_month` | range of capture months of the processed images |
| `main_cohort_ge100`, `cohort_ge50`, `cohort_ge20` | 1 if the cell has at least 100, 50 or 20 complete points |

## GVI definition

* Vegetation was predicted with the pretrained Mask2Former checkpoint `facebook/mask2former-swin-tiny-ade-semantic` (Swin-T, ADE20K semantic segmentation), without fine-tuning on Chicago imagery. The predictions have **not** been validated against manual annotations for Chicago.
* Vegetation = six ADE20K classes: tree, grass, plant, field, flower and palm (zero-based class IDs 4, 9, 17, 29, 66 and 72).
* **Image GVI** = predicted vegetation pixels / all pixels of the 512 × 512 image.
* **Point GVI** = arithmetic mean of the four directional image GVIs.
* **Grid GVI (reference)** = arithmetic mean of the point GVIs of all complete points in the cell.

GVI values are stored as ratios from 0 to 1.

## Using the data

* A blank GVI means that no result is available; it is not zero. A numeric zero is a measured value.
* Use point-level completeness (`processed_headings == 4` and a non-blank `point_gvi`) to select complete points.
* Coordinates are the requested sampling locations. Different sampling points can share a panorama (`pano_id`). The manuscript keeps them rather than deduplicating them.
* Because headings follow each panorama, the four views at a point face along and across the street rather than north, east, south and west.
* The records describe visible greenery in this image archive under this model and weighting convention; they are not an independent measure of vegetation cover.

The following script rebuilds the reference grid GVI and the main cohort of the manuscript (Python with pandas and openpyxl; run it in the repository folder):

```python
import glob
import pandas as pd

rows = []
for path in sorted(glob.glob("UTM16N_*.xlsx")):
    pts = pd.read_excel(path, sheet_name="Points")
    done = pts[(pts["processed_headings"] == 4) & pts["point_gvi"].notna()]
    rows.append({"grid": path[:-5], "complete_points": len(done), "reference_gvi": done["point_gvi"].mean()})

grids = pd.DataFrame(rows)
main = grids[grids["complete_points"] >= 100]
print(len(grids), "grids;", int(grids["complete_points"].sum()), "complete points")
print(len(main), "main-cohort grids; mean reference GVI = %.3f%%" % (100 * main["reference_gvi"].mean()))
```

Output: `683 grids; 148812 complete points` and `543 main-cohort grids; mean reference GVI = 21.530%`, the values reported in the manuscript. The 21.530% is an equal-weight mean over the 543 cells, not a citywide population- or area-weighted mean.

For a quick look without opening the workbooks, `grid_summary.csv` holds the same per-cell values:

```python
import pandas as pd

grids = pd.read_csv("grid_summary.csv")
print(grids.loc[grids["main_cohort_ge100"] == 1, "reference_gvi"].mean())  # about 0.2153
```

## Download

Select **Code → Download ZIP** to download all files, or open a workbook and select **Download raw file**.

## Citation

Please cite the manuscript above when using these data; the full reference will be added on publication.
