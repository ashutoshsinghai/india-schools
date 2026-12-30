# LADAKH

School-level data for **LADAKH** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 2 | 1,089 | 673 (61.80%) | 0.1 MB |

## Download

```bash
curl -L -o ladakh.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/ladakh.zip
unzip ladakh.zip
```

After unzipping:

```
ladakh/
  kargil.json   # 643 schools
  leh-ladakh.json   # 446 schools
```

**SHA-256:** `2b4d0e786ac715a4f435cd4e139d96ea7e7190e076c01e91391c83ed842959a1`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| KARGIL (`kargil.json`) | 643 | 392 (61.0%) |
| LEH LADAKH (`leh-ladakh.json`) | 446 | 281 (63.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).