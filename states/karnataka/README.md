# KARNATAKA

School-level data for **KARNATAKA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 35 | 85,176 | 70,767 (83.08%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `karnataka.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/karnataka.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o karnataka.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/karnataka.zip
unzip karnataka.zip
```

After unzipping, the tree is:

```
states/karnataka/
  bengaluru-u-south.json   # 4,387 schools
  kalburgi.json   # 4,282 schools
  vijayapura.json   # 3,977 schools
  … (32 more files)
```


> This state's file also includes **99** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| BENGALURU U SOUTH (`bengaluru-u-south.json`) | 4,387 | 3,520 (80.2%) |
| KALBURGI (`kalburgi.json`) | 4,282 | 3,627 (84.7%) |
| VIJAYAPURA (`vijayapura.json`) | 3,977 | 3,253 (81.8%) |
| MYSURU (`mysuru.json`) | 3,615 | 3,185 (88.1%) |
| HASSAN (`hassan.json`) | 3,538 | 2,953 (83.5%) |
| BELAGAVI CHIKKODI (`belagavi-chikkodi.json`) | 3,397 | 2,732 (80.4%) |
| TUMAKURU (`tumakuru.json`) | 3,236 | 2,700 (83.4%) |
| BIDAR (`bidar.json`) | 3,073 | 2,319 (75.5%) |
| BENGALURU U NORTH (`bengaluru-u-north.json`) | 3,023 | 2,133 (70.6%) |
| SHIVAMOGGA (`shivamogga.json`) | 2,953 | 2,592 (87.8%) |
| RAICHUR (`raichur.json`) | 2,778 | 2,529 (91.0%) |
| MANDYA (`mandya.json`) | 2,756 | 2,284 (82.9%) |
| KOLAR (`kolar.json`) | 2,745 | 2,326 (84.7%) |
| CHITRADURGA (`chitradurga.json`) | 2,665 | 2,360 (88.6%) |
| BELAGAVI (`belagavi.json`) | 2,578 | 2,287 (88.7%) |
| BAGALKOT (`bagalkot.json`) | 2,532 | 2,358 (93.1%) |
| HAVERI (`haveri.json`) | 2,508 | 2,004 (79.9%) |
| DAVANAGERE (`davanagere.json`) | 2,376 | 2,067 (87.0%) |
| DAKSHINA KANNADA (`dakshina-kannada.json`) | 2,336 | 1,954 (83.6%) |
| CHIKKABALLAPURA (`chikkaballapura.json`) | 2,289 | 1,923 (84.0%) |
| CHIKKAMANGALURU (`chikkamangaluru.json`) | 2,262 | 1,741 (77.0%) |
| RAMANAGARA (`ramanagara.json`) | 2,004 | 1,579 (78.8%) |
| DHARWAD (`dharwad.json`) | 1,834 | 1,673 (91.2%) |
| VIJAYANAGARA (`vijayanagara.json`) | 1,833 | 1,655 (90.3%) |
| TUMAKURU MADHUGIRI (`tumakuru-madhugiri.json`) | 1,831 | 1,549 (84.6%) |
| KOPPAL (`koppal.json`) | 1,786 | 1,378 (77.2%) |
| BENGALURU RURAL (`bengaluru-rural.json`) | 1,739 | 1,483 (85.3%) |
| YADAGIRI (`yadagiri.json`) | 1,730 | 1,058 (61.2%) |
| BALLARI (`ballari.json`) | 1,516 | 1,353 (89.2%) |
| UTTARA KANNADA SIRSI (`uttara-kannada-sirsi.json`) | 1,482 | 1,110 (74.9%) |
| UTTARA KANNADA (`uttara-kannada.json`) | 1,363 | 1,087 (79.8%) |
| UDUPI (`udupi.json`) | 1,349 | 1,106 (82.0%) |
| GADAG (`gadag.json`) | 1,328 | 1,189 (89.5%) |
| CHAMARAJANAGARA (`chamarajanagara.json`) | 1,311 | 1,123 (85.7%) |
| KODAGU (`kodagu.json`) | 764 | 577 (75.5%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).