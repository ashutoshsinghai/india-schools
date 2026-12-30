# PUNJAB

School-level data for **PUNJAB** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 23 | 32,718 | 24,131 (73.75%) | 4.3 MB |

## Download

```bash
curl -L -o punjab.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/punjab.zip
unzip punjab.zip
```

After unzipping:

```
punjab/
  amritsar.json   # 2,657 schools
  barnala.json   # 549 schools
  bathinda.json   # 1,288 schools
  … (20 more district files)
```

**SHA-256:** `50fc506c855afe02500cb5b342361eca739775fd33f36694186e8063311aa1a2`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| LUDHIANA (`ludhiana.json`) | 3,385 | 2,761 (81.6%) |
| AMRITSAR (`amritsar.json`) | 2,657 | 1,913 (72.0%) |
| JALANDHAR (`jalandhar.json`) | 2,608 | 1,906 (73.1%) |
| GURDASPUR (`gurdaspur.json`) | 2,417 | 2,023 (83.7%) |
| HOSHIARPUR (`hoshiarpur.json`) | 2,377 | 2,172 (91.4%) |
| PATIALA (`patiala.json`) | 2,163 | 1,261 (58.3%) |
| TARN TARAN (`tarn-taran.json`) | 1,346 | 1,074 (79.8%) |
| BATHINDA (`bathinda.json`) | 1,288 | 568 (44.1%) |
| FEROZEPUR (`ferozepur.json`) | 1,283 | 1,029 (80.2%) |
| SANGRUR (`sangrur.json`) | 1,243 | 1,052 (84.6%) |
| KAPURTHALA (`kapurthala.json`) | 1,213 | 946 (78.0%) |
| FAZILKA (`fazilka.json`) | 1,190 | 951 (79.9%) |
| RUPNAGAR (`rupnagar.json`) | 1,178 | 742 (63.0%) |
| S.A.S NAGAR (`s-a-s-nagar.json`) | 1,171 | 1,056 (90.2%) |
| MOGA (`moga.json`) | 985 | 715 (72.6%) |
| MANSA (`mansa.json`) | 977 | 602 (61.6%) |
| PATHANKOT (`pathankot.json`) | 935 | 558 (59.7%) |
| SRI MUKTSAR SAHIB (`sri-muktsar-sahib.json`) | 917 | 737 (80.4%) |
| FATEHGARH SAHIB (`fatehgarh-sahib.json`) | 891 | 83 (9.3%) |
| SHAHID BHAGAT SINGH NAGAR (`shahid-bhagat-singh-nagar.json`) | 866 | 773 (89.3%) |
| FARIDKOT (`faridkot.json`) | 635 | 426 (67.1%) |
| BARNALA (`barnala.json`) | 549 | 428 (78.0%) |
| MALERKOTLA (`malerkotla.json`) | 444 | 355 (80.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).