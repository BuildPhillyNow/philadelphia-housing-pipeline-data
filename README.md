# Philadelphia Housing Pipeline: open data

Every number and every counted building from the Philadelphia Housing Pipeline, Build Philly Now's report on new homes in
Philadelphia. Homes permitted, approved, built and income-restricted in every City Council district. Updated quarterly.

Report: https://buildphillynow.org/research/housing-pipeline/

**Latest edition: Third quarter 2026 (2026Q3).** Each edition is frozen once published. Numbers
that later change (permit amendments, late records, corrections) are listed in the next edition's
`restatements.csv`, with the cause.

## Editions

| Edition | Period | Data pulled |
|---|---|---|
| [2026Q3](data/2026Q3/) | Third quarter 2026 | 2026-11-04 |

## Files in each edition

| File | One row per | What it holds |
|---|---|---|
| `districts.csv` | district (or citywide), measure and period | All the figures in the edition. `geography` is a Council district, `Citywide` or `not placed`; `moe` is the Census margin of error where one applies. The report and the web page are built from this file. |
| `districts_wide.csv` | measure and period | The same numbers, one column per district. |
| `buildings.csv` | counted building | Every building counted since 2015: homes, first permit date, completion date, district, size, stories, base zoning district, neighborhood, building type, permit numbers, OPA account, address and location. Public City permit and property records only; no owner, applicant or contractor names. |
| `neighborhoods.csv` | district and neighborhood | Homes permitted (this quarter and the past four quarters) and completed (past four quarters) in each neighborhood of each district. Neighborhood outlines: OpenDataPhilly (Abaca Labs), CC BY 4.0. |
| `projects.csv` | project (one or more buildings) | Buildings grouped into projects: homes, first permit, number of buildings, district. |
| `metrics_dictionary.csv` | measure | What each measure is, its methodology section, unit and periods. Notes starting FLAG mark figures under review; GAP marks missing data. |
| `restatements.csv` | figure changed since the previous edition | Numbers from earlier editions that changed (permit amendments, late records, corrections), with the cause. |

`manifest.json` lists each file's SHA-256, size and row count, and the code version that produced it.
Measures are defined in `metrics_dictionary.csv` and in the report's methodology.

All of it comes from public City of Philadelphia permit and property records, the Census Bureau and HUD.
There are no owner, applicant or contractor names.

## License and credit

Data: [CC BY 4.0](LICENSE.txt). Credit: "Data from Build Philly Now (buildphillynow.org), CC BY 4.0."
Measures drawn from HUD's LIHTC database also carry: "Source: HUD LIHTC Database". HUD does not endorse this
report. The Build Philly Now name and logos are not licensed for reuse.

To cite an edition, use GitHub's "Cite this repository" button (from `CITATION.cff`).

## Questions and corrections

Open an issue in this repository, or write to jon@buildphillynow.org.

## Publishing an edition (Build Philly Now staff)

Run `report_hub.py --publish`, then `data_repo.py --from <website>/research/housing-pipeline --repo <this
checkout>` from `reports/housing_permitting/` in the main repo. Commit, push, and create a release tagged with
the edition (for example `2026Q3`).
