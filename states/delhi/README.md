# DELHI

School-level data for **DELHI** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 16 | 6,078 | 5,575 (91.72%) | 0.6 MB |

## Download

```bash
curl -L -o delhi.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/delhi.zip
unzip delhi.zip
```

After unzipping:

```
delhi/
  central.json   # 237 schools
  east.json   # 613 schools
  new-delhi.json   # 88 schools
  … (13 more district files)
```

**SHA-256:** `31acbfe47fe798578dad79957391c18afba061c77fe6c7f996c5815459630ff0`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| EAST (`east.json`) | 613 | 571 (93.1%) |
| NORTH WEST A (`north-west-a.json`) | 586 | 546 (93.2%) |
| WEST B (`west-b.json`) | 580 | 537 (92.6%) |
| SOUTH EAST (`south-east.json`) | 558 | 519 (93.0%) |
| NORTH EAST II (`north-east-ii.json`) | 460 | 417 (90.7%) |
| NORTH EAST I (`north-east-i.json`) | 451 | 410 (90.9%) |
| NORTH WEST B-I (`north-west-b-i.json`) | 416 | 379 (91.1%) |
| NORTH (`north.json`) | 375 | 332 (88.5%) |
| SOUTH (`south.json`) | 366 | 341 (93.2%) |
| SOUTH WEST B-I (`south-west-b-i.json`) | 317 | 287 (90.5%) |
| WEST A (`west-a.json`) | 282 | 258 (91.5%) |
| NORTH WEST B-II (`north-west-b-ii.json`) | 278 | 267 (96.0%) |
| SOUTH WEST B-II (`south-west-b-ii.json`) | 272 | 250 (91.9%) |
| CENTRAL (`central.json`) | 237 | 200 (84.4%) |
| SOUTH WEST A (`south-west-a.json`) | 199 | 181 (91.0%) |
| NEW DELHI (`new-delhi.json`) | 88 | 80 (90.9%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).