# LAKSHADWEEP

School-level data for **LAKSHADWEEP** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 1 | 45 | 33 (73.33%) |

## Sample

[`sample.json`](sample.json) — 3 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `lakshadweep.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/lakshadweep.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o lakshadweep.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/lakshadweep.zip
unzip lakshadweep.zip
```

After unzipping, the tree is:

```
states/lakshadweep/
  lakshadweep-district.json   # 45 schools
```


> This state's file also includes **2** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| LAKSHADWEEP DISTRICT (`lakshadweep-district.json`) | 45 | 33 (73.3%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).