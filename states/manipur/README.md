# MANIPUR

School-level data for **MANIPUR** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 16 | 5,445 | 2,222 (40.81%) | 0.5 MB |

## Download

```bash
curl -L -o manipur.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/manipur.zip
unzip manipur.zip
```

After unzipping:

```
manipur/
  bishnupur.json   # 397 schools
  chandel.json   # 242 schools
  churachandpur.json   # 511 schools
  … (13 more district files)
```

**SHA-256:** `3e6177e9043128897b264a67b49fd45188a0815062e7ca5bbc3ee5f85ba47811`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| IMPHAL WEST (`imphal-west.json`) | 697 | 233 (33.4%) |
| IMPHAL EAST (`imphal-east.json`) | 636 | 94 (14.8%) |
| KANGPOKPI (`kangpokpi.json`) | 548 | 301 (54.9%) |
| CHURACHANDPUR (`churachandpur.json`) | 511 | 318 (62.2%) |
| THOUBAL (`thoubal.json`) | 480 | 176 (36.7%) |
| BISHNUPUR (`bishnupur.json`) | 397 | 214 (53.9%) |
| SENAPATI (`senapati.json`) | 384 | 91 (23.7%) |
| TAMENGLONG (`tamenglong.json`) | 291 | 68 (23.4%) |
| UKHRUL (`ukhrul.json`) | 274 | 159 (58.0%) |
| CHANDEL (`chandel.json`) | 242 | 140 (57.9%) |
| KAKCHING (`kakching.json`) | 214 | 79 (36.9%) |
| KAMJONG (`kamjong.json`) | 172 | 62 (36.0%) |
| TENGNOUPAL (`tengnoupal.json`) | 167 | 107 (64.1%) |
| NONEY (`noney.json`) | 165 | 46 (27.9%) |
| PHERZAWL (`pherzawl.json`) | 141 | 52 (36.9%) |
| JIRIBAM (`jiribam.json`) | 126 | 82 (65.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).