# JAMMU & KASHMIR

School-level data for **JAMMU & KASHMIR** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 20 | 29,902 | 23,334 (78.03%) | 3.4 MB |

## Download

```bash
curl -L -o jammu-kashmir.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/jammu-kashmir.zip
unzip jammu-kashmir.zip
```

After unzipping:

```
jammu-kashmir/
  anantnag.json   # 2,042 schools
  bandipora.json   # 949 schools
  baramulla.json   # 2,441 schools
  … (17 more district files)
```

**SHA-256:** `62157e9a371ae272a5110769b9338eda07cbc9bc1281571fd7e74704691255e4`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| JAMMU (`jammu.json`) | 2,571 | 1,942 (75.5%) |
| BARAMULLA (`baramulla.json`) | 2,441 | 1,727 (70.7%) |
| KUPWARA (`kupwara.json`) | 2,227 | 1,653 (74.2%) |
| RAJOURI (`rajouri.json`) | 2,145 | 1,811 (84.4%) |
| ANANTNAG (`anantnag.json`) | 2,042 | 1,535 (75.2%) |
| KATHUA (`kathua.json`) | 1,864 | 1,391 (74.6%) |
| POONCH (`poonch.json`) | 1,864 | 1,652 (88.6%) |
| UDHAMPUR (`udhampur.json`) | 1,851 | 1,686 (91.1%) |
| BUDGAM (`budgam.json`) | 1,620 | 1,172 (72.3%) |
| DODA (`doda.json`) | 1,576 | 1,268 (80.5%) |
| REASI (`reasi.json`) | 1,284 | 1,181 (92.0%) |
| PULWAMA (`pulwama.json`) | 1,137 | 889 (78.2%) |
| SRINAGAR (`srinagar.json`) | 1,064 | 700 (65.8%) |
| KULGAM (`kulgam.json`) | 1,063 | 680 (64.0%) |
| RAMBAN (`ramban.json`) | 1,063 | 1,031 (97.0%) |
| KISHTWAR (`kishtwar.json`) | 963 | 815 (84.6%) |
| BANDIPORA (`bandipora.json`) | 949 | 612 (64.5%) |
| SAMBA (`samba.json`) | 742 | 558 (75.2%) |
| GANDERBAL (`ganderbal.json`) | 734 | 517 (70.4%) |
| SHOPIAN (`shopian.json`) | 702 | 514 (73.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).