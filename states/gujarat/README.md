# GUJARAT

School-level data for **GUJARAT** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 34 | 57,995 | 51,039 (88.01%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `gujarat.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/gujarat.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o gujarat.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/gujarat.zip
unzip gujarat.zip
```

After unzipping, the tree is:

```
states/gujarat/
  ahmedabad.json   # 4,557 schools
  surat.json   # 3,663 schools
  rajkot.json   # 3,013 schools
  … (31 more files)
```


> This state's file also includes **92** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| AHMEDABAD (`ahmedabad.json`) | 4,557 | 3,859 (84.7%) |
| SURAT (`surat.json`) | 3,663 | 3,164 (86.4%) |
| RAJKOT (`rajkot.json`) | 3,013 | 2,497 (82.9%) |
| KACHCHH (`kachchh.json`) | 2,720 | 2,514 (92.4%) |
| DAHOD (`dahod.json`) | 2,382 | 2,150 (90.3%) |
| BANAS KANTHA (`banas-kantha.json`) | 2,342 | 2,107 (90.0%) |
| VADODARA (`vadodara.json`) | 2,293 | 2,059 (89.8%) |
| KHEDA (`kheda.json`) | 2,071 | 1,966 (94.9%) |
| PANCH MAHALS (`panch-mahals.json`) | 1,922 | 1,739 (90.5%) |
| SABAR KANTHA (`sabar-kantha.json`) | 1,897 | 1,712 (90.2%) |
| BHAVNAGAR (`bhavnagar.json`) | 1,769 | 1,062 (60.0%) |
| MAHESANA (`mahesana.json`) | 1,763 | 1,620 (91.9%) |
| ANAND (`anand.json`) | 1,759 | 1,662 (94.5%) |
| ARVALLI (`arvalli.json`) | 1,737 | 1,610 (92.7%) |
| JUNAGADH (`junagadh.json`) | 1,684 | 1,423 (84.5%) |
| MAHISAGAR (`mahisagar.json`) | 1,609 | 1,470 (91.4%) |
| VALSAD (`valsad.json`) | 1,602 | 1,474 (92.0%) |
| CHHOTAUDEPUR (`chhotaudepur.json`) | 1,544 | 1,496 (96.9%) |
| SURENDRANAGAR (`surendranagar.json`) | 1,531 | 1,378 (90.0%) |
| BHARUCH (`bharuch.json`) | 1,516 | 1,353 (89.2%) |
| GANDHINAGAR (`gandhinagar.json`) | 1,496 | 1,305 (87.2%) |
| JAMNAGAR (`jamnagar.json`) | 1,484 | 1,259 (84.8%) |
| AMRELI (`amreli.json`) | 1,404 | 1,191 (84.8%) |
| PATAN (`patan.json`) | 1,277 | 1,209 (94.7%) |
| NAVSARI (`navsari.json`) | 1,170 | 1,054 (90.1%) |
| GIR SOMNATH (`gir-somnath.json`) | 1,143 | 916 (80.1%) |
| TAPI (`tapi.json`) | 1,081 | 1,036 (95.8%) |
| MORBI (`morbi.json`) | 1,034 | 834 (80.7%) |
| VAV-THARAD (`vav-tharad.json`) | 1,026 | 938 (91.4%) |
| DEVBHUMI DWARKA (`devbhumi-dwarka.json`) | 1,006 | 868 (86.3%) |
| NARMADA (`narmada.json`) | 929 | 891 (95.9%) |
| PORBANDAR (`porbandar.json`) | 563 | 482 (85.6%) |
| DANGS (`dangs.json`) | 507 | 289 (57.0%) |
| BOTAD (`botad.json`) | 501 | 452 (90.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).