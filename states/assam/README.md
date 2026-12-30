# ASSAM

School-level data for **ASSAM** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 35 | 75,490 | 27,927 (36.99%) | 8.5 MB |

## Download

```bash
curl -L -o assam.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/assam.zip
unzip assam.zip
```

After unzipping:

```
assam/
  bajali.json   # 720 schools
  baksa.json   # 1,643 schools
  barpeta.json   # 3,297 schools
  … (32 more district files)
```

**SHA-256:** `93171dec4140df239f9d721ca361eafc1d1fda905d0c63ddd7dca4dc16752db9`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| DHUBRI (`dhubri.json`) | 3,926 | 266 (6.8%) |
| NAGAON (`nagaon.json`) | 3,721 | 1,316 (35.4%) |
| LAKHIMPUR (`lakhimpur.json`) | 3,659 | 1,861 (50.9%) |
| KAMRUP-RURAL (`kamrup-rural.json`) | 3,537 | 2,014 (56.9%) |
| CACHAR (`cachar.json`) | 3,446 | 1,054 (30.6%) |
| HAILAKANDI (`hailakandi.json`) | 3,444 | 478 (13.9%) |
| SRIBHUMI (`sribhumi.json`) | 3,378 | 1,637 (48.5%) |
| BARPETA (`barpeta.json`) | 3,297 | 119 (3.6%) |
| KOKRAJHAR (`kokrajhar.json`) | 3,043 | 1,412 (46.4%) |
| GOALPARA (`goalpara.json`) | 2,747 | 1,399 (50.9%) |
| DHEMAJI (`dhemaji.json`) | 2,509 | 90 (3.6%) |
| DIBRUGARH (`dibrugarh.json`) | 2,445 | 335 (13.7%) |
| GOLAGHAT (`golaghat.json`) | 2,376 | 1,140 (48.0%) |
| JORHAT (`jorhat.json`) | 2,132 | 698 (32.7%) |
| TINSUKIA (`tinsukia.json`) | 2,050 | 977 (47.7%) |
| MORIGAON (`morigaon.json`) | 2,045 | 1,113 (54.4%) |
| KARBI ANGLONG (`karbi-anglong.json`) | 2,013 | 933 (46.3%) |
| UDALGURI (`udalguri.json`) | 1,977 | 1,260 (63.7%) |
| NALBARI (`nalbari.json`) | 1,934 | 94 (4.9%) |
| DARRANG (`darrang.json`) | 1,917 | 1,195 (62.3%) |
| SIBSAGAR (`sibsagar.json`) | 1,891 | 1,134 (60.0%) |
| SONITPUR (`sonitpur.json`) | 1,864 | 1,235 (66.3%) |
| BONGAIGAON (`bongaigaon.json`) | 1,713 | 1,037 (60.5%) |
| BAKSA (`baksa.json`) | 1,643 | 457 (27.8%) |
| BISWANATH (`biswanath.json`) | 1,641 | 968 (59.0%) |
| CHIRANG (`chirang.json`) | 1,442 | 150 (10.4%) |
| HOJAI (`hojai.json`) | 1,423 | 217 (15.2%) |
| KAMRUP-METRO (`kamrup-metro.json`) | 1,321 | 888 (67.2%) |
| WEST KARBI ANGLONG (`west-karbi-anglong.json`) | 1,136 | 469 (41.3%) |
| DIMA HASAO (`dima-hasao.json`) | 1,124 | 838 (74.6%) |
| TAMULPUR (`tamulpur.json`) | 1,051 | 140 (13.3%) |
| CHARAIDEO (`charaideo.json`) | 1,005 | 318 (31.6%) |
| MAJULI (`majuli.json`) | 992 | 55 (5.5%) |
| SOUTH SALMARA-MANKACHAR (`south-salmara-mankachar.json`) | 928 | 291 (31.4%) |
| BAJALI (`bajali.json`) | 720 | 339 (47.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).