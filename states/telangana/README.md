# TELANGANA

School-level data for **TELANGANA** — one file per district, inside a zip.

**[&larr; Back to india-schools](../../README.md)**

## At a glance

| Districts | Schools | With valid lat/lng | Zip size |
|---:|---:|---:|---:|
| 33 | 61,579 | 32,888 (53.41%) | 6.1 MB |

## Download

```bash
curl -L -o telangana.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/telangana.zip
unzip telangana.zip
```

After unzipping:

```
telangana/
  adilabad.json   # 1,803 schools
  bhadradri-kothagudem.json   # 2,199 schools
  hanumakonda.json   # 1,551 schools
  … (30 more district files)
```

**SHA-256:** `3c84bfcac2d2d4224ab9dc58e9c117f863a85b013dff8891cd8f958de9936985`

## Districts in this file

| District | Schools | With valid lat/lng |
|---|---:|---:|
| HYDERABAD (`hyderabad.json`) | 5,136 | 1,910 (37.2%) |
| RANGA REDDY (`ranga-reddy.json`) | 5,019 | 2,183 (43.5%) |
| MEDCHAL MALKAJGIRI (`medchal-malkajgiri.json`) | 3,849 | 1,843 (47.9%) |
| NALGONDA (`nalgonda.json`) | 2,988 | 1,306 (43.7%) |
| NIZAMABAD (`nizamabad.json`) | 2,631 | 1,844 (70.1%) |
| SANGAREDDY (`sangareddy.json`) | 2,530 | 1,101 (43.5%) |
| KHAMMAM (`khammam.json`) | 2,301 | 538 (23.4%) |
| BHADRADRI KOTHAGUDEM (`bhadradri-kothagudem.json`) | 2,199 | 1,558 (70.9%) |
| SURYAPET (`suryapet.json`) | 1,882 | 1,009 (53.6%) |
| ADILABAD (`adilabad.json`) | 1,803 | 1,213 (67.3%) |
| KARIMNAGAR (`karimnagar.json`) | 1,787 | 594 (33.2%) |
| SIDDIPET (`siddipet.json`) | 1,783 | 759 (42.6%) |
| VIKARABAD (`vikarabad.json`) | 1,697 | 1,231 (72.5%) |
| MAHABUBABAD (`mahabubabad.json`) | 1,689 | 998 (59.1%) |
| JAGITIAL (`jagitial.json`) | 1,682 | 1,129 (67.1%) |
| MANCHERIAL (`mancherial.json`) | 1,657 | 998 (60.2%) |
| MAHABUBNAGAR (`mahabubnagar.json`) | 1,652 | 1,133 (68.6%) |
| KAMAREDDY (`kamareddy.json`) | 1,649 | 1,267 (76.8%) |
| WARANGAL (`warangal.json`) | 1,635 | 845 (51.7%) |
| HANUMAKONDA (`hanumakonda.json`) | 1,551 | 615 (39.7%) |
| NAGARKURNOOL (`nagarkurnool.json`) | 1,493 | 1,063 (71.2%) |
| KUMURAM BHEEM ASIFABAD (`kumuram-bheem-asifabad.json`) | 1,489 | 850 (57.1%) |
| NIRMAL (`nirmal.json`) | 1,424 | 916 (64.3%) |
| YADADRI BHUVANAGIRI (`yadadri-bhuvanagiri.json`) | 1,363 | 808 (59.3%) |
| MEDAK (`medak.json`) | 1,359 | 1,008 (74.2%) |
| PEDDAPALLI (`peddapalli.json`) | 1,281 | 727 (56.8%) |
| WANAPARTHY (`wanaparthy.json`) | 976 | 669 (68.5%) |
| RAJANNA SIRCILLA (`rajanna-sircilla.json`) | 934 | 251 (26.9%) |
| JANGAON (`jangaon.json`) | 902 | 577 (64.0%) |
| NARAYANPET (`narayanpet.json`) | 880 | 569 (64.7%) |
| JOGULAMBA GADWAL (`jogulamba-gadwal.json`) | 800 | 383 (47.9%) |
| JAYASHANKAR BHUPALAPALLY (`jayashankar-bhupalapally.json`) | 796 | 507 (63.7%) |
| MULUGU (`mulugu.json`) | 762 | 486 (63.8%) |

## Schema

Every record follows the same schema as the rest of the dataset — see the [main README](../README.md#school-record-schema) for the full field list.

## Licence & citation

Dataset under [CC-BY-4.0](../../LICENSE). Underlying data: UDISE+, Ministry of Education, Government of India (https://udiseplus.gov.in).