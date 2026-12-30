# UTTARAKHAND

School-level data for **UTTARAKHAND** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 13 | 26,600 | 4,602 (17.30%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `uttarakhand.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/uttarakhand.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o uttarakhand.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/uttarakhand.zip
unzip uttarakhand.zip
```

After unzipping, the tree is:

```
states/uttarakhand/
  dehradun.json   # 3,024 schools
  haridwar.json   # 2,926 schools
  pauri-garhwal.json   # 2,742 schools
  … (10 more files)
```


> This state's file also includes **61** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| DEHRADUN (`dehradun.json`) | 3,024 | 676 (22.4%) |
| HARIDWAR (`haridwar.json`) | 2,926 | 808 (27.6%) |
| PAURI GARHWAL (`pauri-garhwal.json`) | 2,742 | 506 (18.5%) |
| UDHAM SINGH NAGAR (`udham-singh-nagar.json`) | 2,641 | 35 (1.3%) |
| TEHRI GARHWAL (`tehri-garhwal.json`) | 2,602 | 17 (0.7%) |
| ALMORA (`almora.json`) | 2,294 | 139 (6.1%) |
| NAINITAL (`nainital.json`) | 2,186 | 86 (3.9%) |
| PITHORAGARH (`pithoragarh.json`) | 2,016 | 252 (12.5%) |
| CHAMOLI (`chamoli.json`) | 1,801 | 439 (24.4%) |
| UTTARKASHI (`uttarkashi.json`) | 1,449 | 501 (34.6%) |
| RUDRAPRAYAG (`rudraprayag.json`) | 1,042 | 293 (28.1%) |
| BAGESHWAR (`bageshwar.json`) | 1,000 | 605 (60.5%) |
| CHAMPAWAT (`champawat.json`) | 877 | 245 (27.9%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).