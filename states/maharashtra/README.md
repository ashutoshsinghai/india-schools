# MAHARASHTRA

School-level data for **MAHARASHTRA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 36 | 116,837 | 97,804 (83.71%) | 14.5 MB |

## Download

```bash
curl -L -o maharashtra.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/maharashtra.zip
unzip maharashtra.zip
```

After unzipping:

```
maharashtra/
  ahilyanagar.json   # 5,566 schools
  akola.json   # 1,942 schools
  amravati.json   # 2,999 schools
  … (33 more district files)
```

**SHA-256:** `468eac23b0e939b52177084020ad42df21bb73eb10a28c110ba11e08b6c36ae3`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| PUNE (`pune.json`) | 8,080 | 6,989 (86.5%) |
| NASHIK (`nashik.json`) | 5,932 | 4,931 (83.1%) |
| AHILYANAGAR (`ahilyanagar.json`) | 5,566 | 5,259 (94.5%) |
| THANE (`thane.json`) | 5,281 | 4,553 (86.2%) |
| CHHATRAPATI SAMBHAJINAGAR (`chhatrapati-sambhajinagar.json`) | 5,097 | 3,074 (60.3%) |
| SOLAPUR (`solapur.json`) | 4,991 | 4,550 (91.2%) |
| NAGPUR (`nagpur.json`) | 4,384 | 2,513 (57.3%) |
| NANDED (`nanded.json`) | 4,048 | 3,399 (84.0%) |
| BID (`bid.json`) | 3,984 | 3,192 (80.1%) |
| RAIGARH (MAHARASHTRA) (`raigarh-maharashtra.json`) | 3,958 | 3,506 (88.6%) |
| SATARA (`satara.json`) | 3,951 | 3,737 (94.6%) |
| KOLHAPUR (`kolhapur.json`) | 3,889 | 3,422 (88.0%) |
| PALGHAR (`palghar.json`) | 3,643 | 3,175 (87.2%) |
| JALGAON (`jalgaon.json`) | 3,551 | 3,363 (94.7%) |
| YAVATMAL (`yavatmal.json`) | 3,472 | 3,235 (93.2%) |
| RATNAGIRI (`ratnagiri.json`) | 3,442 | 2,920 (84.8%) |
| SANGLI (`sangli.json`) | 3,148 | 2,962 (94.1%) |
| AMRAVATI (`amravati.json`) | 2,999 | 2,747 (91.6%) |
| LATUR (`latur.json`) | 2,859 | 2,687 (94.0%) |
| MUMBAI (SUBURBAN) (`mumbai-suburban.json`) | 2,791 | 2,214 (79.3%) |
| CHANDRAPUR (`chandrapur.json`) | 2,712 | 2,271 (83.7%) |
| JALNA (`jalna.json`) | 2,633 | 1,533 (58.2%) |
| BULDANA (`buldana.json`) | 2,610 | 2,285 (87.5%) |
| PARBHANI (`parbhani.json`) | 2,274 | 2,004 (88.1%) |
| NANDURBAR (`nandurbar.json`) | 2,166 | 1,939 (89.5%) |
| GADCHIROLI (`gadchiroli.json`) | 2,126 | 1,277 (60.1%) |
| DHULE (`dhule.json`) | 2,086 | 1,801 (86.3%) |
| AKOLA (`akola.json`) | 1,942 | 1,250 (64.4%) |
| MUMBAI II (`mumbai-ii.json`) | 1,935 | 1,754 (90.6%) |
| DHARASHIV (`dharashiv.json`) | 1,932 | 1,824 (94.4%) |
| SINDHUDURG (`sindhudurg.json`) | 1,796 | 1,274 (70.9%) |
| GONDIYA (`gondiya.json`) | 1,743 | 1,479 (84.9%) |
| WARDHA (`wardha.json`) | 1,547 | 1,451 (93.8%) |
| WASHIM (`washim.json`) | 1,462 | 1,142 (78.1%) |
| HINGOLI (`hingoli.json`) | 1,427 | 798 (55.9%) |
| BHANDARA (`bhandara.json`) | 1,380 | 1,294 (93.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).