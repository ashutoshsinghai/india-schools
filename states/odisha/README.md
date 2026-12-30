# ODISHA

School-level data for **ODISHA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 30 | 72,144 | 13,523 (18.74%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `odisha.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/odisha.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o odisha.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/odisha.zip
unzip odisha.zip
```

After unzipping, the tree is:

```
states/odisha/
  mayurbhanj.json   # 5,238 schools
  ganjam.json   # 4,609 schools
  balasore.json   # 3,745 schools
  … (27 more files)
```


> This state's file also includes **112** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| MAYURBHANJ (`mayurbhanj.json`) | 5,238 | 832 (15.9%) |
| GANJAM (`ganjam.json`) | 4,609 | 16 (0.3%) |
| BALASORE (`balasore.json`) | 3,745 | 224 (6.0%) |
| KEONJHAR (`keonjhar.json`) | 3,522 | 2,197 (62.4%) |
| CUTTACK (`cuttack.json`) | 3,481 | 10 (0.3%) |
| SUNDARGARH (`sundargarh.json`) | 3,331 | 2,210 (66.3%) |
| JAJPUR (`jajpur.json`) | 3,033 | 1,056 (34.8%) |
| KORAPUT (`koraput.json`) | 2,961 | 5 (0.2%) |
| KALAHANDI (`kalahandi.json`) | 2,932 | 221 (7.5%) |
| BALANGIR (`balangir.json`) | 2,820 | 11 (0.4%) |
| PURI (`puri.json`) | 2,765 | 8 (0.3%) |
| KHORDHA (`khordha.json`) | 2,621 | 402 (15.3%) |
| KENDRAPARA (`kendrapara.json`) | 2,528 | 46 (1.8%) |
| BHADRAK (`bhadrak.json`) | 2,445 | 71 (2.9%) |
| RAYAGADA (`rayagada.json`) | 2,294 | 287 (12.5%) |
| BARGARH (`bargarh.json`) | 2,222 | 11 (0.5%) |
| NABARANGPUR (`nabarangpur.json`) | 2,141 | 494 (23.1%) |
| KANDHAMAL (`kandhamal.json`) | 2,132 | 1,145 (53.7%) |
| ANGUL (`angul.json`) | 2,094 | 246 (11.7%) |
| DHENKANAL (`dhenkanal.json`) | 1,955 | 764 (39.1%) |
| JAGATSINGHAPUR (`jagatsinghapur.json`) | 1,915 | 3 (0.2%) |
| SAMBALPUR (`sambalpur.json`) | 1,806 | 985 (54.5%) |
| NAYAGARH (`nayagarh.json`) | 1,571 | 820 (52.2%) |
| MALKANGIRI (`malkangiri.json`) | 1,469 | 12 (0.8%) |
| GAJAPATI (`gajapati.json`) | 1,459 | 888 (60.9%) |
| NUAPADA (`nuapada.json`) | 1,266 | 11 (0.9%) |
| SONEPUR (`sonepur.json`) | 1,222 | 10 (0.8%) |
| BOUDH (`boudh.json`) | 952 | 468 (49.2%) |
| JHARSUGUDA (`jharsuguda.json`) | 887 | 64 (7.2%) |
| DEOGARH (`deogarh.json`) | 728 | 6 (0.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).