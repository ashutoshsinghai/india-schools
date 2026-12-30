# TAMILNADU

School-level data for **TAMILNADU** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 38 | 60,688 | 53,721 (88.52%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `tamilnadu.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/tamilnadu.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o tamilnadu.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/tamilnadu.zip
unzip tamilnadu.zip
```

After unzipping, the tree is:

```
states/tamilnadu/
  tiruvannamalai.json   # 2,598 schools
  salem.json   # 2,528 schools
  chennai-ext-gcc.json   # 2,383 schools
  … (35 more files)
```


> This state's file also includes **60** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| TIRUVANNAMALAI (`tiruvannamalai.json`) | 2,598 | 2,493 (96.0%) |
| SALEM (`salem.json`) | 2,528 | 1,441 (57.0%) |
| CHENNAI (EXT. GCC) (`chennai-ext-gcc.json`) | 2,383 | 2,087 (87.6%) |
| MADURAI (`madurai.json`) | 2,328 | 2,108 (90.5%) |
| CUDDALORE (`cuddalore.json`) | 2,278 | 1,788 (78.5%) |
| COIMBATORE (`coimbatore.json`) | 2,169 | 2,017 (93.0%) |
| TIRUCHIRAPPALLI (`tiruchirappalli.json`) | 2,153 | 1,939 (90.1%) |
| KRISHNAGIRI (`krishnagiri.json`) | 2,100 | 2,000 (95.2%) |
| THANJAVUR (`thanjavur.json`) | 2,099 | 2,041 (97.2%) |
| TIRUVALLUR (`tiruvallur.json`) | 2,085 | 1,986 (95.3%) |
| DINDIGUL (`dindigul.json`) | 2,028 | 1,929 (95.1%) |
| TIRUPPUR (`tiruppur.json`) | 2,010 | 1,861 (92.6%) |
| PUDUKKOTTAI (`pudukkottai.json`) | 1,986 | 1,948 (98.1%) |
| THOOTHUKKUDI (`thoothukkudi.json`) | 1,924 | 1,848 (96.0%) |
| VILLUPURAM (`villupuram.json`) | 1,857 | 1,769 (95.3%) |
| ERODE (`erode.json`) | 1,817 | 1,690 (93.0%) |
| VIRUDHUNAGAR (`virudhunagar.json`) | 1,781 | 1,686 (94.7%) |
| DHARMAPURI (`dharmapuri.json`) | 1,653 | 1,582 (95.7%) |
| SIVAGANGAI (`sivagangai.json`) | 1,641 | 1,562 (95.2%) |
| CHENGALPATTU (`chengalpattu.json`) | 1,599 | 1,457 (91.1%) |
| TIRUNELVELI (`tirunelveli.json`) | 1,566 | 1,484 (94.8%) |
| RAMANATHAPURAM (`ramanathapuram.json`) | 1,547 | 162 (10.5%) |
| NAMAKKAL (`namakkal.json`) | 1,408 | 1,320 (93.8%) |
| VELLORE (`vellore.json`) | 1,323 | 1,238 (93.6%) |
| TENKASI (`tenkasi.json`) | 1,317 | 1,015 (77.1%) |
| TIRUVARUR (`tiruvarur.json`) | 1,295 | 1,264 (97.6%) |
| KANNIYAKUMARI (`kanniyakumari.json`) | 1,262 | 1,207 (95.6%) |
| KALLAKURICHI (`kallakurichi.json`) | 1,185 | 1,117 (94.3%) |
| RANIPET (`ranipet.json`) | 1,103 | 1,052 (95.4%) |
| KARUR (`karur.json`) | 1,089 | 1,018 (93.5%) |
| TIRUPATHUR (`tirupathur.json`) | 1,019 | 990 (97.2%) |
| THENI (`theni.json`) | 971 | 865 (89.1%) |
| KANCHEEPURAM (`kancheepuram.json`) | 952 | 895 (94.0%) |
| MAYILADUTHURAI (`mayiladuthurai.json`) | 850 | 823 (96.8%) |
| ARIYALUR (`ariyalur.json`) | 806 | 294 (36.5%) |
| THE NILGIRIS (`the-nilgiris.json`) | 733 | 543 (74.1%) |
| NAGAPATTINAM (`nagapattinam.json`) | 706 | 685 (97.0%) |
| PERAMBALUR (`perambalur.json`) | 539 | 517 (95.9%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).