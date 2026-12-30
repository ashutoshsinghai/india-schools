# TAMILNADU

School-level data for **TAMILNADU** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 38 | 60,628 | 53,665 (88.52%) | 7.6 MB |

## Download

```bash
curl -L -o tamilnadu.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/tamilnadu.zip
unzip tamilnadu.zip
```

After unzipping:

```
tamilnadu/
  ariyalur.json   # 806 schools
  chengalpattu.json   # 1,592 schools
  chennai-ext-gcc.json   # 2,375 schools
  … (35 more district files)
```

**SHA-256:** `48619f7802aee411039b61ec2ea77caecd9421c5944cb164392ddfaf9e4f6896`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| TIRUVANNAMALAI (`tiruvannamalai.json`) | 2,597 | 2,492 (96.0%) |
| SALEM (`salem.json`) | 2,528 | 1,441 (57.0%) |
| CHENNAI (EXT. GCC) (`chennai-ext-gcc.json`) | 2,375 | 2,079 (87.5%) |
| MADURAI (`madurai.json`) | 2,325 | 2,105 (90.5%) |
| CUDDALORE (`cuddalore.json`) | 2,277 | 1,787 (78.5%) |
| COIMBATORE (`coimbatore.json`) | 2,164 | 2,012 (93.0%) |
| TIRUCHIRAPPALLI (`tiruchirappalli.json`) | 2,150 | 1,936 (90.0%) |
| KRISHNAGIRI (`krishnagiri.json`) | 2,099 | 1,999 (95.2%) |
| THANJAVUR (`thanjavur.json`) | 2,096 | 2,040 (97.3%) |
| TIRUVALLUR (`tiruvallur.json`) | 2,080 | 1,981 (95.2%) |
| DINDIGUL (`dindigul.json`) | 2,027 | 1,928 (95.1%) |
| TIRUPPUR (`tiruppur.json`) | 2,009 | 1,860 (92.6%) |
| PUDUKKOTTAI (`pudukkottai.json`) | 1,986 | 1,948 (98.1%) |
| THOOTHUKKUDI (`thoothukkudi.json`) | 1,923 | 1,848 (96.1%) |
| VILLUPURAM (`villupuram.json`) | 1,857 | 1,769 (95.3%) |
| ERODE (`erode.json`) | 1,817 | 1,690 (93.0%) |
| VIRUDHUNAGAR (`virudhunagar.json`) | 1,780 | 1,685 (94.7%) |
| DHARMAPURI (`dharmapuri.json`) | 1,652 | 1,581 (95.7%) |
| SIVAGANGAI (`sivagangai.json`) | 1,638 | 1,559 (95.2%) |
| CHENGALPATTU (`chengalpattu.json`) | 1,592 | 1,450 (91.1%) |
| TIRUNELVELI (`tirunelveli.json`) | 1,564 | 1,482 (94.8%) |
| RAMANATHAPURAM (`ramanathapuram.json`) | 1,544 | 159 (10.3%) |
| NAMAKKAL (`namakkal.json`) | 1,408 | 1,320 (93.8%) |
| VELLORE (`vellore.json`) | 1,323 | 1,238 (93.6%) |
| TENKASI (`tenkasi.json`) | 1,317 | 1,015 (77.1%) |
| TIRUVARUR (`tiruvarur.json`) | 1,294 | 1,263 (97.6%) |
| KANNIYAKUMARI (`kanniyakumari.json`) | 1,261 | 1,206 (95.6%) |
| KALLAKURICHI (`kallakurichi.json`) | 1,185 | 1,117 (94.3%) |
| RANIPET (`ranipet.json`) | 1,100 | 1,049 (95.4%) |
| KARUR (`karur.json`) | 1,089 | 1,018 (93.5%) |
| TIRUPATHUR (`tirupathur.json`) | 1,019 | 990 (97.2%) |
| THENI (`theni.json`) | 970 | 865 (89.2%) |
| KANCHEEPURAM (`kancheepuram.json`) | 952 | 895 (94.0%) |
| MAYILADUTHURAI (`mayiladuthurai.json`) | 850 | 823 (96.8%) |
| ARIYALUR (`ariyalur.json`) | 806 | 294 (36.5%) |
| THE NILGIRIS (`the-nilgiris.json`) | 730 | 540 (74.0%) |
| NAGAPATTINAM (`nagapattinam.json`) | 706 | 685 (97.0%) |
| PERAMBALUR (`perambalur.json`) | 538 | 516 (95.9%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).