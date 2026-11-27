# Eagle Ford Field Development Planning (FDP) Engineering Database

**Version 1.0** | **11 Study Wells (W01–W11)** | **Synthetic History End Date: June 30, 2016**

## Overview

This repository contains an engineered, structured, and integrated petroleum engineering dataset developed for **Eagle Ford Shale field development planning (FDP)** applications. It covers 11 study wells (W01–W11) and is designed to support reservoir characterization, production analysis, well performance evaluation, data analytics, and field development planning workflows.

The dataset was developed by **Jules Andrei Florendo**, a Petroleum Engineering student at Batangas State University – The National Engineering University. It is based on the *Eagle Ford Shale, Dataset 1 (Wells 1–11)* from the SPE RTA Data Repository.

The original source data were organized, processed, structured, and supplemented where necessary to create a more integrated dataset suitable for engineering workflows. Synthetic data, assumptions, transformations, and derived parameters are distinguished and documented where applicable.

## Dataset Information

| Attribute | Description |
|---|---|
| Dataset Title | Eagle Ford Field Development Planning (FDP) Engineering Database |
| Version | 1.0 |
| Release Year | 2026 |
| Study Area | Eagle Ford Shale |
| Number of Study Wells | 11 |
| Well Identifiers | W01–W11 |
| History End Date | June 30, 2016 (synthetic calendar) |
| Discipline | Petroleum Engineering |
| Primary Applications | Reservoir characterization, production analysis, reservoir engineering, data analytics, and field development planning |
| Dataset Type | Engineered, processed, integrated, and synthetic dataset |
| Original Data Source | SPE RTA Data Repository, Eagle Ford Shale, Dataset 1 |
| Data Engineer / Author | Jules Andrei Florendo |
| Institution | Batangas State University – The National Engineering University |

## Data Provenance

The dataset originates from **Dataset 1 of the SPE RTA Data Repository's Eagle Ford Shale data**, covering Wells 1–11.

The source data serve as the foundation for this repository. Additional data engineering, restructuring, integration, derived calculations, and synthetic data generation may have been applied to support a broader field development planning workflow.

The repository aims to preserve the distinction between:

- **Original data** – information obtained from the source dataset.
- **Processed data** – original data cleaned, transformed, standardized, or restructured.
- **Derived data** – parameters or variables calculated from available data using engineering or analytical methods.
- **Synthetic data** – generated data used to supplement unavailable information or support integrated engineering workflows.
- **Assumptions** – explicitly defined values, conditions, or simplifications used where real data are unavailable or insufficient.

Details regarding data modifications, assumptions, and synthetic data generation are documented within the relevant dataset files or supporting documentation, where applicable.

## Intended Applications

The database is intended for academic, analytical, and engineering applications, including:

- Reservoir and production data analysis
- Well performance evaluation
- Reservoir characterization
- Production forecasting and decline analysis
- Field development planning
- Engineering data integration and quality control
- Python-based data analytics and visualization
- Exploratory modeling and decision-support workflows

The dataset is intended for educational, research, and analytical purposes. It should not be treated as a verified representation of actual field operating conditions or used directly for operational decisions.

## Author

**Jules Andrei Florendo**  
Petroleum Engineering Student  
Batangas State University – The National Engineering University

Portfolio: [julesflorendo.netlify.app](https://julesflorendo.netlify.app)

## Citation

If you use, reference, or build upon this dataset, please cite this repository using APA 7th edition:

Florendo, J. A. (2026). *Eagle Ford field development planning (FDP) engineering database* [Data set]. GitHub. https://github.com/julioandres5193/EAGLE-FORD-FIELD-DEVELOPMENT-SYNTHETHIC-DATASET

**In-text citation:**

- Parenthetical: (Florendo, 2026)
- Narrative: Florendo (2026)

## Source Acknowledgment

The underlying source data are attributed to the **SPE RTA Data Repository**, specifically the Eagle Ford Shale Dataset 1, covering Wells 1–11. This repository represents an independently developed data engineering and synthetic dataset built upon that source.

---

*Developed for petroleum engineering, reservoir data integration, and field development planning applications.*

**Release: 2026 | Version 1.0**
  
This database consolidates, cleans, standardizes, reconciles and further engineers the 11
provided Eagle Ford well datasets into a complete, internally consistent, FDP-ready
engineering database covering geology, petrophysics, reservoir engineering, wellbore
engineering, production operations and development planning.

**Every value is classified** (M / C / R / X / I / E / U — see §3). Where the source data
were missing, values were reconstructed with documented, defensible methods and are
**clearly flagged — synthetic values are never presented as measurements**.

---

## 1. Contents of this package

```
EAGLE_FORD_FDP_DATABASE/
├── README.md                          <- this document
├── 01_individual_wells/               <- per-well self-contained datasets (11 wells)
│   └── Wxx_FIELD/
│       ├── Wxx_well_summary.csv        * (see note A)
│       ├── Wxx_trajectory.csv          cleaned deviation survey + inclination/azimuth/X-Y
│       ├── Wxx_completion.csv          configuration history (verbatim, M)
│       ├── Wxx_frac_stages.csv         per-stage perforation/fracturing table
│       ├── Wxx_well_log_processed.las  reconstructed composite log (raw + interpreted)
│       ├── Wxx_pvt.csv                 black-oil PVT table for the well fluid
│       ├── Wxx_production_daily.csv    cleaned daily production
│       ├── Wxx_production_monthly.csv  monthly rollup
│       └── Wxx_forecast.csv            Arps decline forecast
├── 02_geological/                     well headers, tops, stratigraphy, structure grid,
│                                       geometry, faults (none), seismic status, offset wells
├── 03_petrophysical/                  petro summary, pay intervals, calibration QC, curve catalog
├── 04_reservoir_engineering/           PVT regions/anchors/summary, relperm, capillary pressure,
│                                       J-function, rock, contacts, water, aquifer, geomechanics,
│                                       initial conditions
├── 05_well_drilling/                  casing program, wellbore schematic, completion events,
│                                       frac summary, drilling schedule/costs
├── 06_production_operations/          daily (all wells), monthly (all wells), early hourly,
│                                       summary, downtime, productivity index
├── 07_field_development/              volumetrics, decline analysis, infill candidates,
│                                       scenarios, economics (assumptions/cashflow/summary/
│                                       sensitivity), facilities, model grid definition
├── 08_integrated_database/
│   └── EAGLE_FORD_FDP_MASTER.xlsx     36-sheet integrated workbook (all tabular datasets)
└── 09_data_dictionary/                data dictionary (XLSX + CSV), tables index,
                                        classification legend, units, assumptions log, references
```

**Note A:** the full well-summary parameters (all M values plus derived values with
classifications) are in `02_geological/well_headers.csv`,
`03_petrophysical/petrophysical_summary.csv`, `04_reservoir_engineering/*.csv` and the
master workbook; the classification of every column is in
`09_data_dictionary/data_dictionary.csv`.

Large tables (structure grid: 9,215 cells; daily production: 10,586 rows) are CSV-only and
are **not** duplicated in the XLSX workbook.

---

## 2. Source data inventory (what was provided)

Each of the 11 source files (`dataset_1_well_N.xlsx`) contained:

| Sheet | Content | Class |
|---|---|---|
| Well Data | ~60 static parameters (pressure, temperature, net pay, porosity, saturations, fluid gravities, PVT anchors, completion design, lateral length, perfs, spacing) plus 2–5 wellbore configuration blocks (flow path, tubing/casing IDs and footages, configuration-change days) | M |
| Deviation Survey | MD/TVD stations (110–201 per well; some files row-shuffled) | M |
| Production Data | daily (W01–W09) or hourly→daily (W02, W10, W11) oil/gas/water volumes, gas-lift volumes, casing/tubing/line pressures, pressure source, calculated sandface pressure (Beggs & Brill) | M |
| Calculated Data | cumulative oil/gas (validated exactly against summed daily volumes) | C (source) |

**Not provided in source (U):** well logs, coordinates/azimuths, calendar dates, seismic,
faults, fluid contacts, core data (permeability, relative permeability, capillary pressure),
well tests, fiscal data. These were reconstructed or estimated where needed (§5, §8).

### Study well register

| ID | Field | Well # | Pad / setting | First production* | Pi psia | Pb psia | API | GOR scf/stb | TVD ft | Lateral ft |
|---|---|---|---|---|---|---|---|---|---|---|
| W01 | OSPREY | 1 | parent, legacy completion, refracced 2013 | 2010-01-18 | 5400 | 1211 | 37.3 | 336 | 7639 | 5883 |
| W02 | HAWK | 3 | 3-well pad, exterior; 2016 shut-in | 2015-10-25 | 5650 | 1370 | 34.6 | 275 | 7517 | 10672 |
| W03 | EAGLE | 4 | single, unbounded | 2012-06-08 | 5000 | 2122 | 35.5 | 558 | 7891 | 7481 |
| W04 | KITE | 5 | child of parent area, modern completion | 2013-07-30 | 5000 | 3064 | 43.6 | 1035 | 8847 | 5086 |
| W05 | SWIFT | 6 | 2-well pad, exterior | 2013-02-01 | 5164 | 2125 | 30 | 638 | 8549 | 7479 |
| W06 | SPARROW | 7 | 2-well pad, exterior | 2013-02-01 | 5164 | 2100 | 30 | 628 | 8536 | 7346 |
| W07 | LARK | 8 | 3-well pad, exterior | 2014-05-09 | 5700 | 2455 | 30 | 762 | 8780 | 7617 |
| W08 | CARDINAL | 9 | 3-well pad, exterior | 2014-05-11 | 5900 | 2440 | 30 | 757 | 8759 | 7574 |
| W09 | JAY | 10 | 3-well pad, interior | 2014-05-10 | 5700 | 2459 | 30 | 764 | 8791 | 7624 |
| W10 | CROW | 11 | 2-well pad child, codeveloped; 2016 shut-in | 2015-07-21 | 5500 | 1764 | 42.5 | 513 | 8420 | 10950 |
| W11 | FALCON | 2 | 3-well pad, interior; 2016 shut-in | 2015-10-24 | 5700 | 1370 | 34.6 | 275 | 7502 | 9997 |

\* Synthetic calendar (E) — see §6. All other columns are measured (M).

---

## 3. Data classification system

| Code | Meaning | Count in database (approx.) |
|---|---|---|
| **M** | Measured or reported in the original source | all source well data, production, surveys |
| **C** | Calculated using analytical equations (e.g., drainage area, GOR, WCT, NTG, calibration means, X/Y) | ~30% of derived columns |
| **R** | Derived using published empirical correlations (Standing, Vasquez-Beggs, Lee, DAK z-factor, Arps) | PVT tables, forecasts |
| **X** | External cited constants from the reference handbooks (API casing sizes, matrix properties) | size maps, constants |
| **I** | Linearly interpolated / gridded (IDW, survey interpolation) | structure grid properties, TVD curve |
| **E** | Estimated or assumed (incl. all synthetic reconstruction: coordinates, calendar, logs, stress, economics) | documented in assumptions log |
| **U** | Unknown/unavailable, not reconstructed | faults, seismic, contacts, core… |

Column-level classifications are in `09_data_dictionary/` (XLSX and CSV).

---

## 4. Processing workflow (end-to-end)

```
1  AUDIT        11 xlsx files inventoried; every sheet, parameter and row count catalogued.
2  CLEAN        deviation surveys sorted/deduplicated (row order was shuffled in 4 files);
               hourly records aggregated to daily; cumulative volumes validated against the
               source Calculated Data sheets (exact match, 11/11 wells); calendar gaps flagged.
3  STANDARDIZE  field units; psia; day-since-first-production index + synthetic calendar.
4  RECONSTRUCT  coordinates/trajectories, formation tops, well logs, PVT, relperm, capillary
               pressure, geomechanics, drilling schedule (all flagged E/R, methods below).
5  CALIBRATE    every reconstruction anchored to measured values (net pay, phi, Sw, Pb, GOR,
               cumulative production) - see 03_petrophysical/log_calibration_qc.csv.
6  ENGINEER     volumetrics, Arps decline/EUR, forecasts, infill candidates, scenarios,
               facilities, economics.
7  VALIDATE     QC sheet in the master workbook; automated checks (see §9).
```

The database supports the full FDP workflow: data gathering/processing → static modeling
inputs (structure grid, zone properties, model layering) → dynamic modeling inputs (PVT,
relperm, capillary pressure, initial conditions) → history matching inputs (production,
pressures) → well placement (infill candidates) → facilities → economics.

---

## 5. Methods and equations (by dataset)

Only the three permitted references are cited: **SN22** = Srinivasan & Naraghi (2022);
**LPL16** = Lyons, Plisga & Lorenz (2016); **AIF20** = Abou-Kassem, Islam & Farouq Ali (2020).

### 5.1 Geological (02_geological)
- **Structure model (E):** planar regional SE dip, gradient 0.036 ft/ft toward azimuth 150°,
  laterals drilled NE along strike (az 45°). Eagle Ford top = landing TVD − 75 ft (uniform
  assumed landing depth in the lower EF limestone). Because each well's dip position u is
  inverted from its measured TVD, the model honors all 11 measured well tops exactly.
- **Well coordinates (E):** surface positions follow from the measured MD/TVD geometry
  (horizontal displacement by average-angle survey computation; equivalent to minimum
  curvature for the reconstructed constant azimuth). A local field grid (x East, y North, ft)
  is anchored to an assumed datum 28.9000°N, 97.9000°W (mapping only — absolute geography
  is not in the source, U).
- **Tops (C/E):** EF top from landing assumption; gross = net pay (M) / NTG (E 0.42–0.58);
  upper marl / lower limestone = 40/60 of gross (E); Austin Chalk 280–420 ft and Buda 90–140
  ft (E regional ranges). MD crossings by survey interpolation (I).
- **Structure grid (I):** 500×500 ft cells; properties (gross, NTG, phi, Sw) by
  inverse-distance weighting (power 2) from well values; fluid region by nearest-region.
- **Faults / seismic (U):** none provided; documented absence with basis in `faults.csv`
  and `seismic_interpretation.csv`.

### 5.2 Petrophysics (03_petrophysical)
- **Well logs are synthetic reconstructions (E)** — the source contains no logs. Forward
  models: density = linear rock/fluid mixing (matrix 2.68 g/cc, kerogen effect in marl);
  neutron = phi + limestone/marl offsets; GR from VSH endmembers (60 API limestone,
  135 API marl, ash spikes); P-sonic by Wyllie time-average; S-sonic from zone Vp/Vs;
  resistivity by **Archie** (a=1, m=2, n=2; Rw from assumed 200,000 ppm NaCl brine,
  chart relation + Arps temperature correction).
- **Calibration (exact):** the bed/lateral model is constructed so that (i) net pay
  thickness = measured net pay, (ii) mean porosity over net pay = measured porosity,
  (iii) mean water saturation over net pay = measured water saturation. Verified at bed
  level and at LAS-sample level (`log_calibration_qc.csv`, 11/11 PASS).
- **Cutoffs (E):** phi ≥ 0.035, VSH ≤ 0.45, Sw ≤ 0.55.
- **Permeability (E):** k(nD) = 10^(1.418 + 19.6·phi), ~250–450 nD at phi 0.05–0.063
  (matrix scale; no core control).
- LAS files are v2.0, mixed sampling (20 ft above 2000 ft, 2 ft to perf top, 10 ft lateral),
  with cutoffs and calibration anchors stored in the ~Parameter section and a full
  provenance statement in ~Other.

### 5.3 Reservoir engineering (04_reservoir_engineering)
- **PVT (R, anchored to M):** saturation pressure and solution GOR are **measured anchors**.
  Rs(P) uses the Standing (1947) shape rescaled to hit Rs(Pb) = measured GOR exactly
  (LPL16). Bo(P) = Standing; undersaturated Bo via Vasquez-Beggs compressibility; oil
  viscosity = dead-oil Andrade-type fit to handbook chart values (E) + Vasquez-Beggs
  saturated/undersaturated forms; z-factor = Dranchuk & Abou-Kassem (1975) (AIF20);
  gas viscosity = Lee et al. (1966) (LPL16). Per-well tables (01_individual_wells) and
  region summaries. A validation table compares measured Pb to the raw Standing correlation
  (deviations −1% to −43% — the measured values are preserved as anchors; the correlation
  is shown for QC only).
- **Relative permeability (R/E):** Corey-type oil-water and gas-oil curves per fluid region;
  Swi from measured water saturations (M); endpoints/exponents documented (Sorw 0.30,
  krw_max 0.25, nw 2.5, no 3.0; Sgc 0.05, Sorg 0.25, ng 2.0, nog 2.5).
- **Capillary pressure (R/E):** Brooks-Corey drainage (lambda = 2.0) scaled so Pc at the
  regional mean measured Sw equals the buoyancy pressure of mid-pay above the assumed FWL
  (100 ft below EF base, E); Leverett J-function provided for static-model initialization.
- **Contacts (U/E), aquifer (E):** no measured contacts; no water influx interpreted
  (water production = frac load + formation water; documented assessment).
- **Geomechanics (C/E):** dynamic Young's modulus and Poisson's ratio computed from the
  reconstructed sonic/density logs over pay; Shmin 0.80 psi/ft, fracture gradient
  0.95 psi/ft, Sv 1.0 psi/ft, normal-faulting regime (E).
- **Initial conditions (M):** all initial pressures and temperatures measured; all wells
  strongly undersaturated (Pi/Pb = 1.8–4.2).

### 5.4 Wells and drilling (05_well_drilling)
- **Trajectory (M/C/E):** MD/TVD measured; inclination = acos(dTVD/dMD) per segment;
  azimuth reconstructed (constant 45°); X/Y by average-angle computation. Build rates
  reported per segment.
- **Casing (M/C/X):** IDs and footages measured; interpretation verified on all wells:
  cumulative footage = reported Casing Depth (contiguous string model); nominal OD/weight
  mapped from API size tables (X). Surface/intermediate casing not in source (U).
- **Completion events (M/C):** configuration-change days measured; shut-in runs ≥3 days
  detected (C); W01 refrac event identified from the rate step-up after the 37-day
  shut-in (1081–1117 d).
- **Frac stages (C):** equal division of the measured perforated lateral; cluster counts,
  proppant and fluid totals measured, pro-rated per stage. W01 has both MODERN and
  LEGACY (pre-refrac) vintage tables (measured source values).
- **Drilling schedule (E):** documented duration model (drill days = 26 + lateral/1200;
  completion days = 10 + stages/1.6; 10 d flowback) and cost model ($2.2MM + $145/ft TD;
  completion $0.55MM + $0.22/lb proppant + $1.9/bbl fluid).

### 5.5 Production (06_production_operations)
- **Cleaning:** hourly→daily aggregation (volumes summed, pressures averaged — C);
  missing calendar days flagged NO DATA (U); zero-rate days flagged as shut-in (C).
  Cumulative oil/gas/water validate exactly against the source Calculated Data sheets.
- **Monthly rollups (C)** on the synthetic calendar; GOR/WCT computed.
- **Early hourly records preserved verbatim (M)** for W02/W10/W11.
- **Apparent productivity index (C):** q / (Pi − sandface) over the first 120 producing
  days, from measured Pi and source-calculated sandface pressures.

### 5.6 Field development (07_field_development)
- **Volumetrics (C):** OOIP = 7758·A·h·phi·(1−Sw)/Boi (LPL16) with drainage area =
  lateral × spacing; field OOIP 35.37 MMstb, EUR 2.99 MMstb, RF 8.4%.
- **Decline analysis (R):** Arps hyperbolic b–Di fitted on monthly producing-day rates
  (least squares on q^(−b)); W01 fitted on the post-refrac segment; terminal exponential
  5%/yr; economic limit 10 stb/d; 30-year cap. EUR = cumulative + forecast (verified).
  Gas forecast at final GOR; water at final WCT.
- **Infill candidates (E/C):** three 9,500-ft laterals in undeveloped corridors of the
  structure model; TVD predicted from the dip model; type-well EUR from a rate-based type
  curve (IP30 per 1000 ft from modern wells' actual early rates × 0.85 child depletion,
  b = 1.1, Di = 0.85/yr to the economic limit).
- **Economics (E/C):** BASE (deplete existing wells), INFILL (+3 wells, $8MM each),
  REFRAC (+4 restimulations, $2.5MM each, 45% of initial peak returning — OSPREY
  analogue). NPV at 10% on total project cash flow; IRR and payout on **incremental**
  cash flow. $70/bbl, $3/Mscf, 20% royalty, 7% production tax, $2.50/boe + $75k/well-yr
  OPEX. All inputs in `economics_assumptions.csv` (user-adjustable).
- **Facilities (C/E):** capacities sized from field historical peak rates with 1.3 design
  factor; supports the FDP surface-facilities workflow step.
- **Model grid definition (E):** proposed 8-layer EF layering for static/dynamic modeling.

---

## 6. Calendar reconstruction (E)

The source provides only "Time (Days)" since first production. A synthetic calendar was
anchored by setting **every well's last producing day to 2016-06-30**. Consequences that
validate the choice:

- W02/W11 (shut-in for market conditions on days 132/131) both shut in on **2016-03-02/03**;
- W10 shut in on **2016-02-28** — together matching the **February–May 2016 price trough**;
- W01's legacy completion then refrac history spans 2010–2013, consistent with the
  parent-well/child-well narrative in the source descriptions;
- pad co-development sequences (SWIFT/SPARROW 2013-02, LARK/CARDINAL/JAY 2014-05,
  HAWK/FALCON 2015-10) form a coherent development timeline.

All dates are E-classified; relative-day indices are M.

---

## 7. Units

Field-unit system throughout: ft (MD/TVD), psia, stb, Mscf, °F, scf/stb, API, fractions,
nD for matrix permeability, USD. Gas volumes at 14.7 psia / 60 °F. Full table in
`09_data_dictionary/units_standards.csv`.

---

## 8. Key assumptions and limitations

**Key assumptions (E)** — full log in `09_data_dictionary/assumptions_log.csv`:
structural dip/azimuth and landing depth; local coordinate datum; synthetic calendar;
NTG values; net-pay cutoffs; brine salinity and Rw; k-phi transform; rock compressibility;
relative-permeability endpoints; capillary model inputs; stress gradients; no aquifer;
Arps terminal decline and economic limit; all economic parameters; infill type curve and
refrac uplift; drilling/completion duration and cost models.

**Limitations (U, not reconstructed):** seismic data; fault interpretation; fluid
contacts; core-measured permeability / relative permeability / capillary pressure;
pressure-buildup or material-balance tests; absolute well coordinates and wellbore
azimuths; surface/intermediate casing; calendar dates (reconstructed instead);
separator/test conditions beyond those reported.

**Cautions for use:**
- The LAS logs are calibrated syntheses, not measurements — suitable for workflow
  demonstration, mapping initialization and consistency checks, not for rock-based
  research.
- Standing-vs-given Pb deviations (−1 to −43%) are documented; the measured values are
  the anchors used in all PVT tables.
- W02/W10/W11 have short histories (8–11 months); their Arps EURs carry correspondingly
  large uncertainty.
- W01's forecast is fitted on the post-refrac segment only.
- Economics are planning-level with flat prices; results are scenario-comparative, not
  investment-grade.
- The source water volumes appear allocated/rounded in places (repeating values); they are
  reported as measured.

---

## 9. Quality control summary

| Check | Result |
|---|---|
| Cumulative oil/gas vs source Calculated Data sheets | exact match, 11/11 wells |
| Daily aggregation preserves raw volume sums | exact, 11/11 wells |
| Log calibration vs measured net pay / phi / Sw | 11/11 PASS (bed- and sample-level) |
| Casing depth = cumulative footage | consistent contiguous-string model, all wells |
| Perforated interval = lateral length | 11/11 wells |
| EUR = cumulative + forecast | 11/11 wells |
| Deviation surveys sorted/deduplicated | 11/11 wells |
| XLSX QA pipeline (recalc/audit/validate) | 0 issues, exit 0 |

Automated QC results are also embedded in the master workbook (`Data_QC` sheet).

---

## 10. File formats and interfaces

- **CSV** (UTF-8, comma): all tabular datasets; one header row; blank cells = not
  applicable/missing (status columns make gaps explicit).
- **LAS 2.0**: one processed composite log per well (raw synthetic + interpreted curves,
  parameters with cutoffs and calibration anchors, provenance in ~Other).
- **XLSX**: master workbook (36 sheets) and data dictionary (6 sheets), styled per the
  delivery standard; large tables remain CSV-only.

---

## 11. References

1. Srinivasan, S., and Naraghi, A. R., 2022, *Petroleum Reservoir Modeling and Simulation:
   Geology, Geostatistics, and Performance Prediction*: Elsevier/Gulf Publishing.
2. Lyons, W. C., Plisga, G. J., and Lorenz, M. D. (eds.), 2016, *Standard Handbook of
   Petroleum and Natural Gas Engineering* (3rd ed.): Elsevier/Gulf Publishing.
3. Abou-Kassem, J. H., Islam, M. R., and Farouq Ali, S. M., 2020, *Petroleum Reservoir
   Simulation: The Engineering Approach*: Elsevier/Gulf Publishing.

These three references (and sources they cite) are the exclusive basis for the technical
methodologies, equations, correlations and engineering principles used in this database.

---

## 12. Quick-start

1. Open `08_integrated_database/EAGLE_FORD_FDP_MASTER.xlsx` (About sheet first).
2. For a single well, use its folder in `01_individual_wells/`.
3. For static modeling: `02_geological/structure_grid.csv` + `07_field_development/model_grid_definition.csv`
   + `04_reservoir_engineering/j_function.csv`.
4. For simulation input: PVT (`01_individual_wells/Wxx_pvt.csv`), relative permeability,
   capillary pressure, initial conditions (04).
5. For forecasting/economics: decline analysis, forecasts, scenarios (07).
6. For provenance of any column: `09_data_dictionary/data_dictionary.csv`.
