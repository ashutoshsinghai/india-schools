# PUNJAB

School-level data for **PUNJAB** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 23 | 32,801 | 24,140 (73.60%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `punjab.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/punjab.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o punjab.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/punjab.zip
unzip punjab.zip
```

After unzipping, the tree is:

```
states/punjab/
  ludhiana.json   # 3,390 schools
  amritsar.json   # 2,663 schools
  jalandhar.json   # 2,617 schools
  … (20 more files)
```


> This state's file also includes **83** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| LUDHIANA (`ludhiana.json`) | 3,390 | 2,762 (81.5%) |
| AMRITSAR (`amritsar.json`) | 2,663 | 1,914 (71.9%) |
| JALANDHAR (`jalandhar.json`) | 2,617 | 1,908 (72.9%) |
| GURDASPUR (`gurdaspur.json`) | 2,420 | 2,024 (83.6%) |
| HOSHIARPUR (`hoshiarpur.json`) | 2,379 | 2,172 (91.3%) |
| PATIALA (`patiala.json`) | 2,168 | 1,261 (58.2%) |
| TARN TARAN (`tarn-taran.json`) | 1,349 | 1,074 (79.6%) |
| BATHINDA (`bathinda.json`) | 1,295 | 570 (44.0%) |
| FEROZEPUR (`ferozepur.json`) | 1,287 | 1,029 (80.0%) |
| SANGRUR (`sangrur.json`) | 1,246 | 1,052 (84.4%) |
| KAPURTHALA (`kapurthala.json`) | 1,218 | 946 (77.7%) |
| FAZILKA (`fazilka.json`) | 1,194 | 951 (79.6%) |
| RUPNAGAR (`rupnagar.json`) | 1,181 | 742 (62.8%) |
| S.A.S NAGAR (`s-a-s-nagar.json`) | 1,177 | 1,057 (89.8%) |
| MOGA (`moga.json`) | 986 | 715 (72.5%) |
| MANSA (`mansa.json`) | 978 | 602 (61.6%) |
| PATHANKOT (`pathankot.json`) | 942 | 559 (59.3%) |
| SRI MUKTSAR SAHIB (`sri-muktsar-sahib.json`) | 918 | 737 (80.3%) |
| FATEHGARH SAHIB (`fatehgarh-sahib.json`) | 893 | 83 (9.3%) |
| SHAHID BHAGAT SINGH NAGAR (`shahid-bhagat-singh-nagar.json`) | 867 | 773 (89.2%) |
| FARIDKOT (`faridkot.json`) | 637 | 426 (66.9%) |
| BARNALA (`barnala.json`) | 552 | 428 (77.5%) |
| MALERKOTLA (`malerkotla.json`) | 444 | 355 (80.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).