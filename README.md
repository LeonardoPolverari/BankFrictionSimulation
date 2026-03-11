# Bank Friction Simulator — Thesis Code

This repository contains the complete pipeline for a thesis project studying
the impact of **geographic and informational frictions** on firms' access to
credit in Italy, using an Agent-Based Model (ABM).

---

## Repository structure

```
to_upload/
├── BankFrictionSimulator/          # Core ABM Python package
│   └── BankFrictionSimulator/
│       ├── __init__.py
│       └── hyper_fast_second_pass_eta.py   # Main simulator class
├── data/                           # Input datasets (see below)
├── 1 - data_preparation.ipynb
├── 2 - synthetic models.ipynb
├── 3 - calibration.ipynb
└── 4 - calibrated_dynamics.ipynb
```

---

## Notebooks

### 1 — `data_preparation.ipynb`

**Purpose:** Build all input datasets for the simulation from raw Italian
administrative and statistical sources.

**Steps:**

| # | What it does |
|---|---|
| 0 | Load ISTAT demographic data (population by region). |
| 1 | Load firm counts from ISTAT (`imprese italia.xlsx`); split by geography (Italy, regions, provinces); compute firms-per-capita ratios. |
| 1.2 | Load provincial production values (`Valore produzione per provincia.csv`); fit 8 candidate probability distributions to each region's binned data using MLE; select the best fit by AIC; export parameters to `data/prod_dist_by_region_correct.csv`. |
| 2.1 | Load Bank of Italy bank branch counts (`sportelli italia.xlsx`). |
| 2.2 | Load Bank of Italy new credit emissions by province (`nuove erogazioni italia.xlsx`). |
| 3 | Harmonise province names across all three datasets (firms, banks, emissions). |
| — | Load ISTAT province boundary shapefile; generate synthetic spatial coordinates for firms and bank branches using a Gaussian mixture model anchored at province centroids. |
| — | Produce a 1/10-scale spatial dataset that preserves the full-scale nearest-neighbour distance distribution; save to `data/localizzazione banche imprese_small.parquet`. |

**Key outputs:**
- `data/prod_dist_by_region_correct.csv` — fitted productivity distribution parameters by region.
- `data/localizzazione banche imprese_small.parquet` — spatial coordinates of ~50 k firms and ~3 k bank branches (1/10 scale).

---

### 2 — `synthetic models.ipynb`

**Purpose:** Validate the ABM's qualitative behaviour on a small synthetic
geography before using real Italian data. Conduct systematic parameter
sensitivity sweeps.

**Steps:**

| # | What it does |
|---|---|
| 1 | Generate a synthetic 100 km × 100 km landscape: 1 200 firms and 30 banks clustered around 5 city centres; truncated-Pareto productivities; Beta-distributed bank costs. |
| 2 | Run a baseline simulation; visualise firm state dynamics, match rate, mean accepted rate, and mean matched distance. |
| 3 | One-at-a-time sensitivity sweeps over λ (distance decay in meeting probability), φ_d (distance cost in rate formula), φ_p (productivity discount), δ (discount curvature), and σ (bank screening noise). |
| 4 | Joint (λ × φ_d) heatmap sweep. |
| 5 | Cross-city match fraction and market-tightness metrics as functions of λ and φ_d. |
| 6 | Four qualitative scenarios run on 25 independent random geographies each (mean ± 1σ bands): Sc. 1 — no frictions, one dominant bank; Sc. 2 — moderate frictions; Sc. 3 — high frictions; Sc. 4 — moderate frictions + high asymmetric information. |
| 7 | Publication-quality composite figure for thesis; cross-city and tightness comparison across scenarios. |

**Key outputs:**
- Sensitivity sweep tables and plots.
- Four-scenario composite figure (saved to `figures/`).

---

### 3 — `calibration.ipynb`

**Purpose:** Calibrate the ABM to match observed Italian lending data (provincial
credit volumes and macro-area interest rates over 10 quarters).

**Steps:**

| # | What it does |
|---|---|
| 1 | Load the 1/10-scale spatial dataset; define all geographic mappings (province → region → macro-area). |
| 2 | Build firm/bank input arrays; sample firm productivity from each region's fitted distribution; set bank costs proportional to branch counts; rescale costs so that the rate formula's percentiles fall within a realistic interest-rate range. |
| 3 | Define utility functions: `_dict_to_dense_array()` and `moment_loss()` (weighted MSE over lending volumes and interest rates). |
| 4 | Define the calibration objective function, which wraps a full ABM run and returns the moment loss; includes thread-safe kNN caching for parallel evaluation. |
| — | **Optuna TPE search** (200 trials) over (λ, φ_d, γ, φ_p, δ). |
| — | **CMA-ES** as an alternative optimiser with checkpoint/resume support. |
| 5 | Evaluate the best parameter set: compute simulated vs observed moments; per-province diagnostic table; spatial match maps for selected provinces. |
| — | Rate range diagnostic; SIR-style matching dynamics plot. |

**Calibrated parameters:**

| Parameter | Meaning |
|-----------|---------|
| λ | Distance decay in meeting probability: `P(meet) = exp(−λ · d)` |
| φ_d | Distance cost in offered rate: `rate ∝ (1 + φ_d · d)^γ` |
| γ | Curvature of the distance cost term |
| φ_p | Productivity discount coefficient: `rate ∝ 1 / (1 + φ_p · prod)^δ` |
| δ | Curvature of the productivity discount term |

**Key outputs:**
- Best calibrated parameter vector.
- Observed vs simulated moment comparison figures.

---

### 4 — `calibrated_dynamics.ipynb`

**Purpose:** Analyse the dynamics and empirical implications of the calibrated
model; run counterfactual experiments.

**Steps:**

| # | What it does |
|---|---|
| 1–2 | Load data, build model inputs (identical setup to notebook 3); configure publication plot style. |
| 3 | Load best calibrated parameters; run the final simulation; local robustness check (±10%/±20% parameter perturbations). |
| 4 | Evaluate fit: per-province weighted MSE table; firm-share naive baseline benchmark; OLS regression of simulated on observed shares (R², MAE, MAPE). |
| 5 | Four-panel comparison figure: lending volumes by region, average volumes, macro interest rates, obs-vs-sim scatter. |
| 6 | Spatial match maps for selected provinces. |
| 7 | Structural results: rate vs productivity (partial effects); rate vs distance (partial effects); box plots by productivity quantile; spatial sorting table; productivity composition by distance bins; match rate by productivity bin; rate cross-table. |
| — | Geographic analysis: choropleth of credit rationing intensity; geographic scatterplots; seed robustness check. |
| 8 | **Counterfactual analysis** — three experiments against the calibrated baseline: **CF1** southern branch expansion (redistribute bank branches to the South); **CF2** productivity convergence (southern firms adopt the northern productivity distribution); **CF3** combined. Results shown as bar charts, Lorenz curves, and local-match-by-productivity plots. |

**Key outputs:**
- Structural plots documenting the rate–productivity and rate–distance relationships.
- Credit rationing choropleth map of Italy.
- Counterfactual bar charts and Lorenz curves (saved to `figures/`).

---

## The ABM — `CreditABMSparse2Pass`

The core model is in
`BankFrictionSimulator/BankFrictionSimulator/hyper_fast_second_pass_eta.py`.

**Firm states:**

| Code | State | Meaning |
|------|-------|---------|
| 0 | Searching | Actively applying for credit |
| 1 | Matched | Loan secured |
| 2 | Unmatched | Search timed out (> `max_search_days`) |
| 3 | Idle | Not yet in the market |

**Each simulation tick:**
1. A share `p_req` of idle firms enter the market (state 3 → 0).
2. Searching firms draw meeting probabilities `exp(−λ·d)` against their
   *k* nearest banks; banks with residual capacity are eligible.
3. For each met bank, a rate is computed:
   `rate = unit_cost × (1 + φ_d·d)^γ / (1 + φ_p·prod)^δ`.
   Firms accept offers with `rate ≤ reservation_rate`, where
   `reservation_rate = ρ · productivity · (1 + η · search_days)`.
4. Multiple matching rounds (up to `max_apps_per_firm`) exhaust each
   firm's ranked preference list; banks propose to their top-scoring
   applicants; firms accept the best offer.
5. Matches are committed; bank capacity is decremented.

---

## Data sources

| File | Source |
|------|--------|
| `imprese italia.xlsx` | ISTAT — firm register counts by province, sector, and quarter |
| `sportelli italia.xlsx` | Bank of Italy — bank branch counts by province |
| `nuove erogazioni italia.xlsx` | Bank of Italy — new credit emissions by province and quarter |
| `tassi italia.xlsx` | Bank of Italy — average interest rates by macro-area and quarter |
| `Valore produzione per provincia.csv` | ISTAT — production value by class bin and province |
| `Tavole-indicatori-demografici.xlsx` | ISTAT — regional population |
| `confini province/` | ISTAT — official province boundary shapefiles (WGS84) |
| `localizzazione banche imprese_small.parquet` | Generated in notebook 1 — synthetic spatial coordinates |
| `prod_dist_by_region_correct.csv` | Generated in notebook 1 — fitted productivity distribution parameters |

---

## Requirements

```
numpy
pandas
geopandas
scipy
scikit-learn
matplotlib
seaborn
numba
optuna
cma
tqdm
shapely
pyarrow
```

Install with:
```bash
pip install -r requirements.txt
```
