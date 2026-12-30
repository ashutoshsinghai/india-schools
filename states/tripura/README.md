# TRIPURA

School-level data for **TRIPURA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 8 | 5,327 | 71 (1.33%) | 0.6 MB |

## Download

```bash
curl -L -o tripura.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/tripura.zip
unzip tripura.zip
```

After unzipping:

```
tripura/
  dhalai.json   # 934 schools
  gomati.json   # 672 schools
  khowai.json   # 550 schools
  … (5 more district files)
```

**SHA-256:** `6ae5c5ff933433060e91a8c52941c2166d63ba3352456a244bc336cc8aeef193`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| DHALAI (`dhalai.json`) | 934 | 0 (0.0%) |
| WEST TRIPURA (`west-tripura.json`) | 767 | 3 (0.4%) |
| SEPAHIJALA (`sepahijala.json`) | 720 | 4 (0.6%) |
| SOUTH TRIPURA (`south-tripura.json`) | 708 | 11 (1.6%) |
| GOMATI (`gomati.json`) | 672 | 0 (0.0%) |
| NORTH TRIPURA (`north-tripura.json`) | 571 | 12 (2.1%) |
| KHOWAI (`khowai.json`) | 550 | 0 (0.0%) |
| UNAKOTI (`unakoti.json`) | 405 | 41 (10.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).