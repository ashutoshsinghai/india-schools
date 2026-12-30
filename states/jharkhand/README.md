# JHARKHAND

School-level data for **JHARKHAND** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 24 | 49,978 | 10 (0.02%) | 5.2 MB |

## Download

```bash
curl -L -o jharkhand.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/jharkhand.zip
unzip jharkhand.zip
```

After unzipping:

```
jharkhand/
  bokaro.json   # 2,467 schools
  chatra.json   # 2,142 schools
  deoghar.json   # 2,434 schools
  … (21 more district files)
```

**SHA-256:** `91f6850dee5aa91444d1cf8e82c33f58958d274016ab32b5c22beded221b5e71`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| GIRIDIH (`giridih.json`) | 4,227 | 1 (0.0%) |
| RANCHI (`ranchi.json`) | 3,842 | 0 (0.0%) |
| PALAMU (`palamu.json`) | 3,091 | 1 (0.0%) |
| DUMKA (`dumka.json`) | 2,763 | 2 (0.1%) |
| DHANBAD (`dhanbad.json`) | 2,747 | 0 (0.0%) |
| EAST SINGHBHUM (`east-singhbhum.json`) | 2,643 | 0 (0.0%) |
| HAZARIBAGH (`hazaribagh.json`) | 2,550 | 0 (0.0%) |
| WEST SINGHBHUM (`west-singhbhum.json`) | 2,490 | 0 (0.0%) |
| BOKARO (`bokaro.json`) | 2,467 | 1 (0.0%) |
| DEOGHAR (`deoghar.json`) | 2,434 | 0 (0.0%) |
| CHATRA (`chatra.json`) | 2,142 | 0 (0.0%) |
| GUMLA (`gumla.json`) | 2,088 | 0 (0.0%) |
| GODDA (`godda.json`) | 1,994 | 0 (0.0%) |
| GARHWA (`garhwa.json`) | 1,788 | 0 (0.0%) |
| SARAIKELA KHARSAWAN (`saraikela-kharsawan.json`) | 1,782 | 0 (0.0%) |
| SAHEBGANJ (`sahebganj.json`) | 1,622 | 4 (0.2%) |
| LATEHAR (`latehar.json`) | 1,403 | 0 (0.0%) |
| PAKUR (`pakur.json`) | 1,264 | 1 (0.1%) |
| JAMTARA (`jamtara.json`) | 1,242 | 0 (0.0%) |
| SIMDEGA (`simdega.json`) | 1,240 | 0 (0.0%) |
| KHUNTI (`khunti.json`) | 1,137 | 0 (0.0%) |
| RAMGARH (`ramgarh.json`) | 1,118 | 0 (0.0%) |
| KODERMA (`koderma.json`) | 1,095 | 0 (0.0%) |
| LOHARDAGA (`lohardaga.json`) | 809 | 0 (0.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).