# SIKKIM

School-level data for **SIKKIM** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 6 | 1,426 | 1,029 (72.16%) | 0.2 MB |

## Download

```bash
curl -L -o sikkim.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/sikkim.zip
unzip sikkim.zip
```

After unzipping:

```
sikkim/
  gangtok.json   # 282 schools
  gyalshing.json   # 211 schools
  mangan.json   # 124 schools
  … (3 more district files)
```

**SHA-256:** `dc7c80bb6b46ff97b1d59913fc977b0cca58573a294b0de742bf93b5c45fbbf1`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| NAMCHI (`namchi.json`) | 417 | 284 (68.1%) |
| GANGTOK (`gangtok.json`) | 282 | 199 (70.6%) |
| PAKYONG (`pakyong.json`) | 220 | 122 (55.5%) |
| GYALSHING (`gyalshing.json`) | 211 | 182 (86.3%) |
| SORENG (`soreng.json`) | 172 | 142 (82.6%) |
| MANGAN (`mangan.json`) | 124 | 100 (80.6%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).