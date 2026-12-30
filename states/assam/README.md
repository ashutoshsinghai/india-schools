# ASSAM

School-level data for **ASSAM** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 35 | 75,586 | 27,984 (37.02%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `assam.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/assam.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o assam.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/assam.zip
unzip assam.zip
```

After unzipping, the tree is:

```
states/assam/
  dhubri.json   # 3,928 schools
  nagaon.json   # 3,724 schools
  lakhimpur.json   # 3,661 schools
  … (32 more files)
```


> This state's file also includes **96** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| DHUBRI (`dhubri.json`) | 3,928 | 267 (6.8%) |
| NAGAON (`nagaon.json`) | 3,724 | 1,317 (35.4%) |
| LAKHIMPUR (`lakhimpur.json`) | 3,661 | 1,862 (50.9%) |
| KAMRUP-RURAL (`kamrup-rural.json`) | 3,540 | 2,016 (56.9%) |
| CACHAR (`cachar.json`) | 3,455 | 1,062 (30.7%) |
| HAILAKANDI (`hailakandi.json`) | 3,445 | 479 (13.9%) |
| SRIBHUMI (`sribhumi.json`) | 3,380 | 1,639 (48.5%) |
| BARPETA (`barpeta.json`) | 3,299 | 120 (3.6%) |
| KOKRAJHAR (`kokrajhar.json`) | 3,044 | 1,412 (46.4%) |
| GOALPARA (`goalpara.json`) | 2,749 | 1,400 (50.9%) |
| DHEMAJI (`dhemaji.json`) | 2,511 | 91 (3.6%) |
| DIBRUGARH (`dibrugarh.json`) | 2,456 | 346 (14.1%) |
| GOLAGHAT (`golaghat.json`) | 2,378 | 1,141 (48.0%) |
| JORHAT (`jorhat.json`) | 2,137 | 701 (32.8%) |
| TINSUKIA (`tinsukia.json`) | 2,054 | 981 (47.8%) |
| MORIGAON (`morigaon.json`) | 2,046 | 1,114 (54.4%) |
| KARBI ANGLONG (`karbi-anglong.json`) | 2,017 | 934 (46.3%) |
| UDALGURI (`udalguri.json`) | 1,980 | 1,263 (63.8%) |
| NALBARI (`nalbari.json`) | 1,935 | 95 (4.9%) |
| DARRANG (`darrang.json`) | 1,919 | 1,195 (62.3%) |
| SIBSAGAR (`sibsagar.json`) | 1,894 | 1,135 (59.9%) |
| SONITPUR (`sonitpur.json`) | 1,872 | 1,237 (66.1%) |
| BONGAIGAON (`bongaigaon.json`) | 1,715 | 1,038 (60.5%) |
| BAKSA (`baksa.json`) | 1,644 | 458 (27.9%) |
| BISWANATH (`biswanath.json`) | 1,642 | 969 (59.0%) |
| CHIRANG (`chirang.json`) | 1,444 | 152 (10.5%) |
| HOJAI (`hojai.json`) | 1,424 | 217 (15.2%) |
| KAMRUP-METRO (`kamrup-metro.json`) | 1,331 | 890 (66.9%) |
| WEST KARBI ANGLONG (`west-karbi-anglong.json`) | 1,138 | 470 (41.3%) |
| DIMA HASAO (`dima-hasao.json`) | 1,126 | 839 (74.5%) |
| TAMULPUR (`tamulpur.json`) | 1,052 | 140 (13.3%) |
| CHARAIDEO (`charaideo.json`) | 1,005 | 318 (31.6%) |
| MAJULI (`majuli.json`) | 993 | 56 (5.6%) |
| SOUTH SALMARA-MANKACHAR (`south-salmara-mankachar.json`) | 928 | 291 (31.4%) |
| BAJALI (`bajali.json`) | 720 | 339 (47.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).