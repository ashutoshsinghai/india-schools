# CHHATTISGARH

School-level data for **CHHATTISGARH** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 33 | 59,678 | 7,687 (12.88%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `chhattisgarh.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/chhattisgarh.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o chhattisgarh.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/chhattisgarh.zip
unzip chhattisgarh.zip
```

After unzipping, the tree is:

```
states/chhattisgarh/
  jashpur.json   # 2,736 schools
  bilaspur.json   # 2,726 schools
  raipur.json   # 2,725 schools
  … (30 more files)
```


> This state's file also includes **68** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| JASHPUR (`jashpur.json`) | 2,736 | 216 (7.9%) |
| BILASPUR (`bilaspur.json`) | 2,726 | 1,416 (51.9%) |
| RAIPUR (`raipur.json`) | 2,725 | 1,414 (51.9%) |
| RAIGARH (`raigarh.json`) | 2,705 | 4 (0.1%) |
| KANKER (`kanker.json`) | 2,658 | 2 (0.1%) |
| SURAJPUR (`surajpur.json`) | 2,623 | 85 (3.2%) |
| KORBA (`korba.json`) | 2,575 | 37 (1.4%) |
| BASTER (`baster.json`) | 2,566 | 2 (0.1%) |
| SURGUJA (`surguja.json`) | 2,464 | 2 (0.1%) |
| BALRAMPUR (`balrampur.json`) | 2,413 | 3 (0.1%) |
| MAHASAMUND (`mahasamund.json`) | 2,324 | 201 (8.6%) |
| KONDAGAON (`kondagaon.json`) | 2,120 | 597 (28.2%) |
| JANJGIR - CHAMPA (`janjgir-champa.json`) | 1,955 | 1 (0.1%) |
| KAWARDHA (`kawardha.json`) | 1,941 | 2 (0.1%) |
| DURG (`durg.json`) | 1,907 | 1,411 (74.0%) |
| BALODABAZAR (`balodabazar.json`) | 1,889 | 4 (0.2%) |
| DHAMTARI (`dhamtari.json`) | 1,798 | 58 (3.2%) |
| GARIABAND (`gariaband.json`) | 1,702 | 7 (0.4%) |
| SARANGARH-BILAIGARH (`sarangarh-bilaigarh.json`) | 1,652 | 1 (0.1%) |
| BALOD (`balod.json`) | 1,645 | 47 (2.9%) |
| RAJNANDGAON (`rajnandgaon.json`) | 1,641 | 120 (7.3%) |
| SAKTI (`sakti.json`) | 1,581 | 1 (0.1%) |
| BEMETARA (`bemetara.json`) | 1,544 | 470 (30.4%) |
| MUNGELI (`mungeli.json`) | 1,385 | 49 (3.5%) |
| BIJAPUR (`bijapur.json`) | 1,121 | 647 (57.7%) |
| SUKMA (`sukma.json`) | 1,067 | 51 (4.8%) |
| GOURELA PENDRA MARVAHI (`gourela-pendra-marvahi.json`) | 1,002 | 0 (0.0%) |
| MOHLA-MANPUR-CHOWKI (`mohla-manpur-chowki.json`) | 966 | 7 (0.7%) |
| MANENDRAGARH-CHIRMIRI-BHARATPUR (`manendragarh-chirmiri-bharatpur.json`) | 942 | 372 (39.5%) |
| DANTEWADA (`dantewada.json`) | 928 | 4 (0.4%) |
| KORIYA (`koriya.json`) | 892 | 280 (31.4%) |
| KHAIRAGARH-CHUIKHADAN-GANDAI (`khairagarh-chuikhadan-gandai.json`) | 837 | 175 (20.9%) |
| NARAYANPUR (`narayanpur.json`) | 648 | 1 (0.2%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).