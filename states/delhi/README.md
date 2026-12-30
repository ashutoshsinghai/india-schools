# DELHI

School-level data for **DELHI** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 16 | 6,146 | 5,597 (91.07%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `delhi.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/delhi.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o delhi.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/delhi.zip
unzip delhi.zip
```

After unzipping, the tree is:

```
states/delhi/
  east.json   # 617 schools
  north-west-a.json   # 592 schools
  west-b.json   # 584 schools
  … (13 more files)
```


> This state's file also includes **68** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| EAST (`east.json`) | 617 | 571 (92.5%) |
| NORTH WEST A (`north-west-a.json`) | 592 | 549 (92.7%) |
| WEST B (`west-b.json`) | 584 | 538 (92.1%) |
| SOUTH EAST (`south-east.json`) | 564 | 521 (92.4%) |
| NORTH EAST II (`north-east-ii.json`) | 460 | 417 (90.7%) |
| NORTH EAST I (`north-east-i.json`) | 452 | 411 (90.9%) |
| NORTH WEST B-I (`north-west-b-i.json`) | 419 | 379 (90.5%) |
| NORTH (`north.json`) | 375 | 332 (88.5%) |
| SOUTH (`south.json`) | 371 | 343 (92.5%) |
| SOUTH WEST B-I (`south-west-b-i.json`) | 321 | 287 (89.4%) |
| WEST A (`west-a.json`) | 283 | 258 (91.2%) |
| NORTH WEST B-II (`north-west-b-ii.json`) | 283 | 267 (94.3%) |
| SOUTH WEST B-II (`south-west-b-ii.json`) | 277 | 252 (91.0%) |
| CENTRAL (`central.json`) | 237 | 200 (84.4%) |
| SOUTH WEST A (`south-west-a.json`) | 219 | 191 (87.2%) |
| NEW DELHI (`new-delhi.json`) | 92 | 81 (88.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).