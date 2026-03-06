# Statistical Analysis of Real-World Operations

Statistical analysis across three operational domains using MATLAB: international logistics cost modeling, soda manufacturing quality, and spring production quality control.

**University of Warwick — WMQE-15 ASAI, November 2025**

## Domains & Methods

### 1. Logistics Cost Prediction (Regression)
- Simple linear regression of logistics bill on GDP across 11 countries (R² = 0.99)
- Residual diagnostics: QQ-plots, histograms, chi-squared normality test
- Breusch–Pagan test detected heteroscedasticity (p = 0.009)
- Weighted least squares fitted to address non-constant variance
- Confidence and prediction intervals for new country estimates

### 2. Soda Manufacturing Fill Deviations (ANOVA & Poisson)
- Two-way ANOVA: 4 line speeds × 2 carbonation levels, balanced design (n = 5 per cell)
- Significant line speed effect (p = 0.006), no carbonation effect (p = 0.46), no interaction (p = 0.999)
- Levene's test for equal variance, chi-squared normality check on residuals
- Tukey post-hoc: speeds 270 and 300 significantly different from 210
- Poisson model (λ = 1.5) for equipment breakdown probabilities per shift

### 3. Training Method Comparison & Spring QC (Hypothesis Testing)
- F-test for equal variance → rejected (p = 0.046), motivating Welch's t-test
- Welch's t-test: no significant difference in mean assembly times (two-sided p = 0.12; one-sided p = 0.06)
- Normal distribution model for spring force specification limits (1.46% out-of-spec)
- One-sample t-test: mean spring rate not significantly different from 44 N target (p = 0.086)

## Files

| File | Description |
|------|-------------|
| `Assesment_2.mlx` | Complete MATLAB Live Script — all code, outputs, and figures |
| `report.pdf` | Full written report with analysis, tables, and visualizations |

## Running

Open `Assesment_2.mlx` in MATLAB (R2024a or later recommended) and run all sections. No external toolboxes are required beyond the Statistics and Machine Learning Toolbox.

## Key Results

| Analysis | Key Finding |
|----------|-------------|
| Logistics Bill Regression | R² = 0.99; WLS addresses heteroscedasticity detected by Breusch–Pagan test |
| Two-way ANOVA | Line speed significantly affects fill deviation; carbonation does not |
| Poisson model | 80.9% chance of ≤ 3 breakdowns per shift; 1.1% chance of zero over a full day |
| Welch's t-test | Computer-assisted training borderline faster (p = 0.06) but not significant at α = 0.05 |
| Spring QC | 98.54% within spec; mean not significantly different from 44 N target |
