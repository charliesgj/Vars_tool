# Task Brief: VaR, CVaR, and Stress Testing of a Mutual Fund Portfolio (v3)

**Course:** IEOR4703 – Monte Carlo Simulation Methods (Columbia University, Hirsa)  
**Deliverable:** A fully functional Jupyter Notebook  
**Changelog from v2:** Incorporates corrections from initial Bond-only notebook review. Fixes bootstrap logic, stress test architecture, sensitivity analysis scope, and data file naming.

---

## Objective

Build an interactive Jupyter Notebook that allows a portfolio manager to:
1. Choose a **fund universe** (`"bond"`, `"equity"`, or `"combined"`)
2. Select `d` mutual funds from that universe
3. Compute **VaR** and **CVaR** via proper Monte Carlo bootstrap simulation, with confidence intervals
4. Run **stress tests** that produce stressed VaR/CVaR values comparable to the baseline

The manager invests **$1,000,000** distributed **equally** across `d` selected funds.

---

## Data Files (located in `data/`)

> **Note on actual filenames:** The price file for bond funds is `us_bond_intermediate_core_adj_close.csv` (not `us_bond_intermediate_adj_close.csv`). The date column is named `as_of`, not the index. Rename it to `date` on load. Sector exposure columns are prefixed `fixed_inc_ps_` (e.g. `fixed_inc_ps_corporate_bond_pct_net`). The `bond_meta` file contains a spurious `Unnamed: 0` column — drop it on load.

### Price Data

| File | Description | Universe |
|------|-------------|----------|
| `us_bond_intermediate_core_adj_close.csv` | Daily adjusted close, column `as_of` = date | 50 Bond funds |
| `us_equity_adj_close.csv` | Daily adjusted close | 75 Equity funds |

**Date range:** December 31, 2005 → December 31, 2025  
**τ is in trading days.** Use 252 = 1 year, 756 = 3 years, 1260 = 5 years. Do **not** use 365.

### Auxiliary Data

| File | Description | Stress use |
|------|-------------|------------|
| `us_bond_intermediate_meta_data.csv` | Fund names, tickers, `ask_id` keys | Fund selection |
| `us_equity_intermediate_meta_data.csv` | Fund names, tickers | Fund selection |
| `us_bond_intermediate_fund_size.csv` | AUM over time | Optional filter |
| `us_equity_fund_size.csv` | AUM over time | Optional filter |
| `us_bond_intermediate_net_expense_ratio.csv` | Expense ratios | Optional |
| `us_equity_net_expense_ratio.csv` | Expense ratios | Optional |
| `us_bond_intermediate_credit_quality.csv` | Credit quality breakdown per fund (monthly) | **Credit shock** |
| `us_bond_intermediate_fixed_income_duration_yield.csv` | Modified duration & yield per fund (monthly) | **Rate shock** |
| `us_bond_intermediate_fixed_income_primary_sector.csv` | Sector allocation per bond fund (monthly) | **Sector shock (bond)** |
| `us_equity_sectors.csv` | Sector allocation per equity fund (monthly) | **Sector shock (equity)** |
| `us_equity_styles.csv` | Style allocation — growth/value/blend (monthly) | **Style shock** |
| `us_equity_economic_region_exposure.csv` | Geographic region exposure (monthly) | **Regional shock** |

> All auxiliary exposure files are **monthly snapshots** keyed by `ask_id` and `as_of` (format `%Y-%m`). Parse `as_of` with `format="%Y-%m"`. For stress testing, always use the **latest common snapshot** on or before `END_DATE` where all selected funds have data — do not silently drop funds with missing snapshots.

---

## Fund Universe Design

Controlled by a single parameter `FUND_UNIVERSE`:

| `FUND_UNIVERSE` | Pool size | Price file(s) |
|---|---|---|
| `"bond"` | 50 funds | `us_bond_intermediate_core_adj_close.csv` |
| `"equity"` | 75 funds | `us_equity_adj_close.csv` |
| `"combined"` | 125 funds | Both files, inner-joined on date |

### Combined Universe
- Merge both price DataFrames using an **inner join** on the date index. Print the number of dates lost vs. each individual file so the user is aware.
- Parameter `W_BOND` (float, 0–1): fraction of the `d` slots filled by bond funds. `n_bond = round(d * W_BOND)`, `n_equity = d - n_bond`. Default `0.5`. Ignored when `FUND_UNIVERSE != "combined"`.
- Apply bond-specific stress shocks to bond fund columns and equity-specific shocks to equity fund columns separately; then merge before recomputing the portfolio return.

---

## User-Defined Parameters

All parameters live in a single clearly-marked config cell near the top of the notebook.

| Parameter | Description | Default | Notes |
|-----------|-------------|---------|-------|
| `FUND_UNIVERSE` | Universe to draw from | `"bond"` | `"bond"`, `"equity"`, `"combined"` |
| `START_DATE` | Analysis start (after 2005-12-31) | `"2008-01-02"` | String `"YYYY-MM-DD"` |
| `END_DATE` | Analysis end (before 2024-12-31) | `"2024-12-31"` | String `"YYYY-MM-DD"` |
| `D` | Number of funds in portfolio | `10` | 1 ≤ D ≤ pool size |
| `TAU_BDAYS` | Horizon in **trading days** | `252` | 252=1yr, 756=3yr, 1260=5yr |
| `ROLLING_STEP` | Rolling step δ | `22` | 1=daily, 5=wkly, 22=monthly, 66=qtrly |
| `ALPHA` | Confidence level | `0.95` | Also report at 0.99 |
| `BOOTSTRAP_SIMULATIONS` | Bootstrap iterations | `10_000` | See §Bootstrap below |
| `REQUESTED_FUNDS` | Optional explicit fund list | `[]` | `ask_id` or ticker; length must equal D if non-empty |
| `AUTO_SELECTION_METHOD` | How to pick funds if not specified | `"random"` | `"random"` or `"first"` |
| `SELECTION_SEED` | RNG seed for reproducibility | `7` | |
| `W_BOND` | Bond fraction in combined universe | `0.5` | Ignored unless `FUND_UNIVERSE="combined"` |

> **Remove the redundant `PORTFOLIO_CAPITAL = INITIAL_CAPITAL` pattern.** Define a single constant `INITIAL_CAPITAL = 1_000_000` in the imports cell and use it everywhere. Do not re-assign it in the config cell.

---

## Step-by-Step Implementation

### Step 1 — Data Loading & Validation

```python
# Bond
bond_prices_raw = pd.read_csv("data/us_bond_intermediate_core_adj_close.csv", parse_dates=["as_of"])
bond_prices = bond_prices_raw.rename(columns={"as_of": "date"}).set_index("date").sort_index()
bond_prices = bond_prices[bond_prices.index.dayofweek < 5]   # weekdays only

bond_meta   = pd.read_csv("data/us_bond_intermediate_meta_data.csv").drop(columns=["Unnamed: 0"])
bond_sector = pd.read_csv("data/us_bond_intermediate_fixed_income_primary_sector.csv")
bond_dur    = pd.read_csv("data/us_bond_intermediate_fixed_income_duration_yield.csv")
bond_sector["as_of"] = pd.to_datetime(bond_sector["as_of"], format="%Y-%m")
bond_dur["as_of"]    = pd.to_datetime(bond_dur["as_of"],    format="%Y-%m")

# Equity (analogous)
eq_prices = pd.read_csv("data/us_equity_adj_close.csv", index_col=0, parse_dates=True).sort_index()
# ... load eq_meta, eq_sector, eq_styles, eq_region similarly

# Combined
if FUND_UNIVERSE == "combined":
    prices = bond_prices.join(eq_prices, how="inner")
    print(f"Bond dates: {len(bond_prices)}, Equity dates: {len(eq_prices)}, Inner join: {len(prices)}")
```

**Fund eligibility:** A fund is eligible only if it has **zero NaN values** over the entire `[START_DATE, END_DATE]` window after clipping. Print the eligibility table before proceeding.

### Step 2 — Horizon Returns (vectorized)

```python
# price_panel: DataFrame of selected funds, shape (T, d), clipped to [START_DATE, END_DATE]
anchor_pos  = np.arange(0, len(price_panel) - TAU_BDAYS, ROLLING_STEP)
future_pos  = anchor_pos + TAU_BDAYS
returns_arr = (price_panel.iloc[future_pos].values /
               price_panel.iloc[anchor_pos].values) - 1.0
fund_horizon_returns = pd.DataFrame(
    returns_arr,
    index=price_panel.index[anchor_pos],
    columns=price_panel.columns
)
# L = len(anchor_pos); print it so the user knows how many observations they have
```

> Use this direct index-based approach (as in the existing notebook) rather than `pct_change(periods=tau)`, which silently propagates NaNs from non-consecutive dates.

### Step 3 — Portfolio Return Series

```python
portfolio_returns = fund_horizon_returns.mean(axis=1)   # equal weight, shape (L,)
```

For `"combined"` with `W_BOND`, select `n_bond` bond funds and `n_equity` equity funds separately, then concatenate their columns before taking the mean.

### Step 4 — Bootstrap Monte Carlo VaR and CVaR ⚠️ CRITICAL FIX

The bootstrap must loop `BOOTSTRAP_SIMULATIONS` times, drawing a **same-size** resample each iteration and recording one VaR and one CVaR per draw. **Do not** compute a single quantile on one large draw.

```python
losses = -portfolio_returns.values          # positive = loss
L      = len(losses)
rng    = np.random.default_rng(SELECTION_SEED)

sim_VaR  = np.empty(BOOTSTRAP_SIMULATIONS)
sim_CVaR = np.empty(BOOTSTRAP_SIMULATIONS)

for k in range(BOOTSTRAP_SIMULATIONS):
    sample      = rng.choice(losses, size=L, replace=True)
    var_k       = np.quantile(sample, ALPHA)
    sim_VaR[k]  = var_k
    sim_CVaR[k] = sample[sample >= var_k].mean()

VaR_mean,  VaR_ci  = sim_VaR.mean(),  np.percentile(sim_VaR,  [2.5, 97.5])
CVaR_mean, CVaR_ci = sim_CVaR.mean(), np.percentile(sim_CVaR, [2.5, 97.5])
```

**Also compute and display the historical (empirical) VaR and CVaR** directly from the full sample (no bootstrap) as a cross-check alongside the bootstrap estimates.

Report in both **return terms** and **dollar terms** (`× INITIAL_CAPITAL`). Report at both `α = 0.95` and `α = 0.99`.

> **Naming convention:** Store VaR as a positive number representing the loss magnitude (e.g. `VaR = 0.08` means 8% loss). Mark this convention clearly in a comment. When plotting, the VaR cutoff line sits at `-VaR` on the return axis.

### Step 5 — Stress Testing ⚠️ CRITICAL FIX

Stress testing must **modify the historical return series** and then **rerun the full bootstrap** on the shocked series — not just produce a single point-estimate scalar.

#### 5a — Sector Shock (Bond and Equity)

```python
# sector_weights: DataFrame shape (d, n_sectors), values in [0,1], rows sum to ~1
# sector_shocks: dict of {column_name: shock_magnitude}
#   shock_magnitude is the return of that sector under stress (e.g. -0.04 = sector drops 4%)
#   fund_shock[i] = sum over sectors of (weight_i_s * shock_s)  = fund i's return impact

sector_cols   = [c for c in sector_snapshot.columns if c.startswith("fixed_inc_ps_")]
sector_w      = sector_snapshot[sector_cols].fillna(0.0) / 100.0   # convert % to fraction
shock_vec     = pd.Series(sector_shocks).reindex(sector_cols).fillna(0.0)
fund_shock    = sector_w @ shock_vec                                # Series indexed by ask_id

# Apply shock to every observation in the historical return series
shocked_fund_returns = fund_horizon_returns.copy()
for fid in selected_funds:
    shocked_fund_returns[fid] = fund_horizon_returns[fid] + fund_shock[fid]

shocked_portfolio_returns = shocked_fund_returns.mean(axis=1)
# → run full bootstrap on shocked_portfolio_returns → stressed VaR, stressed CVaR
```

#### 5b — Interest Rate Shock (Bond only)

```python
# delta_y: parallel yield shift, e.g. +0.01 = +100 bps
# mod_duration: Series indexed by ask_id, from duration_yield snapshot

for fid in selected_funds:
    shocked_fund_returns[fid] = fund_horizon_returns[fid] - mod_duration[fid] * delta_y
```

> This is a first-order (modified duration) approximation. Note in a markdown cell that convexity is ignored, which underestimates the price gain on a yield decline and overestimates the loss on a yield rise for large Δy.

#### 5c — Stress Test Output (required)

For every shock scenario, display:

1. **Side-by-side histogram**: baseline vs. stressed portfolio return distribution, with VaR cutoffs marked on both
2. **Comparison table**:

| Metric | Baseline | Stressed | Δ absolute | Δ % |
|--------|----------|----------|-----------|-----|
| VaR (return) | | | | |
| CVaR (return) | | | | |
| VaR ($) | | | | |
| CVaR ($) | | | | |

3. **Sector contribution bar chart**: each sector's weighted contribution to the stressed P/L (already present in existing notebook — keep it)

---

## Sensitivity Analysis (three required dimensions)

### 6a — Vary D (diversification sweep)

Already implemented in the existing notebook. Keep it. Plot mean VaR and mean CVaR vs. D.

For the sweep, use `BOOTSTRAP_SIMULATIONS = 2_000` per draw to control runtime (note this in a comment). Use at least 40 random draws per D value.

### 6b — Vary δ (rolling step) ⚠️ MISSING IN EXISTING NOTEBOOK

```python
delta_values = [1, 5, 22, 66]   # daily, weekly, monthly, quarterly
for delta in delta_values:
    sample = forward_return_sample(price_panel, TAU_BDAYS, rolling_step=delta)
    port_r = sample.mean(axis=1)
    # compute VaR, CVaR
    # store results
# plot VaR and CVaR vs. delta_values
```

### 6c — Vary τ (investment horizon) ⚠️ MISSING IN EXISTING NOTEBOOK

```python
tau_values = [252, 756, 1260]   # 1yr, 3yr, 5yr
for tau in tau_values:
    sample = forward_return_sample(price_panel, tau_bdays=tau, rolling_step=ROLLING_STEP)
    port_r = sample.mean(axis=1)
    # compute VaR, CVaR
    # store results
# plot VaR and CVaR vs. tau_values (label x-axis as "1yr / 3yr / 5yr")
```

> For combined universe, add a 6d sweep over `W_BOND` values `[0.0, 0.25, 0.5, 0.75, 1.0]` and plot the resulting VaR/CVaR risk surface.

---

## Notebook Structure

```
0. Imports & constants
   - All imports, INITIAL_CAPITAL = 1_000_000, DATA_DIR, PDF_ASSIGNMENT_START

1. User config (single cell — edit here only)
   - FUND_UNIVERSE, START_DATE, END_DATE, D, TAU_BDAYS, ROLLING_STEP,
     ALPHA, BOOTSTRAP_SIMULATIONS, REQUESTED_FUNDS, AUTO_SELECTION_METHOD,
     SELECTION_SEED, W_BOND

2. Stress-test config (single cell)
   - USE_DEFAULT_STRESS_SCENARIO, STRESS_REFERENCE_DATE
   - DEFAULT_SECTOR_SHOCKS, CUSTOM_SECTOR_SHOCKS
   - RATE_SHOCK_DELTA_Y  (new — for interest rate stress)

3. Data loading
   - Load price file(s) per FUND_UNIVERSE; print shapes and date ranges
   - Load all auxiliary files; parse as_of dates
   - Print data overview table

4. Parameter validation & fund eligibility
   - Validate parameter ranges
   - Build eligibility table; print it
   - Select d funds; print selected fund table

5. Historical return construction
   - Compute τ-horizon returns (vectorized index method)
   - Apply rolling step δ; print L

6. Portfolio return distribution
   - Equal-weight aggregation
   - Summary statistics table
   - Histogram + empirical CDF plot (as in existing notebook)

7. VaR and CVaR — Baseline
   - Historical (empirical) VaR and CVaR
   - Bootstrap Monte Carlo loop (BOOTSTRAP_SIMULATIONS iterations)
   - Report mean ± 95% CI at α = 0.95 and α = 0.99, in return and dollar terms

8. Sensitivity analysis
   - 8a: Vary D — diversification sweep (existing, keep)
   - 8b: Vary δ — rolling step sweep (NEW)
   - 8c: Vary τ — horizon sweep (NEW)
   - 8d: Vary W_BOND — bond/equity mix sweep (combined universe only)

9. Stress testing
   - 9a: Sector shock → shocked return series → bootstrap → comparison table + plots
   - 9b: Rate shock (bond/combined only) → shocked return series → bootstrap → comparison table
   - 9c: [Optional] Credit shock, style shock, regional shock

10. Cross-universe comparison (run all three universes with same D and τ)
    - Compare baseline VaR/CVaR and stressed VaR/CVaR across bond / equity / combined
    - One summary table and one grouped bar chart

11. Final consolidated results
    - Reproduce key numbers in one place (as in existing notebook)
    - Quick interpretation markdown

12. Discussion
    - Does annualizing returns change VaR/CVaR? (answer: no for return-based, yes for dollar-based — explain why)
    - Diversification findings
    - Stress test interpretation and model limitations (duration approximation, linear shock assumption)
```

---

## Key Technical Notes

- **Horizon return computation:** use the direct `iloc[future] / iloc[anchor] - 1` method, not `pct_change(periods=tau)`. The latter silently propagates NaN gaps on non-consecutive trading days.
- **Bootstrap loop:** must iterate `BOOTSTRAP_SIMULATIONS` times, each drawing `L` samples with replacement. A single draw of size `BOOTSTRAP_SIMULATIONS` is **not** a bootstrap — it is just a larger empirical sample.
- **Stress test architecture:** always modify the fund-level return series first, then re-aggregate to portfolio level, then re-run bootstrap. Never compute a stress result as a standalone scalar disconnected from the VaR/CVaR pipeline.
- **Shock semantics (sector):** `sector_weights` values are fractions (0–1) after dividing by 100. `shock_magnitude` is the return of that sector under stress (e.g. `-0.04` = sector loses 4%). `fund_shock = sector_weights @ shock_vector` gives each fund's return impact. Add this to each fund's historical return series.
- **Duration approximation:** `Δr_fund ≈ -ModDuration × Δy`. Valid for small Δy (< 100 bps). For larger shocks, note the limitation in a markdown cell.
- **VaR sign convention:** store all VaR and CVaR as **positive loss magnitudes**. When plotting on a return axis, negate: `ax.axvline(-VaR_return)`. Be explicit about this in a comment next to the variable definition.
- **τ unit:** always trading days. Add a comment `# 252 trading days ≈ 1 calendar year` next to every τ assignment.
- **Sweep performance:** for the D-sweep inner loop, use `BOOTSTRAP_SIMULATIONS = 2_000`; for the δ and τ sweeps use the full `BOOTSTRAP_SIMULATIONS` since there is no inner random draw loop.
- Use `np.random.default_rng(seed)` throughout; avoid the legacy `np.random.seed()` API.

---

## Deliverable Checklist

**Data & Setup**
- [ ] Correct filename `us_bond_intermediate_core_adj_close.csv` used; `as_of` column parsed and renamed to `date`
- [ ] `Unnamed: 0` dropped from bond metadata
- [ ] All auxiliary exposure files loaded with `as_of` parsed as `format="%Y-%m"`
- [ ] Fund eligibility table printed; only zero-NaN funds selected

**Return Construction**
- [ ] τ-horizon returns computed via vectorized index method (not `pct_change`)
- [ ] τ unit is trading days; 252/756/1260 used for 1yr/3yr/5yr
- [ ] Rolling step δ correctly subsamples; L printed

**VaR & CVaR**
- [ ] Bootstrap loop iterates `BOOTSTRAP_SIMULATIONS` times, each drawing L samples
- [ ] Both historical (empirical) and bootstrap VaR/CVaR reported
- [ ] 95% confidence intervals reported for bootstrap estimates
- [ ] Results at α = 0.95 and α = 0.99, in both return and dollar terms

**Sensitivity Analysis**
- [ ] D sweep implemented and plotted
- [ ] δ sweep implemented and plotted
- [ ] τ sweep implemented and plotted
- [ ] W_BOND sweep implemented for combined universe

**Stress Testing**
- [ ] Sector shock modifies fund return series; bootstrap re-run on shocked series
- [ ] Rate shock (duration-based) modifies fund return series; bootstrap re-run
- [ ] Stressed VaR/CVaR compared to baseline in a comparison table
- [ ] Side-by-side distribution plot: baseline vs. stressed
- [ ] Sector contribution bar chart

**Universes & Structure**
- [ ] All three `FUND_UNIVERSE` modes work end-to-end
- [ ] Cross-universe comparison section present
- [ ] Single config cell at top; no parameters scattered throughout
- [ ] Discussion cell addresses annualization, diversification, and stress model limitations
