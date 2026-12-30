# IAF EC SOCIETY

School-level data for **IAF EC SOCIETY** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 8 | 120 | 87 (72.50%) | 0.0 MB |

## Download

```bash
curl -L -o iaf-ec-society.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/iaf-ec-society.zip
unzip iaf-ec-society.zip
```

After unzipping:

```
iaf-ec-society/
  air-headquarters.json   # 9 schools
  central-air-command.json   # 10 schools
  eastern-air-command.json   # 19 schools
  … (5 more district files)
```

**SHA-256:** `0e7a64d31b8dc2ecccd34f0582bb28477b195608ca6eb650b11bbf7dc760eebc`

## Districts in this file

| District | Schools | With valid lat/lng |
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

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).