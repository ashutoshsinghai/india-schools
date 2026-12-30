# HARYANA

School-level data for **HARYANA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 23 | 25,185 | 19,421 (77.11%) | 2.9 MB |

## Download

```bash
curl -L -o haryana.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/haryana.zip
unzip haryana.zip
```

After unzipping:

```
haryana/
  ambala.json   # 1,151 schools
  bhiwani.json   # 1,236 schools
  charkhi-dadri.json   # 553 schools
  … (20 more district files)
```

**SHA-256:** `8f2f02665938fbe3ae90b0446f8f0a7fd755c87cd5ef45810c298c2322407236`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| FARIDABAD (`faridabad.json`) | 1,629 | 907 (55.7%) |
| KARNAL (`karnal.json`) | 1,416 | 1,261 (89.1%) |
| SONIPAT (`sonipat.json`) | 1,381 | 1,226 (88.8%) |
| YAMUNANAGAR (`yamunanagar.json`) | 1,367 | 1,269 (92.8%) |
| GURUGRAM (`gurugram.json`) | 1,316 | 431 (32.8%) |
| SIRSA (`sirsa.json`) | 1,243 | 888 (71.4%) |
| BHIWANI (`bhiwani.json`) | 1,236 | 1,160 (93.9%) |
| NUH (`nuh.json`) | 1,209 | 837 (69.2%) |
| PALWAL (`palwal.json`) | 1,209 | 804 (66.5%) |
| HISAR (`hisar.json`) | 1,205 | 1,079 (89.5%) |
| JIND (`jind.json`) | 1,172 | 936 (79.9%) |
| KURUKSHETRA (`kurukshetra.json`) | 1,163 | 1,078 (92.7%) |
| AMBALA (`ambala.json`) | 1,151 | 231 (20.1%) |
| MAHENDRAGARH (`mahendragarh.json`) | 1,089 | 976 (89.6%) |
| PANIPAT (`panipat.json`) | 1,046 | 873 (83.5%) |
| KAITHAL (`kaithal.json`) | 1,018 | 833 (81.8%) |
| REWARI (`rewari.json`) | 1,015 | 937 (92.3%) |
| FATEHABAD (`fatehabad.json`) | 977 | 864 (88.4%) |
| JHAJJAR (`jhajjar.json`) | 948 | 612 (64.6%) |
| ROHTAK (`rohtak.json`) | 858 | 806 (93.9%) |
| PANCHKULA (`panchkula.json`) | 605 | 559 (92.4%) |
| CHARKHI DADRI (`charkhi-dadri.json`) | 553 | 524 (94.8%) |
| HANSI (`hansi.json`) | 379 | 330 (87.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).