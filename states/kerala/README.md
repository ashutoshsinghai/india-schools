# KERALA

School-level data for **KERALA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 14 | 17,346 | 4,496 (25.92%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `kerala.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/kerala.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o kerala.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/kerala.zip
unzip kerala.zip
```

After unzipping, the tree is:

```
states/kerala/
  malappuram.json   # 1,997 schools
  kozhikode.json   # 1,687 schools
  kannur.json   # 1,672 schools
  … (11 more files)
```


> This state's file also includes **58** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| MALAPPURAM (`malappuram.json`) | 1,997 | 722 (36.2%) |
| KOZHIKODE (`kozhikode.json`) | 1,687 | 3 (0.2%) |
| KANNUR (`kannur.json`) | 1,672 | 130 (7.8%) |
| THIRUVANANTHAPURAM (`thiruvananthapuram.json`) | 1,488 | 277 (18.6%) |
| ERNAKULAM (`ernakulam.json`) | 1,450 | 10 (0.7%) |
| KOLLAM (`kollam.json`) | 1,312 | 194 (14.8%) |
| PALAKKAD (`palakkad.json`) | 1,306 | 257 (19.7%) |
| THRISSUR (`thrissur.json`) | 1,298 | 814 (62.7%) |
| KOTTAYAM (`kottayam.json`) | 1,178 | 514 (43.6%) |
| ALAPPUZHA (`alappuzha.json`) | 1,047 | 774 (73.9%) |
| PATHANAMTHITTA (`pathanamthitta.json`) | 942 | 311 (33.0%) |
| KASARAGOD (`kasaragod.json`) | 798 | 423 (53.0%) |
| IDUKKI (`idukki.json`) | 733 | 5 (0.7%) |
| WAYANAD (`wayanad.json`) | 438 | 62 (14.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).