# GOA

School-level data for **GOA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 3 | 1,511 | 653 (43.22%) | 0.2 MB |

## Download

```bash
curl -L -o goa.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/goa.zip
unzip goa.zip
```

After unzipping:

```
goa/
  kushavati.json   # 258 schools
  north-goa.json   # 749 schools
  south-goa.json   # 504 schools
```

**SHA-256:** `c715e2409044bdea6fab0b3591924a4c48b6a126ee6ea567f820c9141af2cf0e`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| NORTH GOA (`north-goa.json`) | 749 | 369 (49.3%) |
| SOUTH GOA (`south-goa.json`) | 504 | 126 (25.0%) |
| KUSHAVATI (`kushavati.json`) | 258 | 158 (61.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).