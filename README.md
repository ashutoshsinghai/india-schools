<div align="center">

# india-schools

### Every school in India, in one place, ready to download.

**1,739,914 schools across 40 states and union territories, consolidated from the UDISE+ public directory. One JSON record per school, with coordinates where UDISE itself reports them. Nothing invented, nothing corrected — raw names preserved exactly as the directory has them.**

[![Data: CC-BY-4.0](https://img.shields.io/badge/data-CC--BY--4.0-blue.svg)](LICENSE) [![Schools: 1.74M](https://img.shields.io/badge/schools-1.74M-green.svg)](#coverage) [![States: 40](https://img.shields.io/badge/states-40-green.svg)](#coverage) [![Format: JSON](https://img.shields.io/badge/format-JSON-blue.svg)](#file-shape)

**[Download](#download)** &nbsp;·&nbsp; **[Schema](#school-record-schema)** &nbsp;·&nbsp; **[Coverage](#coverage)** &nbsp;·&nbsp; **[Credits](#credits)**

</div>

---

## Why this exists

If you want to do anything with India's schools — map them, count them, build an app against them, cross-check a student's school from an ID — the authoritative source is **UDISE+**, published by the Ministry of Education. But UDISE+ gives you one page at a time, behind a captcha, scoped to one district. There is no bulk download.

This repository is that bulk download. All 1.74 million schools, in one layout, published as a single release you can `curl`.

- **All of India in one shape.** Same JSON record for every school, whether it's in Delhi or the Andamans.
- **Nothing rewritten.** School names, village names and addresses are kept exactly as UDISE records them — including the typos and abbreviations. Clean it downstream to your taste.
- **Exact coordinates where UDISE has them.** About **45%** of schools carry real lat/lng; the rest are `null`. We never fabricate a point.
- **One record per school.** A central-body school (APS, KV, NV) is filed under its real geographic district by pincode, so it shows up where you look for it on a map.

## Download

The dataset lives on **[GitHub Releases](https://github.com/ashutoshsinghai/india-schools/releases/latest)**, not in the repo tree — it's about 2.7 GB uncompressed.

Two tiers per release:

| Tier | Asset | When you want this |
|---|---|---|
| All-India | `india-schools-all.zip` | You want the whole country in one shot |
| Per state | `<state-slug>.zip`, e.g. `karnataka.zip` | You only need one state — from a few MB to ~60 MB |

**One state** — pick from the [States](#states) list below, then click the download link in that state's README (every state folder has one). Or via command line:

```bash
curl -L -o karnataka.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/karnataka.zip
unzip karnataka.zip
```

**Everything** — **[⬇ Download `india-schools-all.zip` direct](https://github.com/ashutoshsinghai/india-schools/releases/latest/download/india-schools-all.zip)** (~193 MB). Or via command line:

```bash
curl -L -o india-schools-all.zip \
  https://github.com/ashutoshsinghai/india-schools/releases/latest/download/india-schools-all.zip
unzip india-schools-all.zip
```

**Scripted download** — every asset is listed in [`manifest.csv`](manifest.csv) with its school count, valid-coord percentage, byte size and SHA-256:

```bash
curl -sL https://raw.githubusercontent.com/ashutoshsinghai/india-schools/main/manifest.csv
```

After extracting any zip, the tree is the same regardless of tier:

```
<state-slug>/
  <district-slug>.json
```

## States

Every state and union territory has its own folder under [`states/`](states/) with a README (download link + district table). Structurally both are the same — one folder, one zip — but listed separately below for clarity.

### 28 States

[Andhra Pradesh](states/andhra-pradesh/) · [Arunachal Pradesh](states/arunachal-pradesh/) · [Assam](states/assam/) · [Bihar](states/bihar/) · [Chhattisgarh](states/chhattisgarh/) · [Goa](states/goa/) · [Gujarat](states/gujarat/) · [Haryana](states/haryana/) · [Himachal Pradesh](states/himachal-pradesh/) · [Jharkhand](states/jharkhand/) · [Karnataka](states/karnataka/) · [Kerala](states/kerala/) · [Madhya Pradesh](states/madhya-pradesh/) · [Maharashtra](states/maharashtra/) · [Manipur](states/manipur/) · [Meghalaya](states/meghalaya/) · [Mizoram](states/mizoram/) · [Nagaland](states/nagaland/) · [Odisha](states/odisha/) · [Punjab](states/punjab/) · [Rajasthan](states/rajasthan/) · [Sikkim](states/sikkim/) · [Tamil Nadu](states/tamilnadu/) · [Telangana](states/telangana/) · [Tripura](states/tripura/) · [Uttar Pradesh](states/uttar-pradesh/) · [Uttarakhand](states/uttarakhand/) · [West Bengal](states/west-bengal/)

### 8 Union Territories

[Andaman & Nicobar Islands](states/andaman-nicobar-islands/) · [Chandigarh](states/chandigarh/) · [Dadra & Nagar Haveli and Daman & Diu](states/dadra-nagar-haveli-and-daman-diu/) · [Delhi](states/delhi/) · [Jammu & Kashmir](states/jammu-kashmir/) · [Ladakh](states/ladakh/) · [Lakshadweep](states/lakshadweep/) · [Puducherry](states/puducherry/)

### Central education networks

These bodies run schools across the country. Each network has its own folder under [`networks/`](networks/) with a README and sample file. **Schools in a network are also included in the geographic state where they sit** (so a KV in Delhi shows up in both `delhi.zip` and `kendriya-vidyalaya-sanghathan.zip`).

[IAF EC Society](networks/iaf-ec-society/) · [Kendriya Vidyalaya Sanghathan](networks/kendriya-vidyalaya-sanghathan/) · [Navodaya Vidyalaya Samiti](networks/navodaya-vidyalaya-samiti/) · [Navy Education Society](networks/navy-education-society/)

## File shape

Each `<district-slug>.json` is a single JSON object:

```json
{
  "httpStatus": "OK",
  "status": true,
  "data": {
    "content": [ { ...school record... }, ... ]
  }
}
```

## School record schema

Every object inside `data.content` has the following fields (nulls allowed wherever UDISE itself doesn't populate the value):

| Field | Type | What it is |
|---|---|---|
| `udiseschCode` | string | 11-digit UDISE school code — the primary key |
| `schoolId` | int | UDISE internal id |
| `schoolName` | string | Name exactly as UDISE records it |
| `stateName` / `stateCd` / `stateId` | string / int | State |
| `districtName` / `districtCd` / `districtId` | string / int | District |
| `blockName` / `blockCd` / `blockId` | string / int | Development block |
| `clusterName` / `clusterCd` / `clusterId` | string / int | Educational cluster |
| `villageName` / `villWardCd` / `villageId` | string / int | Village or ward |
| `pincode` | int | Postal pincode |
| `address` | string | Street address, free-text |
| `email` | string | Contact email (often null) |
| `latitude` / `longitude` | float / null | Exact UDISE coordinates where available, else null |
| `schCategoryId` / `schCatDesc` | int / string | Category — e.g. "Pr. with Up.Pr. Sec. and H.Sec." |
| `schType` / `schTypeDesc` | int / string | Boys / Girls / Co-educational |
| `schMgmtId` / `schMgmtDesc` | int / string | Management — Govt, Private Unaided, etc. |
| `schBroadMgmtId` | int | Broad management grouping |
| `schLocRuralUrban` / `schLocDesc` | int / string | Rural / Urban |
| `classFrm` / `classTo` | int | Lowest and highest class served |
| `schoolStatus` / `schoolStatusName` | int / string | Operational status |
| `isOperational2018To19` … `isOperational2022To23` | int | Year-wise operational flags |
| `lgdStateId` / `lgdblockId` / `lgdblockName` | id / string | LGD mapping where UDISE provides it |
| `lgdvillageId` / `lgdvillName` | id / string | LGD village mapping |
| `lgdurbanlocalbodyId` / `lgdurbanlocalbodyName` | id / string | LGD urban-local-body mapping |
| `lgdwardId` / `lgdwardName` | id / string | LGD ward mapping |
| `lgdpanchayatId` / `lgdvillpanchayatName` | id / string | LGD gram-panchayat mapping |
| `schIdMerged` / `schMergedYear` | int | School-merge metadata (if the school was merged in UDISE) |
| `sessionYear` / `yearId` | int | Reference academic year |
| `lastmodifiedTime` | ISO string | When UDISE last touched this record |

## Coverage

**1,739,914 schools** across 40 state and union-territory folders. Every school has a unique `udiseschCode`; no duplicates, no blanks.

Lat/lng is reported for **779,717 schools (~45%)**. The other 55% are `null` — UDISE doesn't have coordinates for them.

Best-covered states by valid coords: Delhi (~92%), Tamil Nadu (88%), Gujarat (88%), Maharashtra (84%), Karnataka (83%).
Worst: Jharkhand, Meghalaya, Tripura, Uttar Pradesh, Chhattisgarh (<15%).

No records have `(0, 0)` or out-of-India coordinates — those were normalized to `null` because UDISE emits `(0, 0)` as a sentinel for "unknown".

## What's **not** done

So you know what you're getting:

- **No spelling corrections.** `GRREN` stays `GRREN`. Name-cleaning on Indic-script school names is risky — real Urdu words (ISLAH), place names (SAKRI, KANAD), and operator-of-choice spellings (GURDEV vs GURUDEV) look like typos but aren't. Preserving UDISE verbatim is safer.
- **No prefix stripping.** `GOVT PS KULIPOSI` stays as-is. The `GOVT` prefix carries structured info (management type) that would be lost.
- **No centroid fallback.** Missing lat/lng stays `null`. A district-centroid "approximation" at Jharkhand's ~0% coverage would look like 50,000 schools all sitting at one point — misleading. Null is honest.

Clean it however you like downstream.

## Caveats

- Free-text fields (`schoolName`, `villageName`, `address`) carry UDISE's own typos, abbreviations and mixed scripts. Normalize downstream.
- Some records have null `stateId`/`districtId`/numeric IDs (about 0.1%) — the bonus schools picked up outside the main district plan. String names (`stateName`, `districtName`) are populated.
- Historical year-wise operational flags reflect UDISE's state at the snapshot date.
- Snapshot cadence: annual. Each snapshot is a new GitHub Release; older releases stay available.

## Snapshot

Current snapshot: pulled from UDISE+ in late 2026, reflecting data current as of the 2024-25 academic year.

## Related datasets

Part of a family of open India datasets. Every school record here carries LGD codes, so it joins cleanly to the others.

- **[india-lgd](https://github.com/ashutoshsinghai/india-lgd)** — the Local Government Directory as a single SQLite file: every district, taluk, block, village, GP & ward (3.6M rows). Resolves the admin codes attached to each school.
- **[india-pincodes](https://github.com/ashutoshsinghai/india-pincodes)** — India Post pincode directory (165,627 offices) with the same admin codes, letting you look up schools near a pincode.
- **[india-boundaries](https://github.com/ashutoshsinghai/india-boundaries)** — administrative boundary polygons, state by state, from bharatlas. Useful for mapping these schools geographically.

## Licence

- **Dataset layout, schema and consolidated distribution:** [Creative Commons Attribution 4.0 International (CC-BY-4.0)](LICENSE).
- **Underlying records:** from the UDISE+ public school directory. All rights to the underlying data remain with the **Ministry of Education, Government of India**.

This repository is not affiliated with the Ministry of Education or any Government of India body.

## Credits

- **[UDISE+](https://udiseplus.gov.in)**, Ministry of Education, Government of India — the source directory that maintains every school record in India.

**If you use this dataset, please cite:**

> School data: UDISE+, Ministry of Education, Government of India
> (https://udiseplus.gov.in). Consolidated layout: ashutoshsinghai/india-schools.
