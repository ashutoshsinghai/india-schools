# HIMACHAL PRADESH

School-level data for **HIMACHAL PRADESH** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 12 | 19,028 | 11,777 (61.89%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `himachal-pradesh.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/himachal-pradesh.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o himachal-pradesh.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/himachal-pradesh.zip
unzip himachal-pradesh.zip
```

After unzipping, the tree is:

```
states/himachal-pradesh/
  kangra.json   # 3,261 schools
  mandi.json   # 3,032 schools
  shimla.json   # 2,709 schools
  … (9 more files)
```


> This state's file also includes **40** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| KANGRA (`kangra.json`) | 3,261 | 2,823 (86.6%) |
| MANDI (`mandi.json`) | 3,032 | 1,645 (54.3%) |
| SHIMLA (`shimla.json`) | 2,709 | 2,136 (78.8%) |
| CHAMBA (`chamba.json`) | 1,923 | 691 (35.9%) |
| SIRMAUR (`sirmaur.json`) | 1,705 | 469 (27.5%) |
| SOLAN (`solan.json`) | 1,482 | 1,357 (91.6%) |
| KULLU (`kullu.json`) | 1,299 | 687 (52.9%) |
| BILASPUR (H.P.) (`bilaspur-h-p.json`) | 1,068 | 545 (51.0%) |
| HAMIRPUR (H.P.) (`hamirpur-h-p.json`) | 1,004 | 802 (79.9%) |
| UNA (`una.json`) | 953 | 225 (23.6%) |
| KINNAUR (`kinnaur.json`) | 318 | 205 (64.5%) |
| LAHUL & SPITI (`lahul-spiti.json`) | 274 | 192 (70.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).