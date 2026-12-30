# HIMACHAL PRADESH

School-level data for **HIMACHAL PRADESH** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 12 | 18,988 | 11,777 (62.02%) | 2.3 MB |

## Download

```bash
curl -L -o himachal-pradesh.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/himachal-pradesh.zip
unzip himachal-pradesh.zip
```

After unzipping:

```
himachal-pradesh/
  bilaspur-h-p.json   # 1,066 schools
  chamba.json   # 1,918 schools
  hamirpur-h-p.json   # 1,001 schools
  … (9 more district files)
```

**SHA-256:** `e1e473f3a008bf9abf786b8684f17ba2c0f8ad1af04ae0d26c0bc0c0e4080ef6`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| KANGRA (`kangra.json`) | 3,254 | 2,823 (86.8%) |
| MANDI (`mandi.json`) | 3,028 | 1,645 (54.3%) |
| SHIMLA (`shimla.json`) | 2,704 | 2,136 (79.0%) |
| CHAMBA (`chamba.json`) | 1,918 | 691 (36.0%) |
| SIRMAUR (`sirmaur.json`) | 1,704 | 469 (27.5%) |
| SOLAN (`solan.json`) | 1,478 | 1,357 (91.8%) |
| KULLU (`kullu.json`) | 1,297 | 687 (53.0%) |
| BILASPUR (H.P.) (`bilaspur-h-p.json`) | 1,066 | 545 (51.1%) |
| HAMIRPUR (H.P.) (`hamirpur-h-p.json`) | 1,001 | 802 (80.1%) |
| UNA (`una.json`) | 950 | 225 (23.7%) |
| KINNAUR (`kinnaur.json`) | 316 | 205 (64.9%) |
| LAHUL & SPITI (`lahul-spiti.json`) | 272 | 192 (70.6%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).