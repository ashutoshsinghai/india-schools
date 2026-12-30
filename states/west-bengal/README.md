# WEST BENGAL

School-level data for **WEST BENGAL** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 24 | 100,996 | 65,366 (64.72%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `west-bengal.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/west-bengal.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o west-bengal.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/west-bengal.zip
unzip west-bengal.zip
```

After unzipping, the tree is:

```
states/west-bengal/
  north-twenty-four-parganas.json   # 7,681 schools
  south-twenty-four-parganas.json   # 7,619 schools
  murshidabad.json   # 7,384 schools
  … (21 more files)
```


> This state's file also includes **87** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| NORTH TWENTY FOUR PARGANAS (`north-twenty-four-parganas.json`) | 7,681 | 5,774 (75.2%) |
| SOUTH TWENTY FOUR PARGANAS (`south-twenty-four-parganas.json`) | 7,619 | 5,534 (72.6%) |
| MURSHIDABAD (`murshidabad.json`) | 7,384 | 2,786 (37.7%) |
| PASCHIM MEDINIPUR (`paschim-medinipur.json`) | 7,354 | 6,543 (89.0%) |
| PURBA MEDINIPUR (`purba-medinipur.json`) | 6,871 | 5,650 (82.2%) |
| BANKURA (`bankura.json`) | 5,329 | 4,401 (82.6%) |
| PURULIYA (`puruliya.json`) | 5,151 | 1,707 (33.1%) |
| PURBA BARDHAMAN (`purba-bardhaman.json`) | 5,149 | 3,894 (75.6%) |
| MALDAH (`maldah.json`) | 5,099 | 3,773 (74.0%) |
| HOOGHLY (`hooghly.json`) | 4,873 | 2,785 (57.2%) |
| NADIA (`nadia.json`) | 4,692 | 3,365 (71.7%) |
| BIRBHUM (`birbhum.json`) | 4,359 | 3,079 (70.6%) |
| COOCHBEHAR (`coochbehar.json`) | 3,942 | 3,111 (78.9%) |
| HOWRAH (`howrah.json`) | 3,799 | 2,987 (78.6%) |
| UTTAR DINAJPUR (`uttar-dinajpur.json`) | 3,481 | 200 (5.7%) |
| JALPAIGURI (`jalpaiguri.json`) | 2,942 | 1,888 (64.2%) |
| KOLKATA (`kolkata.json`) | 2,892 | 995 (34.4%) |
| DAKSHIN DINAJPUR (`dakshin-dinajpur.json`) | 2,563 | 1,853 (72.3%) |
| JHARGRAM (`jhargram.json`) | 2,536 | 394 (15.5%) |
| PASCHIM BARDHAMAN (`paschim-bardhaman.json`) | 2,109 | 1,595 (75.6%) |
| ALIPURDUAR (`alipurduar.json`) | 2,076 | 1,465 (70.6%) |
| DARJILING (`darjiling.json`) | 1,346 | 270 (20.1%) |
| SILIGURI (`siliguri.json`) | 1,174 | 884 (75.3%) |
| KALIMPONG (`kalimpong.json`) | 575 | 433 (75.3%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).