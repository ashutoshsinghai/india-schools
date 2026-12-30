# UTTARAKHAND

School-level data for **UTTARAKHAND** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 13 | 26,539 | 4,573 (17.23%) | 2.7 MB |

## Download

```bash
curl -L -o uttarakhand.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/uttarakhand.zip
unzip uttarakhand.zip
```

After unzipping:

```
uttarakhand/
  almora.json   # 2,290 schools
  bageshwar.json   # 997 schools
  chamoli.json   # 1,796 schools
  … (10 more district files)
```

**SHA-256:** `b9c052f0257eac3f15d81bd39ed2108ea4250bd15f1af07d5b1465302d7a658b`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| DEHRADUN (`dehradun.json`) | 3,009 | 669 (22.2%) |
| HARIDWAR (`haridwar.json`) | 2,922 | 807 (27.6%) |
| PAURI GARHWAL (`pauri-garhwal.json`) | 2,737 | 503 (18.4%) |
| UDHAM SINGH NAGAR (`udham-singh-nagar.json`) | 2,638 | 33 (1.3%) |
| TEHRI GARHWAL (`tehri-garhwal.json`) | 2,598 | 15 (0.6%) |
| ALMORA (`almora.json`) | 2,290 | 137 (6.0%) |
| NAINITAL (`nainital.json`) | 2,182 | 84 (3.8%) |
| PITHORAGARH (`pithoragarh.json`) | 2,012 | 249 (12.4%) |
| CHAMOLI (`chamoli.json`) | 1,796 | 435 (24.2%) |
| UTTARKASHI (`uttarkashi.json`) | 1,446 | 501 (34.6%) |
| RUDRAPRAYAG (`rudraprayag.json`) | 1,040 | 292 (28.1%) |
| BAGESHWAR (`bageshwar.json`) | 997 | 604 (60.6%) |
| CHAMPAWAT (`champawat.json`) | 872 | 244 (28.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).