# WEST BENGAL

School-level data for **WEST BENGAL** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 24 | 100,909 | 65,297 (64.71%) | 10.9 MB |

## Download

```bash
curl -L -o west-bengal.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/west-bengal.zip
unzip west-bengal.zip
```

After unzipping:

```
west-bengal/
  alipurduar.json   # 2,072 schools
  bankura.json   # 5,328 schools
  birbhum.json   # 4,356 schools
  … (21 more district files)
```

**SHA-256:** `e209b7272692c7349e78b93eba099fe2acbe380a8e68592ac871fc494ef1820c`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| NORTH TWENTY FOUR PARGANAS (`north-twenty-four-parganas.json`) | 7,669 | 5,763 (75.1%) |
| SOUTH TWENTY FOUR PARGANAS (`south-twenty-four-parganas.json`) | 7,617 | 5,533 (72.6%) |
| MURSHIDABAD (`murshidabad.json`) | 7,382 | 2,785 (37.7%) |
| PASCHIM MEDINIPUR (`paschim-medinipur.json`) | 7,344 | 6,534 (89.0%) |
| PURBA MEDINIPUR (`purba-medinipur.json`) | 6,869 | 5,649 (82.2%) |
| BANKURA (`bankura.json`) | 5,328 | 4,401 (82.6%) |
| PURULIYA (`puruliya.json`) | 5,149 | 1,706 (33.1%) |
| PURBA BARDHAMAN (`purba-bardhaman.json`) | 5,146 | 3,891 (75.6%) |
| MALDAH (`maldah.json`) | 5,096 | 3,770 (74.0%) |
| HOOGHLY (`hooghly.json`) | 4,870 | 2,783 (57.1%) |
| NADIA (`nadia.json`) | 4,689 | 3,363 (71.7%) |
| BIRBHUM (`birbhum.json`) | 4,356 | 3,077 (70.6%) |
| COOCHBEHAR (`coochbehar.json`) | 3,939 | 3,109 (78.9%) |
| HOWRAH (`howrah.json`) | 3,796 | 2,985 (78.6%) |
| UTTAR DINAJPUR (`uttar-dinajpur.json`) | 3,479 | 199 (5.7%) |
| JALPAIGURI (`jalpaiguri.json`) | 2,937 | 1,884 (64.1%) |
| KOLKATA (`kolkata.json`) | 2,887 | 990 (34.3%) |
| DAKSHIN DINAJPUR (`dakshin-dinajpur.json`) | 2,561 | 1,852 (72.3%) |
| JHARGRAM (`jhargram.json`) | 2,536 | 394 (15.5%) |
| PASCHIM BARDHAMAN (`paschim-bardhaman.json`) | 2,103 | 1,590 (75.6%) |
| ALIPURDUAR (`alipurduar.json`) | 2,072 | 1,462 (70.6%) |
| DARJILING (`darjiling.json`) | 1,341 | 266 (19.8%) |
| SILIGURI (`siliguri.json`) | 1,169 | 879 (75.2%) |
| KALIMPONG (`kalimpong.json`) | 574 | 432 (75.3%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).