# BIHAR

School-level data for **BIHAR** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 38 | 109,821 | 49,048 (44.66%) | 10.8 MB |

## Download

```bash
curl -L -o bihar.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/bihar.zip
unzip bihar.zip
```

After unzipping:

```
bihar/
  araria.json   # 3,034 schools
  arwal.json   # 897 schools
  aurangabad-bihar.json   # 3,114 schools
  … (35 more district files)
```

**SHA-256:** `f4fbc2841f0480c8c5ae81889f59b18e9d218ba48b166dc596ffc2fc798dcc32`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| PATNA (`patna.json`) | 5,860 | 695 (11.9%) |
| GAYA (`gaya.json`) | 4,899 | 1,364 (27.8%) |
| PURBA CHAMPARAN (`purba-champaran.json`) | 4,853 | 2,575 (53.1%) |
| MUZAFFARPUR (`muzaffarpur.json`) | 4,721 | 2,537 (53.7%) |
| MADHUBANI (`madhubani.json`) | 4,365 | 1,244 (28.5%) |
| SARAN (`saran.json`) | 4,027 | 0 (0.0%) |
| PASHCHIM CHAMPARAN (`pashchim-champaran.json`) | 3,962 | 2,380 (60.1%) |
| SAMASTIPUR (`samastipur.json`) | 3,909 | 2,474 (63.3%) |
| SIWAN (`siwan.json`) | 3,732 | 485 (13.0%) |
| NALANDA (`nalanda.json`) | 3,731 | 2,281 (61.1%) |
| DARBHANGA (`darbhanga.json`) | 3,661 | 2,372 (64.8%) |
| VAISHALI (`vaishali.json`) | 3,403 | 2,287 (67.2%) |
| ROHTAS (`rohtas.json`) | 3,347 | 2,190 (65.4%) |
| PURNIA (`purnia.json`) | 3,328 | 2,308 (69.4%) |
| SITAMARHI (`sitamarhi.json`) | 3,273 | 1,316 (40.2%) |
| AURANGABAD (BIHAR) (`aurangabad-bihar.json`) | 3,114 | 2,578 (82.8%) |
| BHOJPUR (`bhojpur.json`) | 3,089 | 2,221 (71.9%) |
| ARARIA (`araria.json`) | 3,034 | 1,150 (37.9%) |
| GOPALGANJ (`gopalganj.json`) | 2,931 | 1,061 (36.2%) |
| KATIHAR (`katihar.json`) | 2,903 | 309 (10.6%) |
| BHAGALPUR (`bhagalpur.json`) | 2,845 | 1,965 (69.1%) |
| SUPAUL (`supaul.json`) | 2,697 | 1,186 (44.0%) |
| BANKA (`banka.json`) | 2,691 | 1,481 (55.0%) |
| NAWADA (`nawada.json`) | 2,677 | 859 (32.1%) |
| BEGUSARAI (`begusarai.json`) | 2,517 | 2,240 (89.0%) |
| MADHEPURA (`madhepura.json`) | 2,314 | 638 (27.6%) |
| JAMUI (`jamui.json`) | 2,240 | 1,343 (60.0%) |
| KISHANGANJ (`kishanganj.json`) | 2,224 | 927 (41.7%) |
| SAHARSA (`saharsa.json`) | 2,071 | 83 (4.0%) |
| BUXAR (`buxar.json`) | 1,919 | 787 (41.0%) |
| KAIMUR (BHABUA) (`kaimur-bhabua.json`) | 1,716 | 0 (0.0%) |
| MUNGER (`munger.json`) | 1,559 | 249 (16.0%) |
| KHAGARIA (`khagaria.json`) | 1,510 | 898 (59.5%) |
| JEHANABAD (`jehanabad.json`) | 1,262 | 722 (57.2%) |
| LAKHISARAI (`lakhisarai.json`) | 1,171 | 337 (28.8%) |
| ARWAL (`arwal.json`) | 897 | 392 (43.7%) |
| SHEIKHPURA (`sheikhpura.json`) | 775 | 633 (81.7%) |
| SHEOHAR (`sheohar.json`) | 594 | 481 (81.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).