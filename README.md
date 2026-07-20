# Two-Rate Group Sequential Design: Non-Binding Futility — v2 (Fine-Grained Futility Grid)

Fine-grained sensitivity analysis for adaptive two-sample binomial proportion trials with non-binding futility rules.

## What's Different from v1?

This version uses a **finer grid of futility thresholds** designed to capture the power–ASN tradeoff with greater precision in the behaviorally important region (small effect size differences).

| Aspect | v1 | v2 |
|--------|----|----|
| **Futility threshold (a) grid** | 0, 0.091, 0.182, ..., 0.909, 1.0 (12 values) | 0, 0.001, 0.002, ..., 0.199, 0.200 (201 values) |
| **Range of a** | 0 to 1.0 | 0 to 0.2 |
| **Grid granularity** | 0.091 | 0.001 |
| **Grid scenarios** | 3 looks × 12 a values × 6 p₀ = 216 | 3 looks × 201 a values × 6 p₀ = **3,618** |

## Design Specification

Same as v1 (see below), but with **201 futility threshold values** from 0 to 0.2 instead of 12 values spanning 0 to 1.

### Original Design (v1 & v2)

- **Comparison**: two independent proportions (one-tailed, α = 0.025)
- **Power target**: 80% at H₀: p = 0.2 vs H₁: p = 0.4 (sample size: 82 per group)
- **Allocation**: 1:1 (equal group sizes)
- **Interim analysis**: single look at one of three timepoints
  - 25% of data (Type A)
  - 50% of data (Type B)
  - 75% of data (Type C)
- **Futility rule**: non-binding, O'Brien-Fleming alpha spending
  - Stop early if: (interim Z < O'B-F boundary) **AND** (p̂₁ - p̂₀ < a)

## Why Fine-Grained?

The v1 analysis showed a steep power drop as a increases from 0 to ~0.27, then a plateau. This v2 grid:

1. **Resolves the steep region** with 200 intermediate values (0 to 0.2)
2. **Identifies exact inflection points** in the power–ASN tradeoff
3. **Enables precise design selection** — you can choose a operating point with 0.001-unit precision
4. **Supports decision-making** across regulatory frameworks with different futility expectations

## Files

- `choose_v2.qmd` — Main Quarto document (fully executable)
- `README.md` — This file
- `choose_v2.html` — Rendered HTML report (generated on first render)

## Getting Started

### Requirements

Same as v1:
- **R** ≥ 4.1
- **Quarto** ≥ 1.4
- **R packages**: `tidyverse`, `gsDesign`, `parallel`, `knitr`, `kableExtra`, `ggrepel`

### Render the Document

```bash
cd ~/abfgit/choose_v2
quarto render choose_v2.qmd
```

**First render will take longer** (3,618 scenarios vs 216 in v1). Subsequent renders use cache.

### View Results

```bash
open choose_v2.html
```

The HTML will open in your default browser.

## Key Outputs

### Tables

1. **Full results by p₀** — All 3,618 (look × a × p₀) combinations with exact power and ASN
2. **Summary by criterion** — Aggregated power and ASN by the three evaluation criteria

### Plots

1. **Power and ASN vs a** — Smooth curves showing tradeoff across all 201 a values
2. **Power vs ASN frontier** — Detailed Pareto frontier with key operating points labeled
3. **Power by p₀ (50% look)** — Sensitivity across baseline rates with high-resolution a grid
4. **Power curves** — Effect size (p₁ - p₀) vs power by p₀ and interim look

## Interpreting Results

### What the Fine Grid Reveals

With 201 values spanning 0 to 0.2:

- **Steep region (a = 0 to 0.10)**: Power drops rapidly; small changes in a → large changes in power
- **Transition zone (a = 0.10 to 0.15)**: Rate of power decline slows
- **Plateau onset (a ≥ 0.15)**: Power stabilizes; additional increases in a yield minimal power loss

This finer structure is invisible in v1's 12-point grid.

### Using the Power-ASN Plot

With many more points (201 per criterion), the curves are smooth rather than step-like. You can:

- **Visually identify optimal a** for your acceptable power loss (e.g., tolerate 5% power loss for ASN savings)
- **Quantify tradeoffs precisely** using the full table outputs
- **Compare criteria** — see how much conservative ("worst p₀") design costs relative to "average p₀"

## Customization

To modify the grid without re-writing code:

```r
a_vals <- seq(0, 0.3, by = 0.0005)    # Even finer, up to 0.3
a_vals <- seq(0, 0.15, by = 0.005)    # Coarser, limited range
```

Any change to `a_vals` invalidates the cache; Quarto will re-run simulations on next render.

## Cache Management

Since v2 uses 3,618 scenarios (vs 216 in v1):

- **First render**: ~10–15 minutes (parallel on 7+ cores)
- **Cached renders**: ~30 seconds
- **Invalidate cache**: Delete `choose_v2_cache/` or modify any upstream parameter

## Comparison with v1

**Use v1 if:**
- You want a quick overview (fast render, simple grid)
- You're sampling multiple designs and don't need fine precision

**Use v2 if:**
- You're finalizing a design (fine-grained tradeoff analysis needed)
- You want to identify precise operating points
- You have computing resources (longer first render, but cached thereafter)

## References

Same as v1:
- **Group Sequential Designs**: Jennison & Turnbull (1999), *Group Sequential Methods with Applications to Clinical Trials*
- **O'Brien-Fleming Spending**: O'Brien & Fleming (1979), *Biometrika* 66(3)
- **gsDesign R package**: Keaven Anderson et al., [CRAN](https://cran.r-project.org/package=gsDesign)

---

**Created July 2026** as an extension of v1 with finer futility threshold resolution.
