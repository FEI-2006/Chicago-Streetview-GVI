# Chicago Street-View GVI Dataset

Point-level and image-level street-view **Green View Index (GVI)** records for Chicago, Illinois, organized in 1-km grid cells: one Excel workbook per grid, 683 workbooks in total.

These are the per-grid records used in the manuscript

> *Sampling and aggregation change which areas are flagged for low street greenery: A case study of Chicago* (manuscript prepared for *Applied Geography*).

The manuscript uses the records to test how the sample size, the spatial sampling design, and the aggregation rule change which grids are flagged as having low visible greenery. The repository contains the GVI records only. It does **not** redistribute the Google Street View images; access to them remains subject to the provider's terms.

## Dataset at a glance

All counts below are computed from the workbooks in this repository and match Table 1 of the manuscript.

| Item | Value |
|---|---|
| Grids (workbooks) | 683 square cells, 1 km × 1 km, WGS 84 / UTM zone 16N (EPSG:32616) |
| Requested sampling points | 158,504 (road-based, nominal 50-m spacing) |
| Complete points (all four directions processed) | 139,073 |
| Directional images at complete points | 556,292 (headings 0°, 90°, 180°, 270°; pitch 0°; 90° field of view) |
| Image sizes | 268,064 at 640 × 640 px; 288,228 at 512 × 512 px |
| Capture months | May 2017 to October 2026, May–October only |
| Distinct panorama IDs at complete points | 129,579 (some requested points share a panorama) |
| Grids with ≥ 100 / 1–99 / 0 complete points | 506 / 161 / 16 |
| Complete points in the 506 grids with ≥ 100 | 132,778 |
| Grids with ≥ 50 / ≥ 20 complete points | 562 / 613 |

The 506 grids with at least 100 complete points form the main analysis cohort of the manuscript; the grids with at least 50 and at least 20 complete points form its sensitivity cohorts.

## Files

Workbooks are named `UTM16N_<easting>_<northing>.xlsx`, where easting and northing are the coordinates (EPSG:32616, metres) of the southwest corner of the 1-km cell. Points are assigned to the full square cell; the cells are not clipped to the city boundary.

Each workbook has three worksheets.

**`Images`**: one row per requested direction of every sampling point (four rows per point).

| Column | Content |
|---|---|
| `grid_id`, `point_id`, `heading_deg` | grid, sampling point, and viewing direction (0, 90, 180, 270) |
| `status` | `processed`, `excluded`, or `download_failed_or_missing` |
| `image_gvi` | vegetation pixels / all pixels of the image (ratio 0–1; blank if not processed) |
| `capture_month` | capture month of the panorama (`YYYY-MM`), not the download date |
| `download_time`, `download_time_raw` | download time as recorded |
| `longitude`, `latitude` | requested sampling coordinates (WGS 84), not verified camera positions |
| `road_id`, `pano_id` | road segment of the sampling point and panorama identifier |
| `reason` | reason for exclusion or failure (see below) |
| `filename`, `file_bytes`, `sha256` | name, size, and SHA-256 hash of the image file that was processed (images are not included) |
| `pixel_count`, `vegetation_pixel_count` | pixel counts behind `image_gvi` |
| `model`, `model_validation` | segmentation checkpoint and validation note |
| `gvi_calculated_at_utc` | time of the GVI calculation |
| `pitch_deg`, `fov_deg`, `width_px`, `height_px` | view parameters and image size |

**`Points`**: one row per sampling point: `point_id`, `longitude`, `latitude`, `road_id`, `processed_headings` (0–4), `point_gvi` (mean of the four directional GVIs; blank unless all four are processed), and `status` (`complete`, `incomplete`, or `excluded`).

**`Summary`**: grid identifier, planned sampling points and heading records, images with GVI, unresolved headings, complete four-heading points, the GVI of the available complete points, and processing notes (model, vegetation classes, image selection, coordinates, missing values, sources). The `Status` field is a processing status: it is `complete` when no heading of the grid is unresolved (319 workbooks) and `incomplete` otherwise (364 workbooks). The manuscript does not use this field; it uses the point-level definition of a complete point given below.

The workbooks were produced in two processing batches, which the `Summary` notes describe. In 281 workbooks, images were taken from panorama metadata returned for May–October 2017–2026 (all 640 × 640 px). In 402 workbooks, the latest dated panorama candidate in May–October 2017–2026 was used, with the projection recorded as PR3D and headings relative to the panorama (attitude-corrected, not absolute compass directions); these workbooks contain both 512 × 512 and 640 × 640 px images. The `Sources` note records the source files on the processing computer and is kept for provenance only.

Image status in all workbooks: 556,292 processed (all at complete points), 57,232 excluded, 20,492 download failed or missing. Point status: 139,073 complete, 5,123 incomplete, 14,308 excluded. Exclusion and failure reasons (`reason`, rows):

| `reason` | Meaning | Rows |
|---|---|---|
| `outside_2017_2026_May_Oct` | capture month outside May–October 2017–2026 | 43,164 |
| `no_summer_image_2017_2026` | no summer image in 2017–2026 | 8,888 |
| `ZERO_RESULTS` | no panorama returned for the location | 5,180 |
| `指定日期条件下无匹配街景` | no matching street view under the date condition | 12,208 |
| `覆盖瓦片50米内未找到街景 panoid` | no panorama ID found within 50 m | 7,580 |
| `稳定瓦片全缺` | all image tiles missing | 416 |
| `限流待恢复：瓦片限流[HTTP 403]` | rate-limited (HTTP 403), pending retry | 264 |
| `同出口403全图panoid封锁，等待出口IP变化后重试` | panorama ID blocked (HTTP 403) for the exit IP, to be retried after the IP changes | 24 |

## GVI definition

* Vegetation was predicted with the pretrained Mask2Former checkpoint `facebook/mask2former-swin-tiny-ade-semantic` (Swin-T, ADE20K semantic segmentation), without fine-tuning on Chicago imagery. The predictions have **not** been validated against manual annotations for Chicago.
* Vegetation = six ADE20K classes: tree, grass, plant, field, flower, and palm (zero-based class IDs 4, 9, 17, 29, 66, and 72).
* **Image GVI** = predicted vegetation pixels / all pixels of the image, computed at the image's original size.
* **Point GVI** = arithmetic mean of the four directional image GVIs, so each direction has equal weight regardless of image size.
* **Grid GVI (reference)** = arithmetic mean of the point GVIs of the complete points in the grid.

GVI values are stored as ratios from 0 to 1; some cells are formatted to display them as percentages.

## Using the data

* A blank GVI means that no result is available; it is not zero. A numeric zero is a measured value.
* Use point-level completeness (`processed_headings == 4` and a non-blank `point_gvi`) to select complete points.
* Coordinates are the requested sampling locations. Different sampling points can share a panorama (`pano_id`); the manuscript keeps them rather than deduplicating.
* The records describe visible greenery in this image archive under this model and weighting convention; they are not an independent measure of vegetation.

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

Output: `683 grids; 139073 complete points` and `506 main-cohort grids; mean reference GVI = 22.199%`, the values reported in the manuscript (the 22.199% is an equal-weight mean over the 506 grids, not a citywide population- or area-weighted mean).

## Download

Select **Code → Download ZIP** to download all workbooks, or open a workbook and select **Download raw file**.

## Citation

Please cite the manuscript above when using these data; the full reference will be added on publication.
