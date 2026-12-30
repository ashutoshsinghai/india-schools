# MEGHALAYA

School-level data for **MEGHALAYA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 12 | 15,702 | 20 (0.13%) | 1.5 MB |

## Download

```bash
curl -L -o meghalaya.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/meghalaya.zip
unzip meghalaya.zip
```

After unzipping:

```
meghalaya/
  east-garo-hills.json   # 806 schools
  east-jaintia-hills.json   # 728 schools
  east-khasi-hills.json   # 3,054 schools
  … (9 more district files)
```

**SHA-256:** `516cbbeaf8116bde5c2a3780d58be119f2aae119eabd904f5f490cf82120a09b`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| EAST KHASI HILLS (`east-khasi-hills.json`) | 3,054 | 0 (0.0%) |
| WEST GARO HILLS (`west-garo-hills.json`) | 2,491 | 2 (0.1%) |
| RI BHOI (`ri-bhoi.json`) | 1,375 | 0 (0.0%) |
| WEST JAINTIA HILLS (`west-jaintia-hills.json`) | 1,305 | 0 (0.0%) |
| WEST KHASI HILLS (`west-khasi-hills.json`) | 1,257 | 0 (0.0%) |
| SOUTH GARO HILLS (`south-garo-hills.json`) | 1,131 | 0 (0.0%) |
| SOUTH WEST KHASI HILLS (`south-west-khasi-hills.json`) | 1,065 | 0 (0.0%) |
| NORTH GARO HILLS (`north-garo-hills.json`) | 916 | 3 (0.3%) |
| SOUTH WEST GARO HILLS (`south-west-garo-hills.json`) | 889 | 0 (0.0%) |
| EAST GARO HILLS (`east-garo-hills.json`) | 806 | 7 (0.9%) |
| EAST JAINTIA HILLS (`east-jaintia-hills.json`) | 728 | 4 (0.5%) |
| EASTERN WEST KHASI HILLS (`eastern-west-khasi-hills.json`) | 685 | 4 (0.6%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).