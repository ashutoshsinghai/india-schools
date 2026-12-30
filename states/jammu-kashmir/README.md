# JAMMU & KASHMIR

School-level data for **JAMMU & KASHMIR** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 20 | 29,973 | 23,378 (78.00%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `jammu-kashmir.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/jammu-kashmir.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o jammu-kashmir.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/jammu-kashmir.zip
unzip jammu-kashmir.zip
```

After unzipping, the tree is:

```
states/jammu-kashmir/
  jammu.json   # 2,586 schools
  baramulla.json   # 2,444 schools
  kupwara.json   # 2,228 schools
  … (17 more files)
```


> This state's file also includes **71** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| JAMMU (`jammu.json`) | 2,586 | 1,955 (75.6%) |
| BARAMULLA (`baramulla.json`) | 2,444 | 1,729 (70.7%) |
| KUPWARA (`kupwara.json`) | 2,228 | 1,653 (74.2%) |
| RAJOURI (`rajouri.json`) | 2,147 | 1,813 (84.4%) |
| ANANTNAG (`anantnag.json`) | 2,046 | 1,535 (75.0%) |
| KATHUA (`kathua.json`) | 1,869 | 1,395 (74.6%) |
| POONCH (`poonch.json`) | 1,865 | 1,652 (88.6%) |
| UDHAMPUR (`udhampur.json`) | 1,857 | 1,690 (91.0%) |
| BUDGAM (`budgam.json`) | 1,621 | 1,172 (72.3%) |
| DODA (`doda.json`) | 1,580 | 1,270 (80.4%) |
| REASI (`reasi.json`) | 1,288 | 1,183 (91.8%) |
| PULWAMA (`pulwama.json`) | 1,142 | 892 (78.1%) |
| SRINAGAR (`srinagar.json`) | 1,069 | 704 (65.9%) |
| KULGAM (`kulgam.json`) | 1,065 | 681 (63.9%) |
| RAMBAN (`ramban.json`) | 1,065 | 1,032 (96.9%) |
| KISHTWAR (`kishtwar.json`) | 967 | 817 (84.5%) |
| BANDIPORA (`bandipora.json`) | 951 | 613 (64.5%) |
| SAMBA (`samba.json`) | 746 | 561 (75.2%) |
| GANDERBAL (`ganderbal.json`) | 735 | 517 (70.3%) |
| SHOPIAN (`shopian.json`) | 702 | 514 (73.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).