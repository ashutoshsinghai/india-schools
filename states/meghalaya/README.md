# MEGHALAYA

School-level data for **MEGHALAYA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 12 | 15,723 | 39 (0.25%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `meghalaya.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/meghalaya.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o meghalaya.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/meghalaya.zip
unzip meghalaya.zip
```

After unzipping, the tree is:

```
states/meghalaya/
  east-khasi-hills.json   # 3,062 schools
  west-garo-hills.json   # 2,494 schools
  ri-bhoi.json   # 1,378 schools
  … (9 more files)
```


> This state's file also includes **21** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| EAST KHASI HILLS (`east-khasi-hills.json`) | 3,062 | 7 (0.2%) |
| WEST GARO HILLS (`west-garo-hills.json`) | 2,494 | 5 (0.2%) |
| RI BHOI (`ri-bhoi.json`) | 1,378 | 2 (0.1%) |
| WEST JAINTIA HILLS (`west-jaintia-hills.json`) | 1,306 | 1 (0.1%) |
| WEST KHASI HILLS (`west-khasi-hills.json`) | 1,258 | 1 (0.1%) |
| SOUTH GARO HILLS (`south-garo-hills.json`) | 1,132 | 1 (0.1%) |
| SOUTH WEST KHASI HILLS (`south-west-khasi-hills.json`) | 1,066 | 1 (0.1%) |
| NORTH GARO HILLS (`north-garo-hills.json`) | 916 | 3 (0.3%) |
| SOUTH WEST GARO HILLS (`south-west-garo-hills.json`) | 890 | 1 (0.1%) |
| EAST GARO HILLS (`east-garo-hills.json`) | 807 | 8 (1.0%) |
| EAST JAINTIA HILLS (`east-jaintia-hills.json`) | 729 | 5 (0.7%) |
| EASTERN WEST KHASI HILLS (`eastern-west-khasi-hills.json`) | 685 | 4 (0.6%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).