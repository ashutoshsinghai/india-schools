# ODISHA

School-level data for **ODISHA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 30 | 72,063 | 13,442 (18.65%) | 8.1 MB |

## Download

```bash
curl -L -o odisha.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/odisha.zip
unzip odisha.zip
```

After unzipping:

```
odisha/
  angul.json   # 2,086 schools
  balangir.json   # 2,816 schools
  balasore.json   # 3,743 schools
  … (27 more district files)
```

**SHA-256:** `e32fa971445a634545679d6a4e9ca5cf80582498ece137bbe30d17506aeda539`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| MAYURBHANJ (`mayurbhanj.json`) | 5,235 | 829 (15.8%) |
| GANJAM (`ganjam.json`) | 4,602 | 9 (0.2%) |
| BALASORE (`balasore.json`) | 3,743 | 222 (5.9%) |
| KEONJHAR (`keonjhar.json`) | 3,519 | 2,194 (62.3%) |
| CUTTACK (`cuttack.json`) | 3,477 | 6 (0.2%) |
| SUNDARGARH (`sundargarh.json`) | 3,326 | 2,205 (66.3%) |
| JAJPUR (`jajpur.json`) | 3,031 | 1,054 (34.8%) |
| KORAPUT (`koraput.json`) | 2,957 | 1 (0.0%) |
| KALAHANDI (`kalahandi.json`) | 2,930 | 219 (7.5%) |
| BALANGIR (`balangir.json`) | 2,816 | 7 (0.2%) |
| PURI (`puri.json`) | 2,764 | 7 (0.3%) |
| KHORDHA (`khordha.json`) | 2,610 | 391 (15.0%) |
| KENDRAPARA (`kendrapara.json`) | 2,527 | 45 (1.8%) |
| BHADRAK (`bhadrak.json`) | 2,444 | 70 (2.9%) |
| RAYAGADA (`rayagada.json`) | 2,292 | 285 (12.4%) |
| BARGARH (`bargarh.json`) | 2,220 | 9 (0.4%) |
| NABARANGPUR (`nabarangpur.json`) | 2,140 | 493 (23.0%) |
| KANDHAMAL (`kandhamal.json`) | 2,131 | 1,144 (53.7%) |
| ANGUL (`angul.json`) | 2,086 | 238 (11.4%) |
| DHENKANAL (`dhenkanal.json`) | 1,953 | 762 (39.0%) |
| JAGATSINGHAPUR (`jagatsinghapur.json`) | 1,913 | 1 (0.1%) |
| SAMBALPUR (`sambalpur.json`) | 1,802 | 981 (54.4%) |
| NAYAGARH (`nayagarh.json`) | 1,570 | 819 (52.2%) |
| MALKANGIRI (`malkangiri.json`) | 1,468 | 11 (0.7%) |
| GAJAPATI (`gajapati.json`) | 1,458 | 887 (60.8%) |
| NUAPADA (`nuapada.json`) | 1,264 | 9 (0.7%) |
| SONEPUR (`sonepur.json`) | 1,221 | 9 (0.7%) |
| BOUDH (`boudh.json`) | 951 | 467 (49.1%) |
| JHARSUGUDA (`jharsuguda.json`) | 886 | 63 (7.1%) |
| DEOGARH (`deogarh.json`) | 727 | 5 (0.7%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).