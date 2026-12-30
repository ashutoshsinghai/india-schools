# RAJASTHAN

School-level data for **RAJASTHAN** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 41 | 118,910 | 47,928 (40.31%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `rajasthan.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/rajasthan.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o rajasthan.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/rajasthan.zip
unzip rajasthan.zip
```

After unzipping, the tree is:

```
states/rajasthan/
  jaipur.json   # 9,611 schools
  jodhpur.json   # 4,999 schools
  udaipur.json   # 4,503 schools
  … (38 more files)
```


> This state's file also includes **129** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| JAIPUR (`jaipur.json`) | 9,611 | 4,002 (41.6%) |
| JODHPUR (`jodhpur.json`) | 4,999 | 1,923 (38.5%) |
| UDAIPUR (`udaipur.json`) | 4,503 | 3,131 (69.5%) |
| BANSWARA (`banswara.json`) | 4,357 | 1,291 (29.6%) |
| BHILWARA (`bhilwara.json`) | 4,308 | 818 (19.0%) |
| SIKAR (`sikar.json`) | 4,108 | 307 (7.5%) |
| BIKANER (`bikaner.json`) | 4,031 | 784 (19.4%) |
| BARMER (`barmer.json`) | 3,605 | 1,400 (38.8%) |
| DUNGARPUR (`dungarpur.json`) | 3,458 | 2,385 (69.0%) |
| GANGANAGAR (`ganganagar.json`) | 3,314 | 2,043 (61.6%) |
| ALWAR (`alwar.json`) | 3,180 | 1,597 (50.2%) |
| JHUNJHUNU (`jhunjhunu.json`) | 3,146 | 1,178 (37.4%) |
| JALORE (`jalore.json`) | 2,998 | 981 (32.7%) |
| CHURU (`churu.json`) | 2,957 | 1,194 (40.4%) |
| DAUSA (`dausa.json`) | 2,867 | 985 (34.4%) |
| NAGAUR (`nagaur.json`) | 2,839 | 1,135 (40.0%) |
| CHITTORGARH (`chittorgarh.json`) | 2,762 | 1,848 (66.9%) |
| BALOTRA (`balotra.json`) | 2,723 | 1,403 (51.5%) |
| AJMER (`ajmer.json`) | 2,702 | 1,422 (52.6%) |
| TONK (`tonk.json`) | 2,699 | 117 (4.3%) |
| DIDWANA-KUCHAMAN (`didwana-kuchaman.json`) | 2,598 | 1,330 (51.2%) |
| KOTA (`kota.json`) | 2,566 | 302 (11.8%) |
| KARAULI (`karauli.json`) | 2,492 | 872 (35.0%) |
| PALI (`pali.json`) | 2,452 | 909 (37.1%) |
| RAJSAMAND (`rajsamand.json`) | 2,406 | 1,854 (77.1%) |
| JHALAWAR (`jhalawar.json`) | 2,371 | 735 (31.0%) |
| BARAN (`baran.json`) | 2,352 | 590 (25.1%) |
| HANUMANGARH (`hanumangarh.json`) | 2,307 | 895 (38.8%) |
| SAWAI MADHOPUR (`sawai-madhopur.json`) | 2,200 | 490 (22.3%) |
| PRATAPGARH (`pratapgarh.json`) | 2,188 | 1,489 (68.1%) |
| BHARATPUR (`bharatpur.json`) | 2,093 | 669 (32.0%) |
| KOTPUTLI-BEHROR (`kotputli-behror.json`) | 2,053 | 746 (36.3%) |
| BUNDI (`bundi.json`) | 2,031 | 1,454 (71.6%) |
| DHOLPUR (`dholpur.json`) | 1,973 | 719 (36.4%) |
| JAISALMER (`jaisalmer.json`) | 1,942 | 1,254 (64.6%) |
| BEAWAR (`beawar.json`) | 1,863 | 650 (34.9%) |
| PHALODI (`phalodi.json`) | 1,782 | 696 (39.1%) |
| KHAIRTHAL-TIJARA (`khairthal-tijara.json`) | 1,597 | 740 (46.3%) |
| DEEG (`deeg.json`) | 1,558 | 605 (38.8%) |
| SIROHI (`sirohi.json`) | 1,518 | 899 (59.2%) |
| SALUMBAR (`salumbar.json`) | 1,401 | 86 (6.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).