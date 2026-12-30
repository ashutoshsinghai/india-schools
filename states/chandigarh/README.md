# CHANDIGARH

School-level data for **CHANDIGARH** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 1 | 245 | 129 (52.65%) |

## Sample

[`sample.json`](sample.json) — 3 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `chandigarh.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/chandigarh.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o chandigarh.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/chandigarh.zip
unzip chandigarh.zip
```

After unzipping, the tree is:

```
states/chandigarh/
  chandigarh.json   # 245 schools
```


> This state's file also includes **9** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| CHANDIGARH (`chandigarh.json`) | 245 | 129 (52.7%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).