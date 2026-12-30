# TRIPURA

School-level data for **TRIPURA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 8 | 5,346 | 89 (1.66%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `tripura.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/tripura.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o tripura.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/tripura.zip
unzip tripura.zip
```

After unzipping, the tree is:

```
states/tripura/
  dhalai.json   # 936 schools
  west-tripura.json   # 772 schools
  sepahijala.json   # 722 schools
  … (5 more files)
```


> This state's file also includes **19** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| DHALAI (`dhalai.json`) | 936 | 1 (0.1%) |
| WEST TRIPURA (`west-tripura.json`) | 772 | 8 (1.0%) |
| SEPAHIJALA (`sepahijala.json`) | 722 | 6 (0.8%) |
| SOUTH TRIPURA (`south-tripura.json`) | 710 | 13 (1.8%) |
| GOMATI (`gomati.json`) | 673 | 1 (0.1%) |
| NORTH TRIPURA (`north-tripura.json`) | 574 | 15 (2.6%) |
| KHOWAI (`khowai.json`) | 552 | 2 (0.4%) |
| UNAKOTI (`unakoti.json`) | 407 | 43 (10.6%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).