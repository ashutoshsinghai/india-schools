# ANDHRA PRADESH

School-level data for **ANDHRA PRADESH** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 28 | 72,995 | 16,798 (23.01%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `andhra-pradesh.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/andhra-pradesh.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o andhra-pradesh.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/andhra-pradesh.zip
unzip andhra-pradesh.zip
```

After unzipping, the tree is:

```
states/andhra-pradesh/
  nellore.json   # 4,138 schools
  kadapa.json   # 4,130 schools
  tirupati.json   # 3,798 schools
  … (25 more files)
```


> This state's file also includes **66** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| NELLORE (`nellore.json`) | 4,138 | 2 (0.0%) |
| KADAPA (`kadapa.json`) | 4,130 | 1,969 (47.7%) |
| TIRUPATI (`tirupati.json`) | 3,798 | 2,359 (62.1%) |
| SRIKAKULAM (`srikakulam.json`) | 3,681 | 3 (0.1%) |
| SRI SATYASAI (`sri-satyasai.json`) | 3,000 | 2,468 (82.3%) |
| CHITTOOR (`chittoor.json`) | 2,994 | 2,523 (84.3%) |
| ANANTAPUR (`anantapur.json`) | 2,923 | 2,390 (81.8%) |
| ELURU (`eluru.json`) | 2,852 | 114 (4.0%) |
| ANNAMAYYA (`annamayya.json`) | 2,829 | 2 (0.1%) |
| VIZIANAGARAM (`vizianagaram.json`) | 2,804 | 1,255 (44.8%) |
| KURNOOL (`kurnool.json`) | 2,748 | 1,413 (51.4%) |
| PALNADU (`palnadu.json`) | 2,527 | 4 (0.2%) |
| PRAKASAM (`prakasam.json`) | 2,489 | 4 (0.2%) |
| KRISHNA (`krishna.json`) | 2,445 | 2 (0.1%) |
| KAKINADA (`kakinada.json`) | 2,413 | 159 (6.6%) |
| NANDYAL (`nandyal.json`) | 2,387 | 1 (0.0%) |
| WEST GODAVARI (`west-godavari.json`) | 2,380 | 0 (0.0%) |
| ANAKAPALLI (`anakapalli.json`) | 2,363 | 543 (23.0%) |
| EAST GODAVARI (`east-godavari.json`) | 2,318 | 439 (18.9%) |
| GUNTUR (`guntur.json`) | 2,304 | 2 (0.1%) |
| NTR (`ntr.json`) | 2,272 | 405 (17.8%) |
| KONASEEMA (`konaseema.json`) | 2,183 | 720 (33.0%) |
| ASR (`asr.json`) | 2,125 | 1 (0.0%) |
| MARKAPUR (`markapur.json`) | 2,085 | 2 (0.1%) |
| MANYAM (`manyam.json`) | 1,997 | 0 (0.0%) |
| VISAKHAPATNAM (`visakhapatnam.json`) | 1,959 | 15 (0.8%) |
| BAPATLA (`bapatla.json`) | 1,819 | 2 (0.1%) |
| POLAVARAM (`polavaram.json`) | 1,032 | 1 (0.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).