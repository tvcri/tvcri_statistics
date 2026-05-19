# TVCRI Statistics

Python/Jupyter notebooks that transform raw Club Express (CE) data exports into clean CSV files for analysis in Excel. Maintained by Jim Alix, TVCRI member and volunteer.

---

## Repository Structure

```
tvcri_statistics/
├── 01_Services_Provided/       # Services Provided analysis
├── 02_MbrsVols/                # Members & Volunteers counts and ratios
├── 03_VolsServiceCategories/   # Volunteers by service category
└── ce-report-definitions/      # Club Express report definitions
```

Each analysis folder follows the same convention:

```
<folder>/
├── Data_CE_Raw/    # Raw CSV exports from Club Express (not committed)
└── Data_Clean/     # Cleaned CSV output files (not committed)
```

### ce-report-definitions

Contains pre-configured Club Express report definitions (in `.wrq.wr` format) that can be imported into Club Express Ad Hoc Reporting. These reports provide analysis-ready views of service providers, members, and scheduling data. See [ce-report-definitions/README.md](ce-report-definitions/README.md) for details on each report and upload instructions.

---

## Notebooks

### 01 — Count of Services Provided (`TVC_stats_2026.ipynb`)

**Input:** `Data_CE_Raw/TVC_ytd_<YYYY_MM>_06.csv` — year-to-date services export from Club Express.

**What it does:**
- Renames columns to snake_case
- Casts fields to appropriate types (categorical, datetime, Int32)
- Applies core counting logic: marks each service request as `Select`, `DUP` (served by two or more volunteers), or `Not Select`
- Splits round-trip rides shared between two volunteers into two one-way legs
- Adds computed fields: weekday, month, quarter, duration, and a `counter` (rides count as 2 if round-trip, 1 if one-way; errands always count as 1)
- Adds a `canc_why` field explaining why cancelled requests were not fulfilled
- Filters out Pseudo members, records entered in error, "New Member Intake" category, and "Friends" category
- Reorders columns for readability in Excel

**Output:** `Data_Clean/TVC_Stats_<YYYY_MM>_output.csv`

---

### 02 — Count of Members & Volunteers (`vols_mbrs.ipynb`)

**Inputs:**
- `Data_CE_Raw/vols_<YYYY_MM>.csv` — volunteer export from Club Express
- `Data_CE_Raw/mbrs_<YYYY_MM>.csv` — member export from Club Express

**What it does:**

*Volunteer processing:*
- Flags any volunteers not "Active and Visible" → saves `inactive.csv` for follow-up with a CE admin
- Flags volunteers without an assigned Metro area → saves `vols_no_metro.csv`
- Removes Pseudo and Village Office records
- Reclassifies non-member volunteers as "Non-Member Volunteer" in the Provider Type field
- Computes volunteer counts grouped by Metro and Provider Type, with totals and a Member-Volunteer to Total ratio

*Member processing:*
- Flags members who are inactive or missing a Metro area
- Computes member counts grouped by Metro and Member Level (Primary/Secondary/Tertiary), with totals and a Secondary-to-Primary ratio

*Merged tables:*
- Joins volunteer and member tables on Metro
- Computes Volunteers-to-Members ratio per village
- Produces a Venn-style breakdown: Member-only, Member-Volunteer, Non-Member Volunteer, and Total All Persons

**Outputs (all in `Data_Clean/`):**

| File | Contents |
|------|----------|
| `tbl_0_vols_clean_<YYYY_MM>.csv` | Cleaned volunteer data |
| `tbl_0_mbrs_clean_<YYYY_MM>.csv` | Cleaned member data |
| `tbl1_mbrs_<YYYY_MM>.csv` | Member counts & ratios by village |
| `tbl2_vols_<YYYY_MM>.csv` | Volunteer counts & ratios by village |
| `tbl3_vols_mbrs_<YYYY_MM>.csv` | Total volunteers, total members, vol:mbr ratio by village |
| `tbl4_venn_<YYYY_MM>.csv` | Venn breakdown: member-only / member-volunteer / non-member volunteer |

---

### 03 — Volunteers by Service Category (`service_categories.ipynb`)

**Input:** `Data_CE_Raw/vols_by_service_raw_<YYYY_MM>.csv` — Club Express export of volunteers eligible to receive service requests.

**What it does:**
- Renames and reorders columns
- Removes internal SRlog records (Village's own tracking entries)
- Flags volunteers who are not fully vetted → saves `Vols_not_vetted_<YYYY_MM>.csv` for follow-up with a CE admin
- Flags volunteers who are not active → saves `Vols_inactive.csv` for follow-up with a CE admin
- Sorts by Metro Area, then by Name

The four service categories tracked are: **Errands**, **Home Help**, **Rides**, and **Tech Support**.

**Output:** `Data_Clean/Vols_by_Service_clean_<YYYY_MM>.csv`

---

## Prerequisites

```
pandas
numpy
datetime
pathlib
```

Install with:
```bash
pip install pandas numpy datetime pathlib
```
or with:
```bash
uv add pandas numpy datetime pathlib

```

Python 3.9+ recommended. Notebooks are run locally in Jupyter.

---

## Usage

1. Download the relevant CE exports and place them in the appropriate `Data_CE_Raw/` folder.
2. Open the notebook in Jupyter.
3. Run all cells. File paths are computed automatically from `datetime.now()`, so no manual path editing is needed as long as CE filenames match the expected pattern.
4. Load the output CSVs from `Data_Clean/` into Excel for analysis.

---

## Data Notes

- Raw CE exports and cleaned output files are excluded from version control (see `.gitignore`).
- File paths use the current month (`YYYY_MM`) automatically, so notebooks can be re-run each month without modification.
- Several data quality checks produce flag files when issues are found; these should be reviewed and reported to the appropriate coordinator before finalizing counts.

---

*Maintained by James Alix — TVCRI member and volunteer.*
