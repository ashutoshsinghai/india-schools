# GOA

School-level data for **GOA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 3 | 1,521 | 661 (43.46%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `goa.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/goa.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o goa.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/goa.zip
unzip goa.zip
```

After unzipping, the tree is:

```
states/goa/
  north-goa.json   # 753 schools
  south-goa.json   # 509 schools
  kushavati.json   # 259 schools
```


> This state's file also includes **10** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| NORTH GOA (`north-goa.json`) | 753 | 372 (49.4%) |
| SOUTH GOA (`south-goa.json`) | 509 | 130 (25.5%) |
| KUSHAVATI (`kushavati.json`) | 259 | 159 (61.4%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).