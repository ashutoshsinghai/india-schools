# NAGALAND

School-level data for **NAGALAND** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 11 | 3,050 | 2,698 (88.46%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `nagaland.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/nagaland.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o nagaland.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/nagaland.zip
unzip nagaland.zip
```

After unzipping, the tree is:

```
states/nagaland/
  dimapur.json   # 588 schools
  mon.json   # 337 schools
  kohima.json   # 313 schools
  … (8 more files)
```


> This state's file also includes **17** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| DIMAPUR (`dimapur.json`) | 588 | 558 (94.9%) |
| MON (`mon.json`) | 337 | 313 (92.9%) |
| KOHIMA (`kohima.json`) | 313 | 270 (86.3%) |
| ZUNHEBOTO (`zunheboto.json`) | 302 | 260 (86.1%) |
| MOKOKCHUNG (`mokokchung.json`) | 293 | 254 (86.7%) |
| TUENSANG (`tuensang.json`) | 271 | 237 (87.5%) |
| PHEK (`phek.json`) | 262 | 223 (85.1%) |
| WOKHA (`wokha.json`) | 229 | 182 (79.5%) |
| PEREN (`peren.json`) | 182 | 163 (89.6%) |
| KIPHIRE (`kiphire.json`) | 157 | 133 (84.7%) |
| LONGLENG (`longleng.json`) | 116 | 105 (90.5%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).