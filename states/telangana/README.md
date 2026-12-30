# TELANGANA

School-level data for **TELANGANA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng |
|---:|---:|---:|
| 33 | 61,635 | 32,941 (53.45%) |

## Sample

[`sample.json`](sample.json) — 9 real records from this state (3 schools × 3 districts). Browse it in the repo without downloading the full zip.

## Full download

**[⬇ Download `telangana.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/telangana.zip)** — click to download the full zip from the latest release.

Or via the command line:

```bash
curl -L -o telangana.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/telangana.zip
unzip telangana.zip
```

After unzipping, the tree is:

```
states/telangana/
  hyderabad.json   # 5,141 schools
  ranga-reddy.json   # 5,025 schools
  medchal-malkajgiri.json   # 3,861 schools
  … (30 more files)
```


> This state's file also includes **56** schools from central education societies (KVs, NVs, IAF-EC, Navy) that are physically located in this state, so you get a complete geographic picture. The same records also appear canonically under [networks/](../../networks/).
## Districts in this state

| District | Schools | With valid lat/lng |
|---|---:|---:|
| HYDERABAD (`hyderabad.json`) | 5,141 | 1,915 (37.2%) |
| RANGA REDDY (`ranga-reddy.json`) | 5,025 | 2,189 (43.6%) |
| MEDCHAL MALKAJGIRI (`medchal-malkajgiri.json`) | 3,861 | 1,854 (48.0%) |
| NALGONDA (`nalgonda.json`) | 2,991 | 1,308 (43.7%) |
| NIZAMABAD (`nizamabad.json`) | 2,634 | 1,847 (70.1%) |
| SANGAREDDY (`sangareddy.json`) | 2,532 | 1,103 (43.6%) |
| KHAMMAM (`khammam.json`) | 2,303 | 540 (23.4%) |
| BHADRADRI KOTHAGUDEM (`bhadradri-kothagudem.json`) | 2,200 | 1,559 (70.9%) |
| SURYAPET (`suryapet.json`) | 1,883 | 1,010 (53.6%) |
| ADILABAD (`adilabad.json`) | 1,804 | 1,214 (67.3%) |
| KARIMNAGAR (`karimnagar.json`) | 1,789 | 595 (33.3%) |
| SIDDIPET (`siddipet.json`) | 1,785 | 761 (42.6%) |
| VIKARABAD (`vikarabad.json`) | 1,697 | 1,231 (72.5%) |
| MAHABUBABAD (`mahabubabad.json`) | 1,690 | 999 (59.1%) |
| JAGITIAL (`jagitial.json`) | 1,684 | 1,131 (67.2%) |
| MANCHERIAL (`mancherial.json`) | 1,658 | 999 (60.3%) |
| MAHABUBNAGAR (`mahabubnagar.json`) | 1,654 | 1,135 (68.6%) |
| KAMAREDDY (`kamareddy.json`) | 1,650 | 1,268 (76.8%) |
| WARANGAL (`warangal.json`) | 1,636 | 846 (51.7%) |
| HANUMAKONDA (`hanumakonda.json`) | 1,552 | 616 (39.7%) |
| NAGARKURNOOL (`nagarkurnool.json`) | 1,494 | 1,064 (71.2%) |
| KUMURAM BHEEM ASIFABAD (`kumuram-bheem-asifabad.json`) | 1,490 | 851 (57.1%) |
| NIRMAL (`nirmal.json`) | 1,424 | 916 (64.3%) |
| YADADRI BHUVANAGIRI (`yadadri-bhuvanagiri.json`) | 1,364 | 809 (59.3%) |
| MEDAK (`medak.json`) | 1,359 | 1,008 (74.2%) |
| PEDDAPALLI (`peddapalli.json`) | 1,282 | 728 (56.8%) |
| WANAPARTHY (`wanaparthy.json`) | 977 | 670 (68.6%) |
| RAJANNA SIRCILLA (`rajanna-sircilla.json`) | 935 | 252 (27.0%) |
| JANGAON (`jangaon.json`) | 902 | 577 (64.0%) |
| NARAYANPET (`narayanpet.json`) | 880 | 569 (64.7%) |
| JOGULAMBA GADWAL (`jogulamba-gadwal.json`) | 800 | 383 (47.9%) |
| JAYASHANKAR BHUPALAPALLY (`jayashankar-bhupalapally.json`) | 796 | 507 (63.7%) |
| MULUGU (`mulugu.json`) | 763 | 487 (63.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).