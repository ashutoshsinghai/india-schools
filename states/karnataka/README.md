# KARNATAKA

School-level data for **KARNATAKA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 35 | 85,077 | 70,707 (83.11%) | 9.6 MB |

## Download

```bash
curl -L -o karnataka.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/karnataka.zip
unzip karnataka.zip
```

After unzipping:

```
karnataka/
  bagalkot.json   # 2,530 schools
  ballari.json   # 1,514 schools
  belagavi-chikkodi.json   # 3,393 schools
  … (32 more district files)
```

**SHA-256:** `9c90dd71175eac681e69cbed31872add662d5a7ef7d4cf3392a799495dd2d1af`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| BENGALURU U SOUTH (`bengaluru-u-south.json`) | 4,380 | 3,517 (80.3%) |
| KALBURGI (`kalburgi.json`) | 4,279 | 3,625 (84.7%) |
| VIJAYAPURA (`vijayapura.json`) | 3,975 | 3,252 (81.8%) |
| MYSURU (`mysuru.json`) | 3,611 | 3,183 (88.1%) |
| HASSAN (`hassan.json`) | 3,536 | 2,952 (83.5%) |
| BELAGAVI CHIKKODI (`belagavi-chikkodi.json`) | 3,393 | 2,731 (80.5%) |
| TUMAKURU (`tumakuru.json`) | 3,234 | 2,700 (83.5%) |
| BIDAR (`bidar.json`) | 3,070 | 2,317 (75.5%) |
| BENGALURU U NORTH (`bengaluru-u-north.json`) | 3,008 | 2,123 (70.6%) |
| SHIVAMOGGA (`shivamogga.json`) | 2,951 | 2,591 (87.8%) |
| RAICHUR (`raichur.json`) | 2,774 | 2,527 (91.1%) |
| MANDYA (`mandya.json`) | 2,754 | 2,283 (82.9%) |
| KOLAR (`kolar.json`) | 2,743 | 2,325 (84.8%) |
| CHITRADURGA (`chitradurga.json`) | 2,663 | 2,359 (88.6%) |
| BELAGAVI (`belagavi.json`) | 2,574 | 2,286 (88.8%) |
| BAGALKOT (`bagalkot.json`) | 2,530 | 2,356 (93.1%) |
| HAVERI (`haveri.json`) | 2,506 | 2,003 (79.9%) |
| DAVANAGERE (`davanagere.json`) | 2,374 | 2,065 (87.0%) |
| DAKSHINA KANNADA (`dakshina-kannada.json`) | 2,333 | 1,952 (83.7%) |
| CHIKKABALLAPURA (`chikkaballapura.json`) | 2,287 | 1,921 (84.0%) |
| CHIKKAMANGALURU (`chikkamangaluru.json`) | 2,260 | 1,739 (76.9%) |
| RAMANAGARA (`ramanagara.json`) | 2,002 | 1,578 (78.8%) |
| TUMAKURU MADHUGIRI (`tumakuru-madhugiri.json`) | 1,831 | 1,549 (84.6%) |
| VIJAYANAGARA (`vijayanagara.json`) | 1,831 | 1,653 (90.3%) |
| DHARWAD (`dharwad.json`) | 1,829 | 1,670 (91.3%) |
| KOPPAL (`koppal.json`) | 1,783 | 1,375 (77.1%) |
| BENGALURU RURAL (`bengaluru-rural.json`) | 1,738 | 1,483 (85.3%) |
| YADAGIRI (`yadagiri.json`) | 1,728 | 1,056 (61.1%) |
| BALLARI (`ballari.json`) | 1,514 | 1,353 (89.4%) |
| UTTARA KANNADA SIRSI (`uttara-kannada-sirsi.json`) | 1,481 | 1,109 (74.9%) |
| UTTARA KANNADA (`uttara-kannada.json`) | 1,360 | 1,085 (79.8%) |
| UDUPI (`udupi.json`) | 1,347 | 1,104 (82.0%) |
| GADAG (`gadag.json`) | 1,327 | 1,188 (89.5%) |
| CHAMARAJANAGARA (`chamarajanagara.json`) | 1,309 | 1,121 (85.6%) |
| KODAGU (`kodagu.json`) | 762 | 576 (75.6%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).