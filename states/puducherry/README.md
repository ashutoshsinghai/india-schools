# PUDUCHERRY

School-level data for **PUDUCHERRY** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 4 | 872 | 778 (89.22%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `puducherry.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/puducherry.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o puducherry.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/puducherry.zip
unzip puducherry.zip
```

After unzipping, the tree is:

```
states/puducherry/
  pondicherry.json   # 607 schools
  karaikal.json   # 191 schools
  yanam.json   # 38 schools
  … (1 more files)
```


> This state's file also includes **8** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| PONDICHERRY (`pondicherry.json`) | 607 | 537 (88.5%) |
| KARAIKAL (`karaikal.json`) | 191 | 173 (90.6%) |
| YANAM (`yanam.json`) | 38 | 36 (94.7%) |
| MAHE (`mahe.json`) | 36 | 32 (88.9%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).