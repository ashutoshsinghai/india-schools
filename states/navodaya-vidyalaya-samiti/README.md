# NAVODAYA VIDYALAYA SAMITI

School-level data for **NAVODAYA VIDYALAYA SAMITI** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 8 | 570 | 380 (66.67%) | 0.1 MB |

## Download

```bash
curl -L -o navodaya-vidyalaya-samiti.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/navodaya-vidyalaya-samiti.zip
unzip navodaya-vidyalaya-samiti.zip
```

After unzipping:

```
navodaya-vidyalaya-samiti/
  bhopal-region.json   # 54 schools
  chandigarh-region.json   # 58 schools
  hyderabad-region.json   # 83 schools
  … (5 more district files)
```

**SHA-256:** `c624f25995e1bd321b651345d451a19ce507c2bd63874901a18e0b778069aaee`

## Districts in this file

| District | Schools | With valid lat/lng |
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

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).