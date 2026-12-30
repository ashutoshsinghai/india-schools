# NAVODAYA VIDYALAYA SAMITI

School-level data for **NAVODAYA VIDYALAYA SAMITI** — one file per region, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Regions | Schools | With valid lat/lng |
|---:|---:|---:|
| 8 | 570 | 380 (66.67%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this network (3 schools × 3 regions). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `navodaya-vidyalaya-samiti.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/navodaya-vidyalaya-samiti.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o navodaya-vidyalaya-samiti.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/navodaya-vidyalaya-samiti.zip
unzip navodaya-vidyalaya-samiti.zip
```

After unzipping, the tree is:

```
networks/navodaya-vidyalaya-samiti/
  shillong-region.json   # 106 schools
  lucknow-region.json   # 89 schools
  hyderabad-region.json   # 83 schools
  … (5 more files)
```

## Regions in this network

| Region | Schools | With valid lat/lng |
|---|---:|---:|
| SHILLONG REGION (`shillong-region.json`) | 106 | 102 (96.2%) |
| LUCKNOW REGION (`lucknow-region.json`) | 89 | 52 (58.4%) |
| HYDERABAD REGION (`hyderabad-region.json`) | 83 | 75 (90.4%) |
| PATNA REGION (`patna-region.json`) | 83 | 0 (0.0%) |
| JAIPUR REGION (`jaipur-region.json`) | 61 | 61 (100.0%) |
| CHANDIGARH REGION (`chandigarh-region.json`) | 58 | 1 (1.7%) |
| BHOPAL REGION (`bhopal-region.json`) | 54 | 54 (100.0%) |
| PUNE REGION (`pune-region.json`) | 36 | 35 (97.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).