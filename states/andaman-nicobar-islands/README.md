# ANDAMAN & NICOBAR ISLANDS

School-level data for **ANDAMAN & NICOBAR ISLANDS** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 3 | 435 | 367 (84.37%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `andaman-nicobar-islands.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/andaman-nicobar-islands.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o andaman-nicobar-islands.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/andaman-nicobar-islands.zip
unzip andaman-nicobar-islands.zip
```

After unzipping, the tree is:

```
states/andaman-nicobar-islands/
  middle-and-north-andamans.json   # 189 schools
  andamans.json   # 188 schools
  nicobars.json   # 58 schools
```


> This state's file also includes **8** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| MIDDLE AND NORTH ANDAMANS (`middle-and-north-andamans.json`) | 189 | 150 (79.4%) |
| ANDAMANS (`andamans.json`) | 188 | 172 (91.5%) |
| NICOBARS (`nicobars.json`) | 58 | 45 (77.6%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).