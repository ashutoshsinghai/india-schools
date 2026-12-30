# JHARKHAND

School-level data for **JHARKHAND** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 24 | 50,048 | 16 (0.03%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `jharkhand.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/jharkhand.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o jharkhand.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/jharkhand.zip
unzip jharkhand.zip
```

After unzipping, the tree is:

```
states/jharkhand/
  giridih.json   # 4,230 schools
  ranchi.json   # 3,850 schools
  palamu.json   # 3,094 schools
  … (21 more files)
```


> This state's file also includes **70** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| GIRIDIH (`giridih.json`) | 4,230 | 1 (0.0%) |
| RANCHI (`ranchi.json`) | 3,850 | 0 (0.0%) |
| PALAMU (`palamu.json`) | 3,094 | 1 (0.0%) |
| DUMKA (`dumka.json`) | 2,765 | 2 (0.1%) |
| DHANBAD (`dhanbad.json`) | 2,752 | 1 (0.0%) |
| EAST SINGHBHUM (`east-singhbhum.json`) | 2,647 | 1 (0.0%) |
| HAZARIBAGH (`hazaribagh.json`) | 2,552 | 0 (0.0%) |
| WEST SINGHBHUM (`west-singhbhum.json`) | 2,494 | 1 (0.0%) |
| BOKARO (`bokaro.json`) | 2,472 | 2 (0.1%) |
| DEOGHAR (`deoghar.json`) | 2,436 | 0 (0.0%) |
| CHATRA (`chatra.json`) | 2,144 | 0 (0.0%) |
| GUMLA (`gumla.json`) | 2,090 | 0 (0.0%) |
| GODDA (`godda.json`) | 1,996 | 0 (0.0%) |
| GARHWA (`garhwa.json`) | 1,790 | 1 (0.1%) |
| SARAIKELA KHARSAWAN (`saraikela-kharsawan.json`) | 1,783 | 0 (0.0%) |
| SAHEBGANJ (`sahebganj.json`) | 1,624 | 4 (0.2%) |
| LATEHAR (`latehar.json`) | 1,405 | 0 (0.0%) |
| PAKUR (`pakur.json`) | 1,268 | 2 (0.2%) |
| JAMTARA (`jamtara.json`) | 1,244 | 0 (0.0%) |
| SIMDEGA (`simdega.json`) | 1,242 | 0 (0.0%) |
| KHUNTI (`khunti.json`) | 1,139 | 0 (0.0%) |
| RAMGARH (`ramgarh.json`) | 1,123 | 0 (0.0%) |
| KODERMA (`koderma.json`) | 1,097 | 0 (0.0%) |
| LOHARDAGA (`lohardaga.json`) | 811 | 0 (0.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).