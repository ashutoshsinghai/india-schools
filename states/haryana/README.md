# HARYANA

School-level data for **HARYANA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 23 | 25,250 | 19,447 (77.02%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `haryana.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/haryana.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o haryana.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/haryana.zip
unzip haryana.zip
```

After unzipping, the tree is:

```
states/haryana/
  faridabad.json   # 1,634 schools
  karnal.json   # 1,419 schools
  sonipat.json   # 1,384 schools
  … (20 more files)
```


> This state's file also includes **65** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| FARIDABAD (`faridabad.json`) | 1,634 | 909 (55.6%) |
| KARNAL (`karnal.json`) | 1,419 | 1,262 (88.9%) |
| SONIPAT (`sonipat.json`) | 1,384 | 1,227 (88.7%) |
| YAMUNANAGAR (`yamunanagar.json`) | 1,369 | 1,270 (92.8%) |
| GURUGRAM (`gurugram.json`) | 1,323 | 432 (32.7%) |
| SIRSA (`sirsa.json`) | 1,247 | 890 (71.4%) |
| BHIWANI (`bhiwani.json`) | 1,238 | 1,161 (93.8%) |
| PALWAL (`palwal.json`) | 1,211 | 805 (66.5%) |
| NUH (`nuh.json`) | 1,211 | 838 (69.2%) |
| HISAR (`hisar.json`) | 1,207 | 1,080 (89.5%) |
| JIND (`jind.json`) | 1,174 | 937 (79.8%) |
| KURUKSHETRA (`kurukshetra.json`) | 1,165 | 1,079 (92.6%) |
| AMBALA (`ambala.json`) | 1,159 | 235 (20.3%) |
| MAHENDRAGARH (`mahendragarh.json`) | 1,091 | 977 (89.6%) |
| PANIPAT (`panipat.json`) | 1,048 | 874 (83.4%) |
| KAITHAL (`kaithal.json`) | 1,019 | 834 (81.8%) |
| REWARI (`rewari.json`) | 1,018 | 938 (92.1%) |
| FATEHABAD (`fatehabad.json`) | 979 | 865 (88.4%) |
| JHAJJAR (`jhajjar.json`) | 951 | 613 (64.5%) |
| ROHTAK (`rohtak.json`) | 860 | 807 (93.8%) |
| PANCHKULA (`panchkula.json`) | 611 | 560 (91.7%) |
| CHARKHI DADRI (`charkhi-dadri.json`) | 553 | 524 (94.8%) |
| HANSI (`hansi.json`) | 379 | 330 (87.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).