# IAF EC SOCIETY

School-level data for **IAF EC SOCIETY** — one file per region, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Regions | Schools | With valid lat/lng |
|---:|---:|---:|
| 8 | 120 | 87 (72.50%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this network (3 schools × 3 regions). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `iaf-ec-society.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/iaf-ec-society.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o iaf-ec-society.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/iaf-ec-society.zip
unzip iaf-ec-society.zip
```

After unzipping, the tree is:

```
networks/iaf-ec-society/
  western-air-command.json   # 31 schools
  south-western-air-command.json   # 22 schools
  eastern-air-command.json   # 19 schools
  … (5 more files)
```

## Regions in this network

| Region | Schools | With valid lat/lng |
|---|---:|---:|
| WESTERN AIR COMMAND (`western-air-command.json`) | 31 | 24 (77.4%) |
| SOUTH WESTERN AIR COMMAND (`south-western-air-command.json`) | 22 | 22 (100.0%) |
| EASTERN AIR COMMAND (`eastern-air-command.json`) | 19 | 19 (100.0%) |
| MAINTENANCE COMMAND (`maintenance-command.json`) | 14 | 7 (50.0%) |
| CENTRAL AIR COMMAND (`central-air-command.json`) | 10 | 5 (50.0%) |
| TRAINING COMMAND (`training-command.json`) | 10 | 7 (70.0%) |
| AIR HEADQUARTERS (`air-headquarters.json`) | 9 | 3 (33.3%) |
| SOUTHERN AIR COMMAND (`southern-air-command.json`) | 5 | 0 (0.0%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).