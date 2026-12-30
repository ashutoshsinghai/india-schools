# GUJARAT

School-level data for **GUJARAT** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 34 | 57,937 | 51,027 (88.07%) | 6.5 MB |

## Download

```bash
curl -L -o gujarat.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/gujarat.zip
unzip gujarat.zip
```

After unzipping:

```
gujarat/
  ahmedabad.json   # 4,551 schools
  amreli.json   # 1,404 schools
  anand.json   # 1,757 schools
  … (31 more district files)
```

**SHA-256:** `1e58e9b260b9da75d8462a09a38b1cefa1e3c7df54f5fc47a15c846340264dd9`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| AHMEDABAD (`ahmedabad.json`) | 4,551 | 3,859 (84.8%) |
| SURAT (`surat.json`) | 3,660 | 3,164 (86.4%) |
| RAJKOT (`rajkot.json`) | 3,011 | 2,497 (82.9%) |
| KACHCHH (`kachchh.json`) | 2,712 | 2,512 (92.6%) |
| DAHOD (`dahod.json`) | 2,381 | 2,150 (90.3%) |
| BANAS KANTHA (`banas-kantha.json`) | 2,341 | 2,107 (90.0%) |
| VADODARA (`vadodara.json`) | 2,286 | 2,057 (90.0%) |
| KHEDA (`kheda.json`) | 2,071 | 1,966 (94.9%) |
| PANCH MAHALS (`panch-mahals.json`) | 1,921 | 1,739 (90.5%) |
| SABAR KANTHA (`sabar-kantha.json`) | 1,896 | 1,712 (90.3%) |
| BHAVNAGAR (`bhavnagar.json`) | 1,768 | 1,062 (60.1%) |
| MAHESANA (`mahesana.json`) | 1,762 | 1,620 (91.9%) |
| ANAND (`anand.json`) | 1,757 | 1,662 (94.6%) |
| ARVALLI (`arvalli.json`) | 1,737 | 1,610 (92.7%) |
| JUNAGADH (`junagadh.json`) | 1,683 | 1,423 (84.6%) |
| MAHISAGAR (`mahisagar.json`) | 1,609 | 1,470 (91.4%) |
| VALSAD (`valsad.json`) | 1,602 | 1,474 (92.0%) |
| CHHOTAUDEPUR (`chhotaudepur.json`) | 1,544 | 1,496 (96.9%) |
| SURENDRANAGAR (`surendranagar.json`) | 1,530 | 1,378 (90.1%) |
| BHARUCH (`bharuch.json`) | 1,515 | 1,353 (89.3%) |
| GANDHINAGAR (`gandhinagar.json`) | 1,489 | 1,302 (87.4%) |
| JAMNAGAR (`jamnagar.json`) | 1,476 | 1,256 (85.1%) |
| AMRELI (`amreli.json`) | 1,404 | 1,191 (84.8%) |
| PATAN (`patan.json`) | 1,276 | 1,209 (94.7%) |
| NAVSARI (`navsari.json`) | 1,170 | 1,054 (90.1%) |
| GIR SOMNATH (`gir-somnath.json`) | 1,143 | 916 (80.1%) |
| TAPI (`tapi.json`) | 1,081 | 1,036 (95.8%) |
| MORBI (`morbi.json`) | 1,034 | 834 (80.7%) |
| VAV-THARAD (`vav-tharad.json`) | 1,026 | 938 (91.4%) |
| DEVBHUMI DWARKA (`devbhumi-dwarka.json`) | 1,003 | 867 (86.4%) |
| NARMADA (`narmada.json`) | 929 | 891 (95.9%) |
| PORBANDAR (`porbandar.json`) | 561 | 481 (85.7%) |
| DANGS (`dangs.json`) | 507 | 289 (57.0%) |
| BOTAD (`botad.json`) | 501 | 452 (90.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).