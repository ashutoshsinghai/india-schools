# SIKKIM

School-level data for **SIKKIM** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 6 | 1,432 | 1,035 (72.28%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `sikkim.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/sikkim.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o sikkim.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/sikkim.zip
unzip sikkim.zip
```

After unzipping, the tree is:

```
states/sikkim/
  namchi.json   # 419 schools
  gangtok.json   # 283 schools
  pakyong.json   # 221 schools
  … (3 more files)
```


> This state's file also includes **6** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| NAMCHI (`namchi.json`) | 419 | 286 (68.3%) |
| GANGTOK (`gangtok.json`) | 283 | 200 (70.7%) |
| PAKYONG (`pakyong.json`) | 221 | 123 (55.7%) |
| GYALSHING (`gyalshing.json`) | 211 | 182 (86.3%) |
| SORENG (`soreng.json`) | 173 | 143 (82.7%) |
| MANGAN (`mangan.json`) | 125 | 101 (80.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).