# KERALA

School-level data for **KERALA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 14 | 17,288 | 4,440 (25.68%) | 2.0 MB |

## Download

```bash
curl -L -o kerala.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/kerala.zip
unzip kerala.zip
```

After unzipping:

```
kerala/
  alappuzha.json   # 1,045 schools
  ernakulam.json   # 1,440 schools
  idukki.json   # 730 schools
  … (11 more district files)
```

**SHA-256:** `ecb8f1c7af7a8741a0517b7b2542388c678a4a65014eced883467cbd97778384`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| MALAPPURAM (`malappuram.json`) | 1,995 | 720 (36.1%) |
| KOZHIKODE (`kozhikode.json`) | 1,684 | 0 (0.0%) |
| KANNUR (`kannur.json`) | 1,666 | 124 (7.4%) |
| THIRUVANANTHAPURAM (`thiruvananthapuram.json`) | 1,481 | 271 (18.3%) |
| ERNAKULAM (`ernakulam.json`) | 1,440 | 0 (0.0%) |
| KOLLAM (`kollam.json`) | 1,310 | 192 (14.7%) |
| PALAKKAD (`palakkad.json`) | 1,302 | 253 (19.4%) |
| THRISSUR (`thrissur.json`) | 1,295 | 811 (62.6%) |
| KOTTAYAM (`kottayam.json`) | 1,175 | 512 (43.6%) |
| ALAPPUZHA (`alappuzha.json`) | 1,045 | 772 (73.9%) |
| PATHANAMTHITTA (`pathanamthitta.json`) | 938 | 307 (32.7%) |
| KASARAGOD (`kasaragod.json`) | 791 | 416 (52.6%) |
| IDUKKI (`idukki.json`) | 730 | 2 (0.3%) |
| WAYANAD (`wayanad.json`) | 436 | 60 (13.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).