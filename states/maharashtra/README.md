# MAHARASHTRA

School-level data for **MAHARASHTRA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 36 | 116,951 | 97,887 (83.70%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `maharashtra.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/maharashtra.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o maharashtra.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/maharashtra.zip
unzip maharashtra.zip
```

After unzipping, the tree is:

```
states/maharashtra/
  pune.json   # 8,101 schools
  nashik.json   # 5,941 schools
  ahilyanagar.json   # 5,570 schools
  … (33 more files)
```


> This state's file also includes **114** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| PUNE (`pune.json`) | 8,101 | 7,002 (86.4%) |
| NASHIK (`nashik.json`) | 5,941 | 4,937 (83.1%) |
| AHILYANAGAR (`ahilyanagar.json`) | 5,570 | 5,260 (94.4%) |
| THANE (`thane.json`) | 5,285 | 4,556 (86.2%) |
| CHHATRAPATI SAMBHAJINAGAR (`chhatrapati-sambhajinagar.json`) | 5,099 | 3,076 (60.3%) |
| SOLAPUR (`solapur.json`) | 4,993 | 4,551 (91.1%) |
| NAGPUR (`nagpur.json`) | 4,391 | 2,517 (57.3%) |
| NANDED (`nanded.json`) | 4,050 | 3,400 (84.0%) |
| BID (`bid.json`) | 3,985 | 3,193 (80.1%) |
| RAIGARH (MAHARASHTRA) (`raigarh-maharashtra.json`) | 3,963 | 3,511 (88.6%) |
| SATARA (`satara.json`) | 3,952 | 3,738 (94.6%) |
| KOLHAPUR (`kolhapur.json`) | 3,890 | 3,423 (88.0%) |
| PALGHAR (`palghar.json`) | 3,644 | 3,176 (87.2%) |
| JALGAON (`jalgaon.json`) | 3,555 | 3,366 (94.7%) |
| YAVATMAL (`yavatmal.json`) | 3,474 | 3,237 (93.2%) |
| RATNAGIRI (`ratnagiri.json`) | 3,443 | 2,920 (84.8%) |
| SANGLI (`sangli.json`) | 3,149 | 2,963 (94.1%) |
| AMRAVATI (`amravati.json`) | 3,000 | 2,748 (91.6%) |
| LATUR (`latur.json`) | 2,861 | 2,689 (94.0%) |
| MUMBAI (SUBURBAN) (`mumbai-suburban.json`) | 2,804 | 2,224 (79.3%) |
| CHANDRAPUR (`chandrapur.json`) | 2,716 | 2,274 (83.7%) |
| JALNA (`jalna.json`) | 2,634 | 1,534 (58.2%) |
| BULDANA (`buldana.json`) | 2,611 | 2,286 (87.6%) |
| PARBHANI (`parbhani.json`) | 2,277 | 2,007 (88.1%) |
| NANDURBAR (`nandurbar.json`) | 2,168 | 1,941 (89.5%) |
| GADCHIROLI (`gadchiroli.json`) | 2,128 | 1,278 (60.1%) |
| DHULE (`dhule.json`) | 2,088 | 1,803 (86.4%) |
| AKOLA (`akola.json`) | 1,944 | 1,251 (64.4%) |
| MUMBAI II (`mumbai-ii.json`) | 1,937 | 1,755 (90.6%) |
| DHARASHIV (`dharashiv.json`) | 1,933 | 1,825 (94.4%) |
| SINDHUDURG (`sindhudurg.json`) | 1,797 | 1,275 (71.0%) |
| GONDIYA (`gondiya.json`) | 1,744 | 1,480 (84.9%) |
| WARDHA (`wardha.json`) | 1,550 | 1,453 (93.7%) |
| WASHIM (`washim.json`) | 1,464 | 1,143 (78.1%) |
| HINGOLI (`hingoli.json`) | 1,428 | 799 (56.0%) |
| BHANDARA (`bhandara.json`) | 1,382 | 1,296 (93.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).