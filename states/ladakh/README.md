# LADAKH

School-level data for **LADAKH** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 2 | 1,094 | 675 (61.70%) |

## Sample

[`sample.json`](sample.json) — 6 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `ladakh.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/ladakh.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o ladakh.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/ladakh.zip
unzip ladakh.zip
```

After unzipping, the tree is:

```
states/ladakh/
  kargil.json   # 645 schools
  leh-ladakh.json   # 449 schools
```


> This state's file also includes **5** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| KARGIL (`kargil.json`) | 645 | 393 (60.9%) |
| LEH LADAKH (`leh-ladakh.json`) | 449 | 282 (62.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).