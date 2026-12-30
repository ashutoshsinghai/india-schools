# MANIPUR

School-level data for **MANIPUR** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 16 | 5,468 | 2,243 (41.02%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `manipur.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/manipur.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o manipur.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/manipur.zip
unzip manipur.zip
```

After unzipping, the tree is:

```
states/manipur/
  imphal-west.json   # 700 schools
  imphal-east.json   # 639 schools
  kangpokpi.json   # 550 schools
  … (13 more files)
```


> This state's file also includes **23** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| IMPHAL WEST (`imphal-west.json`) | 700 | 236 (33.7%) |
| IMPHAL EAST (`imphal-east.json`) | 639 | 97 (15.2%) |
| KANGPOKPI (`kangpokpi.json`) | 550 | 301 (54.7%) |
| CHURACHANDPUR (`churachandpur.json`) | 514 | 321 (62.5%) |
| THOUBAL (`thoubal.json`) | 481 | 177 (36.8%) |
| BISHNUPUR (`bishnupur.json`) | 398 | 215 (54.0%) |
| SENAPATI (`senapati.json`) | 385 | 92 (23.9%) |
| TAMENGLONG (`tamenglong.json`) | 293 | 70 (23.9%) |
| UKHRUL (`ukhrul.json`) | 277 | 162 (58.5%) |
| CHANDEL (`chandel.json`) | 244 | 142 (58.2%) |
| KAKCHING (`kakching.json`) | 215 | 80 (37.2%) |
| KAMJONG (`kamjong.json`) | 172 | 62 (36.0%) |
| TENGNOUPAL (`tengnoupal.json`) | 167 | 107 (64.1%) |
| NONEY (`noney.json`) | 166 | 47 (28.3%) |
| PHERZAWL (`pherzawl.json`) | 141 | 52 (36.9%) |
| JIRIBAM (`jiribam.json`) | 126 | 82 (65.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).