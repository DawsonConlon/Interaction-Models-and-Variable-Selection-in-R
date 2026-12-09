# DATA 603 Assignment 2: Interaction Models and Variable Selection in R

Multiple linear regression in R across four datasets. It uses dummy variables, interaction terms, and stepwise, forward, backward and best-subset selection to build and justify prediction models.

Completed for DATA 603 in the Master of Data Science and Analytics program at the University of Calgary.

## What's covered

| Problem | Dataset | Question | Methods | Final model |
|---------------|---------------|---------------|---------------|---------------|
| 1 | Tire wear (`tires.csv`) | Does tire type change how average speed affects tread wear? | Dummy coding, individual t-tests, partial F-test, confidence interval | Type × speed interaction model, adj. R² = 0.960 |
| 2 | Depression treatment (`MentalHealth.csv`) | Does treatment effectiveness depend on patient age differently for each method? | Interaction scatter plot (ggplot2), t-tests, hierarchy principle, sub-models per method | Age × method interaction, with separate slopes for methods A, B and C |
| 3 | Road contract bids (`FLAG2.txt`) | Which factors predict the lowest bid on a road construction contract? | Stepwise, forward and backward selection (olsrr), partial F-test, interaction stepwise, RSE comparison | Interaction model, adj. R² = 0.9789 (RSE 264,800 vs 279,700 for the main-effects model) |
| 4 | Caregiver burden (`KBI.csv`) | Which caregiver and patient factors predict caregiver burden? | Stepwise and best-subset selection (adj. R², Cp, AIC), interaction tests, backward selection | `BURDEN ~ CGDUR + MEM + SOCIALSU` with no interactions |

Each problem states its hypotheses, reports the test statistic and p-value, and gives a plain-language interpretation of the coefficients.

## Problem walkthroughs

All tests use α = 0.05 unless stated otherwise. RSE is the residual standard error, in the response variable's units.

### Problem 1: Tire wear

**Initial model:** additive model with tire type (dummy-coded, type A = baseline) and average speed.

$$
\widehat{\text{wear}} = -0.644 + 0.173X_{\text{typeB}} + 0.0113X_{\text{ave}}
$$

| Adj. R² | RSE    | F-statistic            |
|---------|--------|------------------------|
| 0.8844  | 0.0538 | 532.83 on 2 and 137 df |

**Method:** 1. Individual t-tests showed both main effects were significant (type t = 18.44, ave t = 21.94, both p ≈ 0).

2\. Added a type × speed interaction. Its t-test was significant (t = 16.11, p ≈ 0).

3\. A partial F-test comparing the additive and interaction models confirmed the interaction should stay (F = 259.52 on 1 and 136 df, p ≈ 0).

4\. Used the final model to build a 95% confidence interval for mean wear of type A tires at 100 km/h: **0.482 to 0.497**.

**Final model:**

$$
\widehat{\text{wear}} = -0.389 - 1.080X_{\text{typeB}} + 0.00878X_{\text{ave}} + 0.0120X_{\text{typeB}}X_{\text{ave}}
$$

| Adj. R²    | RSE        | F-statistic             |
|------------|------------|-------------------------|
| **0.9600** | **0.0317** | 1112.02 on 3 and 136 df |

### Problem 2: Depression treatment effectiveness

**Initial model:** additive model with age and treatment method (A = baseline).

$$
\widehat{\text{EFFECT}} = \beta_0 + \beta_1X_{\text{AGE}} + \beta_2X_{\text{METHODB}} + \beta_3X_{\text{METHODC}}
$$

| Adj. R² | RSE   | F-statistic          |
|---------|-------|----------------------|
| 0.7637  | 6.035 | 38.71 on 3 and 32 df |

**Method:** 1. Plotted effectiveness against age with a fitted line for each method. Method C's slope was clearly different, which suggested an age × method interaction.

2\. Fitted the interaction model. AGE × METHODC was significant (t = 6.451, p \< 0.001). AGE × METHODB was not (t = 1.657, p = 0.108).

3\. Kept both interaction terms under the hierarchy principle, because they come from the same categorical variable.

4\. Split the final model into one sub-model per method to interpret the slopes.

**Final model:**

$$
\widehat{\text{EFFECT}} = 47.516 + 0.331X_{\text{AGE}} - 18.597X_{\text{METHODB}} - 41.304X_{\text{METHODC}} + 0.193X_{\text{AGE}}X_{\text{METHODB}} + 0.703X_{\text{AGE}}X_{\text{METHODC}}
$$

| Adj. R²    | RSE       | F-statistic          |
|------------|-----------|----------------------|
| **0.9001** | **3.925** | 64.04 on 5 and 30 df |

| Method | Sub-model                                                |
|--------|----------------------------------------------------------|
| A      | $\widehat{\text{EFFECT}} = 47.516 + 0.331X_{\text{AGE}}$ |
| B      | $\widehat{\text{EFFECT}} = 28.918 + 0.524X_{\text{AGE}}$ |
| C      | $\widehat{\text{EFFECT}} = 6.211 + 1.033X_{\text{AGE}}$  |

Method C starts lowest for younger patients but improves fastest with age.

### Problem 3: Road construction contract bids

LOWBID and RSE are in dollars.

**Initial model:** full model with all 12 candidate predictors, with DISTRICT encoded as a factor.

$$
\begin{aligned}
\text{LOWBID} = {} & \beta_0 + \beta_1\text{DOTEST} + \beta_2\text{STATUS} + \beta_3\text{DISTRICT} + \beta_4\text{NUMIDS} + \beta_5\text{DAYSEST} + \beta_6\text{RDLNGTH} \\
& + \beta_7\text{PCTASPH} + \beta_8\text{PCTBASE} + \beta_9\text{PCTEXCAV} + \beta_{10}\text{PCTMOBIL} + \beta_{11}\text{PCTSTRUC} + \beta_{12}\text{PCTTRAF} + \varepsilon
\end{aligned}
$$

| Adj. R² | RSE     | F-statistic             |
|---------|---------|-------------------------|
| 0.9768  | 277,967 | 780.16 on 15 and 263 df |

**Method:** 1. Stepwise, forward and backward selection (olsrr) all chose the same three predictors: DOTEST, STATUS and NUMIDS.

2\. The full model's t-tests also flagged DISTRICT 4 (p = 0.0485). A partial F-test showed adding DISTRICT did not improve the three-predictor model (F = 2.0047, p = 0.0941), so it was dropped as a main effect.

3\. Main-effects model from this step: $\widehat{\text{LOWBID}} = 57106 + 0.937X_{\text{DOTEST}} + 95252X_{\text{STATUS}} - 15354X_{\text{NUMIDS}}$ (adj. R² = 0.9761, RSE = 281,687).

4\. Ran stepwise selection again on a model with all two-way interactions of DOTEST, STATUS, DISTRICT and NUMIDS. It kept DOTEST × STATUS and DOTEST × DISTRICT.

5\. Compared RSE against the part D model with DISTRICT as a main effect (RSE = 279,651). The interaction model had less error.

**Final model:**

$$
\begin{aligned}
\widehat{\text{LOWBID}} = {} & 84854.453 + 0.938X_{\text{DOTEST}} - 16254.619X_{\text{NUMIDS}} - 20431.392X_{\text{STATUS}} \\
& + 0.174X_{\text{DOTEST}}X_{\text{STATUS}} + 0.053X_{\text{DOTEST}}X_{\text{DISTRICT2}} - 0.068X_{\text{DOTEST}}X_{\text{DISTRICT3}} \\
& - 0.058X_{\text{DOTEST}}X_{\text{DISTRICT4}} - 0.072X_{\text{DOTEST}}X_{\text{DISTRICT5}}
\end{aligned}
$$

| Adj. R²    | RSE         | F-statistic             |
|------------|-------------|-------------------------|
| **0.9789** | **264,809** | 1614.25 on 8 and 270 df |

### Problem 4: Caregiver burden

**Initial model:** full model with all 7 candidate predictors.

$$
\text{BURDEN} = \beta_0 + \beta_1\text{CGAGE} + \beta_2\text{CGINCOME} + \beta_3\text{CGDUR} + \beta_4\text{ADL} + \beta_5\text{MEM} + \beta_6\text{COG} + \beta_7\text{SOCIALSU} + \varepsilon
$$

| Adj. R² | RSE   | F-statistic          |
|---------|-------|----------------------|
| 0.4109  | 15.39 | 10.87 on 7 and 92 df |

**Method:** 1. Stepwise selection (p_enter = 0.1, p_remove = 0.3) chose MEM, SOCIALSU and CGDUR.

2\. Best-subset selection agreed. The three-predictor model had the highest adjusted R² and a low AIC, and adding more predictors did not meaningfully improve either.

3\. Tested all two-way interactions among the three predictors. None were significant (p = 0.373, 0.528 and 0.624), and backward selection removed all of them.

4. CGDUR's p-value was borderline, so the model with it was compared against the model without it (MEM + SOCIALSU only: adj. R² = 0.4072, RSE = 15.44). Keeping CGDUR gave a lower RSE and a higher adjusted R².

**Final model:**

$$
\widehat{\text{BURDEN}} = 115.539 + 0.122X_{\text{CGDUR}} + 0.566X_{\text{MEM}} - 0.492X_{\text{SOCIALSU}}
$$

| Adj. R²    | RSE       | F-statistic          |
|------------|-----------|----------------------|
| **0.4222** | **15.25** | 25.12 on 3 and 96 df |

The final model uses fewer predictors than the full model and still fits better by adjusted R² and RSE.

## Appendix: Variable definitions

### Problem 1: Tire wear

140 observations, 70 per tire type.

| Variable | Role | Type | Description | In final model |
|---|---|---|---|---|
| `wear` | Response | Quantitative | Tread wear per 160 km, as a percentage of tread thickness | – |
| `type` | Predictor | Categorical (A, B) | Tire type. Dummy-coded with A as the baseline (`typeB` = 1 for type B) | ✅ |
| `ave` | Predictor | Quantitative | Average driving speed (km/hour) | ✅ |

### Problem 2: Depression treatment effectiveness

36 randomly assigned patients.

| Variable | Role | Type | Description | In final model |
|---|---|---|---|---|
| `EFFECT` | Response | Quantitative | Treatment effectiveness score | – |
| `AGE` | Predictor | Quantitative | Patient age (years) | ✅ |
| `METHOD` | Predictor | Categorical (A, B, C) | Treatment method for severe depression. Dummy-coded with A as the baseline (`METHODB`, `METHODC`) | ✅ |

### Problem 3: Road construction contract bids

279 Florida road construction contracts.

| Variable | Role | Type | Description | In final model |
|---|---|---|---|---|
| `LOWBID` | Response | Quantitative | Price of contract ($) bid by the lowest bidder | – |
| `DOTEST` | Predictor | Quantitative | Department of Transportation engineer's estimate of fair contract price ($) | ✅ |
| `STATUS` | Predictor | Binary | Status of contract (1 = fixed/rigged, 0 = competitive) | ✅ |
| `DISTRICT` | Predictor | Categorical (1–5) | District where the project is located. Converted to a factor, with District 1 as the baseline | ✅ (interaction with DOTEST only) |
| `NUMIDS` | Predictor | Quantitative | Number of bidders on the contract | ✅ |
| `DAYSEST` | Predictor | Quantitative | Estimated number of days to complete the work | ❌ |
| `RDLNGTH` | Predictor | Quantitative | Length of road project (miles) | ❌ |
| `PCTASPH` | Predictor | Quantitative | Percentage of costs allocated to liquid asphalt | ❌ |
| `PCTBASE` | Predictor | Quantitative | Percentage of costs allocated to base material | ❌ |
| `PCTEXCAV` | Predictor | Quantitative | Percentage of costs allocated to excavation | ❌ |
| `PCTMOBIL` | Predictor | Quantitative | Percentage of costs allocated to mobilization | ❌ |
| `PCTSTRUC` | Predictor | Quantitative | Percentage of costs allocated to structures | ❌ |
| `PCTTRAF` | Predictor | Quantitative | Percentage of costs allocated to traffic control | ❌ |

### Problem 4: Caregiver burden

Family caregivers in Korea of older adults with dementia.

| Variable | Role | Type | Description | In final model |
|---|---|---|---|---|
| `BURDEN` | Response | Quantitative | Caregiver burden on the Korean Burden Inventory (28–140, higher = more burden) | – |
| `CGAGE` | Predictor | Quantitative | Caregiver age (years) | ❌ |
| `CGINCOME` | Predictor | Quantitative | Caregiver income (Korean won) | ❌ |
| `CGDUR` | Predictor | Quantitative | Duration of caregiving (months) | ✅ |
| `ADL` | Predictor | Quantitative | Total activities of daily living (lower = elderly person is more independent) | ❌ |
| `MEM` | Predictor | Quantitative | Memory and behavioural problems (higher = more problems) | ✅ |
| `COG` | Predictor | Quantitative | Cognitive impairment (lower = greater impairment) | ❌ |
| `SOCIALSU` | Predictor | Quantitative | Perceived social support (25–175, higher = more support) | ✅ |

## Files

| File | Description |
|------------------------------------|------------------------------------|
| `assignment_2.Rmd` | R Markdown source: code, hypothesis tests and written answers |
| `assign_2_handin.pdf` | Knitted PDF as submitted |

## Reproduce it

You need R (RStudio recommended) and a LaTeX distribution such as TinyTeX to knit to PDF.

1.  Install the packages:

    ``` r
    install.packages(c("ggplot2", "plotly", "mosaic", "olsrr", "rmarkdown", "tinytex"))
    tinytex::install_tinytex()  # skip if you already have LaTeX
    ```

2.  Knit the document:

    ``` r
    rmarkdown::render("assignment_2.Rmd")
    ```

The datasets load from public URLs inside the `.Rmd` (`raw.githubusercontent.com/Thuntida/dataset`), so no local data files are needed. Knitting requires an internet connection.

## Author

Dawson Conlon · [GitHub](https://github.com/DawsonConlon) · [Portfolio](https://dawsonconlon.github.io)
