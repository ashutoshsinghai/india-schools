# NAGALAND

School-level data for **NAGALAND** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 11 | 3,033 | 2,683 (88.46%) | 0.3 MB |

## Download

```bash
curl -L -o nagaland.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/nagaland.zip
unzip nagaland.zip
```

After unzipping:

```
nagaland/
  dimapur.json   # 585 schools
  kiphire.json   # 156 schools
  kohima.json   # 310 schools
  … (8 more district files)
```

**SHA-256:** `e08d950ccc5becdddcf12e2a9dbef7a054c3532f59a2f64ba09e0abf3184dcae`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| DIMAPUR (`dimapur.json`) | 585 | 555 (94.9%) |
| MON (`mon.json`) | 336 | 312 (92.9%) |
| KOHIMA (`kohima.json`) | 310 | 268 (86.5%) |
| ZUNHEBOTO (`zunheboto.json`) | 300 | 258 (86.0%) |
| MOKOKCHUNG (`mokokchung.json`) | 291 | 252 (86.6%) |
| TUENSANG (`tuensang.json`) | 270 | 236 (87.4%) |
| PHEK (`phek.json`) | 261 | 223 (85.4%) |
| WOKHA (`wokha.json`) | 228 | 181 (79.4%) |
| PEREN (`peren.json`) | 181 | 162 (89.5%) |
| KIPHIRE (`kiphire.json`) | 156 | 132 (84.6%) |
| LONGLENG (`longleng.json`) | 115 | 104 (90.4%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).