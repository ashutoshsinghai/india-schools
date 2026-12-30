# BIHAR

School-level data for **BIHAR** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 38 | 109,922 | 49,081 (44.65%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `bihar.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/bihar.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o bihar.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/bihar.zip
unzip bihar.zip
```

After unzipping, the tree is:

```
states/bihar/
  patna.json   # 5,869 schools
  gaya.json   # 4,904 schools
  purba-champaran.json   # 4,855 schools
  … (35 more files)
```


> This state's file also includes **101** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| PATNA (`patna.json`) | 5,869 | 700 (11.9%) |
| GAYA (`gaya.json`) | 4,904 | 1,365 (27.8%) |
| PURBA CHAMPARAN (`purba-champaran.json`) | 4,855 | 2,575 (53.0%) |
| MUZAFFARPUR (`muzaffarpur.json`) | 4,725 | 2,537 (53.7%) |
| MADHUBANI (`madhubani.json`) | 4,368 | 1,244 (28.5%) |
| SARAN (`saran.json`) | 4,032 | 1 (0.0%) |
| PASHCHIM CHAMPARAN (`pashchim-champaran.json`) | 3,964 | 2,381 (60.1%) |
| SAMASTIPUR (`samastipur.json`) | 3,912 | 2,475 (63.3%) |
| SIWAN (`siwan.json`) | 3,735 | 487 (13.0%) |
| NALANDA (`nalanda.json`) | 3,734 | 2,283 (61.1%) |
| DARBHANGA (`darbhanga.json`) | 3,666 | 2,375 (64.8%) |
| VAISHALI (`vaishali.json`) | 3,405 | 2,288 (67.2%) |
| ROHTAS (`rohtas.json`) | 3,349 | 2,191 (65.4%) |
| PURNIA (`purnia.json`) | 3,330 | 2,309 (69.3%) |
| SITAMARHI (`sitamarhi.json`) | 3,276 | 1,318 (40.2%) |
| AURANGABAD (BIHAR) (`aurangabad-bihar.json`) | 3,118 | 2,579 (82.7%) |
| BHOJPUR (`bhojpur.json`) | 3,091 | 2,222 (71.9%) |
| ARARIA (`araria.json`) | 3,037 | 1,151 (37.9%) |
| GOPALGANJ (`gopalganj.json`) | 2,933 | 1,061 (36.2%) |
| KATIHAR (`katihar.json`) | 2,905 | 310 (10.7%) |
| BHAGALPUR (`bhagalpur.json`) | 2,847 | 1,966 (69.1%) |
| SUPAUL (`supaul.json`) | 2,699 | 1,187 (44.0%) |
| BANKA (`banka.json`) | 2,693 | 1,482 (55.0%) |
| NAWADA (`nawada.json`) | 2,679 | 859 (32.1%) |
| BEGUSARAI (`begusarai.json`) | 2,521 | 2,241 (88.9%) |
| MADHEPURA (`madhepura.json`) | 2,315 | 638 (27.6%) |
| JAMUI (`jamui.json`) | 2,242 | 1,344 (59.9%) |
| KISHANGANJ (`kishanganj.json`) | 2,226 | 927 (41.6%) |
| SAHARSA (`saharsa.json`) | 2,073 | 84 (4.1%) |
| BUXAR (`buxar.json`) | 1,921 | 787 (41.0%) |
| KAIMUR (BHABUA) (`kaimur-bhabua.json`) | 1,717 | 0 (0.0%) |
| MUNGER (`munger.json`) | 1,561 | 249 (16.0%) |
| KHAGARIA (`khagaria.json`) | 1,512 | 899 (59.5%) |
| JEHANABAD (`jehanabad.json`) | 1,264 | 722 (57.1%) |
| LAKHISARAI (`lakhisarai.json`) | 1,173 | 338 (28.8%) |
| ARWAL (`arwal.json`) | 898 | 392 (43.7%) |
| SHEIKHPURA (`sheikhpura.json`) | 778 | 633 (81.4%) |
| SHEOHAR (`sheohar.json`) | 595 | 481 (80.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).