# RAJASTHAN

School-level data for **RAJASTHAN** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 41 | 118,781 | 47,801 (40.24%) | 15.4 MB |

## Download

```bash
curl -L -o rajasthan.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/rajasthan.zip
unzip rajasthan.zip
```

After unzipping:

```
rajasthan/
  ajmer.json   # 2,697 schools
  alwar.json   # 3,177 schools
  balotra.json   # 2,722 schools
  … (38 more district files)
```

**SHA-256:** `c5af4213830ef0ef2d676b8fd9c75aac896aadc4858f1adfd2b3f3c5d04977be`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| JAIPUR (`jaipur.json`) | 9,602 | 3,993 (41.6%) |
| JODHPUR (`jodhpur.json`) | 4,989 | 1,913 (38.3%) |
| UDAIPUR (`udaipur.json`) | 4,500 | 3,128 (69.5%) |
| BANSWARA (`banswara.json`) | 4,354 | 1,288 (29.6%) |
| BHILWARA (`bhilwara.json`) | 4,306 | 816 (19.0%) |
| SIKAR (`sikar.json`) | 4,106 | 305 (7.4%) |
| BIKANER (`bikaner.json`) | 4,025 | 779 (19.4%) |
| BARMER (`barmer.json`) | 3,601 | 1,396 (38.8%) |
| DUNGARPUR (`dungarpur.json`) | 3,456 | 2,383 (69.0%) |
| GANGANAGAR (`ganganagar.json`) | 3,301 | 2,031 (61.5%) |
| ALWAR (`alwar.json`) | 3,177 | 1,594 (50.2%) |
| JHUNJHUNU (`jhunjhunu.json`) | 3,142 | 1,174 (37.4%) |
| JALORE (`jalore.json`) | 2,996 | 979 (32.7%) |
| CHURU (`churu.json`) | 2,955 | 1,192 (40.3%) |
| DAUSA (`dausa.json`) | 2,864 | 982 (34.3%) |
| NAGAUR (`nagaur.json`) | 2,837 | 1,133 (39.9%) |
| CHITTORGARH (`chittorgarh.json`) | 2,760 | 1,846 (66.9%) |
| BALOTRA (`balotra.json`) | 2,722 | 1,402 (51.5%) |
| AJMER (`ajmer.json`) | 2,697 | 1,417 (52.5%) |
| TONK (`tonk.json`) | 2,695 | 113 (4.2%) |
| DIDWANA-KUCHAMAN (`didwana-kuchaman.json`) | 2,597 | 1,329 (51.2%) |
| KOTA (`kota.json`) | 2,563 | 299 (11.7%) |
| KARAULI (`karauli.json`) | 2,489 | 869 (34.9%) |
| PALI (`pali.json`) | 2,450 | 907 (37.0%) |
| RAJSAMAND (`rajsamand.json`) | 2,402 | 1,850 (77.0%) |
| JHALAWAR (`jhalawar.json`) | 2,369 | 733 (30.9%) |
| BARAN (`baran.json`) | 2,348 | 586 (25.0%) |
| HANUMANGARH (`hanumangarh.json`) | 2,305 | 893 (38.7%) |
| SAWAI MADHOPUR (`sawai-madhopur.json`) | 2,197 | 487 (22.2%) |
| PRATAPGARH (`pratapgarh.json`) | 2,186 | 1,487 (68.0%) |
| BHARATPUR (`bharatpur.json`) | 2,091 | 667 (31.9%) |
| KOTPUTLI-BEHROR (`kotputli-behror.json`) | 2,052 | 745 (36.3%) |
| BUNDI (`bundi.json`) | 2,029 | 1,452 (71.6%) |
| DHOLPUR (`dholpur.json`) | 1,971 | 717 (36.4%) |
| JAISALMER (`jaisalmer.json`) | 1,936 | 1,248 (64.5%) |
| BEAWAR (`beawar.json`) | 1,862 | 649 (34.9%) |
| PHALODI (`phalodi.json`) | 1,780 | 694 (39.0%) |
| KHAIRTHAL-TIJARA (`khairthal-tijara.json`) | 1,596 | 739 (46.3%) |
| DEEG (`deeg.json`) | 1,558 | 605 (38.8%) |
| SIROHI (`sirohi.json`) | 1,514 | 895 (59.1%) |
| SALUMBAR (`salumbar.json`) | 1,401 | 86 (6.1%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).