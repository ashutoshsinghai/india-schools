# PUDUCHERRY

School-level data for **PUDUCHERRY** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 4 | 864 | 772 (89.35%) | 0.1 MB |

## Download

```bash
curl -L -o puducherry.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/puducherry.zip
unzip puducherry.zip
```

After unzipping:

```
puducherry/
  karaikal.json   # 189 schools
  mahe.json   # 34 schools
  pondicherry.json   # 604 schools
  … (1 more district files)
```

**SHA-256:** `7d1475a6c0efe18566dabf0a212ce4a4756896a7ed20e1dad4e604baa9a301d1`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| PONDICHERRY (`pondicherry.json`) | 604 | 535 (88.6%) |
| KARAIKAL (`karaikal.json`) | 189 | 171 (90.5%) |
| YANAM (`yanam.json`) | 37 | 36 (97.3%) |
| MAHE (`mahe.json`) | 34 | 30 (88.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).