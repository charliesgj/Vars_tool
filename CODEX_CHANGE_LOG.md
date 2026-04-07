# Codex Review Change Log

Date: 2026-04-07

This file records the targeted notebook changes made after reviewing the shared project notebook.

## Summary

- Fixed a date-validation bug so invalid date order now raises an error correctly.
- Corrected the basis-point display for the interest-rate shock output and plot label.
- Added a submission note near the user-config section clarifying that `bond` is the default mode for the assignment, while `equity` and `combined` are optional extensions.
- Added a comment on the default `START_DATE` explaining why `2008-01-02` is used by default and noting that earlier dates back to `2005-12-31` are still supported.
- Added a short explanation in the assumptions section clarifying why VaR/CVaR can be negative at long horizons.
- Updated the language style across the notebook to make the presentation more neutral and submission-ready.

## Detailed Changes

### 1. Date-validation fix

Original version:

```python
if start_ts > end_ts:
     ValueError('START_DATE must be on or before END_DATE.')
```

Updated version:

```python
if start_ts > end_ts:
    raise ValueError('START_DATE must be on or before END_DATE.')
```

Reason:

- The original code constructed a `ValueError` object but did not raise it.
- With the updated version, reversed dates are rejected correctly.

### 2. Basis-point display fix for `RATE_SHOCK_DELTA_Y`

Original behavior:

- The notebook correctly documented `0.01` as `100 bps`.
- But the printed output and plot label used `RATE_SHOCK_DELTA_Y * 100`, which displayed `0.01` as `1 bps`.

Updated behavior:

- The printed output and plot label now use `RATE_SHOCK_DELTA_Y * 10000`.
- This correctly displays `0.01` as `100 bps`.

Reason:

- `1 bp = 0.0001`
- `0.01 = 1.00% = 100 bps`

### 3. Assignment/default-mode clarification

Added note near the config table:

- `bond` is the intended default mode for the original 50-fund assignment specification.
- `equity` and `combined` are included as optional comparison extensions.

Reason:

- This keeps the notebook aligned with the project instructions while still preserving the broader functionality.

### 4. Start-date comment

Added note on the default `START_DATE` line:

- `2008-01-02` is chosen by default to improve fund availability.
- Earlier dates back to `2005-12-31` are still supported by the code.

Reason:

- The earlier date is valid, but using it slightly reduces the number of fully eligible funds with complete histories.

### 5. Negative VaR/CVaR clarification

Added note in the assumptions section:

- VaR/CVaR are computed from the empirical loss series `loss = -return`.
- At long horizons, the selected loss quantile can still be a gain, which can produce negative VaR/CVaR values.

Reason:

- This makes the long-horizon output easier to interpret and reduces confusion if a user sees a negative VaR value.

### 6. Submission-language cleanup

Updated wording in several markdown and print statements:

- Replaced review-style phrases such as `critical fix`, `Submission note`, and `per spec` with more neutral wording.
- Replaced one unrendered placeholder line, `Reported at α = {ALPHA} and α = 0.99`, with plain final text.
- Shortened the cross-universe comparison note so it reads more like report prose than development commentary.
- Revised part of the discussion section to keep the helpful `Yes` / `No` structure while making the wording more formal.

Reason:

- These edits improve the tone and readability of the notebook for submission without changing the analysis.
