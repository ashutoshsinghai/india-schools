# MIZORAM

School-level data for **MIZORAM** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 11 | 4,343 | 2,619 (60.30%) | 0.4 MB |

## Download

```bash
curl -L -o mizoram.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/mizoram.zip
unzip mizoram.zip
```

After unzipping:

```
mizoram/
  aizawl.json   # 1,029 schools
  champhai.json   # 286 schools
  hnahthial.json   # 154 schools
  … (8 more district files)
```

**SHA-256:** `f7ce7770b8561f51cffcda6f9463e298587333cafd0db3a6b2141dac088bdae3`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| AIZAWL (`aizawl.json`) | 1,029 | 859 (83.5%) |
| LUNGLEI (`lunglei.json`) | 629 | 321 (51.0%) |
| LAWNGTLAI (`lawngtlai.json`) | 624 | 340 (54.5%) |
| MAMIT (`mamit.json`) | 405 | 181 (44.7%) |
| KOLASIB (`kolasib.json`) | 313 | 284 (90.7%) |
| CHAMPHAI (`champhai.json`) | 286 | 271 (94.8%) |
| SIAHA (`siaha.json`) | 284 | 37 (13.0%) |
| SERCHHIP (`serchhip.json`) | 253 | 160 (63.2%) |
| SAITUAL (`saitual.json`) | 218 | 63 (28.9%) |
| HNAHTHIAL (`hnahthial.json`) | 154 | 36 (23.4%) |
| KHAWZAWL (`khawzawl.json`) | 148 | 67 (45.3%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).