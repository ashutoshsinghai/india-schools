# MIZORAM

School-level data for **MIZORAM** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 11 | 4,355 | 2,629 (60.37%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `mizoram.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/mizoram.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o mizoram.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/mizoram.zip
unzip mizoram.zip
```

After unzipping, the tree is:

```
states/mizoram/
  aizawl.json   # 1,032 schools
  lunglei.json   # 631 schools
  lawngtlai.json   # 626 schools
  … (8 more files)
```


> This state's file also includes **12** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| AIZAWL (`aizawl.json`) | 1,032 | 861 (83.4%) |
| LUNGLEI (`lunglei.json`) | 631 | 322 (51.0%) |
| LAWNGTLAI (`lawngtlai.json`) | 626 | 342 (54.6%) |
| MAMIT (`mamit.json`) | 406 | 182 (44.8%) |
| KOLASIB (`kolasib.json`) | 314 | 285 (90.8%) |
| CHAMPHAI (`champhai.json`) | 287 | 272 (94.8%) |
| SIAHA (`siaha.json`) | 284 | 37 (13.0%) |
| SERCHHIP (`serchhip.json`) | 254 | 161 (63.4%) |
| SAITUAL (`saitual.json`) | 218 | 63 (28.9%) |
| HNAHTHIAL (`hnahthial.json`) | 154 | 36 (23.4%) |
| KHAWZAWL (`khawzawl.json`) | 149 | 68 (45.6%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).