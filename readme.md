# Censoring-Adjusted AIC and BIC for Right-Censored Survival Data

**Reproducible simulation study accompanying a manuscript submitted to the *Journal of Statistical Computation and Simulation (JSCS)*.**

> **Publication status:** The associated manuscript has been submitted to JSCS. Submission does not imply acceptance or publication. Journal citation details and a DOI will be added if and when they become available.

## Project overview

Akaike's information criterion (AIC) and the Bayesian information criterion (BIC) are widely used for statistical model selection. In survival analysis, their likelihood component can account for right-censoring: observed events contribute a density term, while right-censored observations contribute a survival-probability term. This project investigates whether the usual complexity penalties (2 per parameter for AIC and log(n) per parameter for BIC) can be modified as the censoring proportion increases.

The study develops and evaluates censoring-dependent penalty forms for selecting covariate subsets in parametric survival models. The criteria are compared using simulation experiments, with performance assessed through recovery of the true covariate set and negative log-likelihood on independent test data.

The computational work is implemented in the Jupyter notebook in this repository. It contains the simulation engine, model-fitting and subset-selection routines, tuning procedures, stored reference results, tables, figures, and reproducibility checks.

## Repository contents

| File | Description |
|---|---|
| `survival_ic_full_analysis.ipynb` | Complete computational analysis, including simulation code, criterion definitions, exact subset search, tuning, experiments, stored results, figures, and diagnostics. |
| `requirements.txt` | Python package dependencies for running the notebook. |
| `readme.md` | Project description and instructions. |

## Methodology

### Right-censored likelihood

Let \(T_i\) denote the event time, \(C_i\) the censoring time, \(Y_i=\min(T_i,C_i)\), and \(\delta_i=I(T_i\leq C_i)\). The observed-data likelihood contribution is

\[
L_i = f(Y_i\mid\mathbf{x}_i)^{\delta_i}
      S(Y_i\mid\mathbf{x}_i)^{1-\delta_i},
\]

where \(f\) is the event-time density and \(S\) is the survival function. Thus, the likelihood used in the analysis accounts for right-censoring.

### Survival-time model and simulation settings

The notebook uses a Weibull accelerated failure time (AFT) model for fitting. Its simulation framework generates survival times under Weibull, log-normal, and log-logistic error distributions, allowing both correctly specified and distributionally misspecified settings. Covariates are generated under independent and correlated designs. The principal design uses 15 candidate predictors, four of which have non-zero effects; a larger-scale stress test uses 25 candidate predictors and eight active predictors.

The principal target censoring proportions are 0%, 25%, 50%, 75%, and 90%. Random exponential and administrative censoring mechanisms are investigated. The notebook also includes a larger-scale heavy-censoring evaluation, with censoring levels extending from 70% to 95%.

A Weibull AFT model is fitted to the simulated right-censored data. Candidate covariate subsets are evaluated using maximum likelihood, with exact best-subset search implemented using branch-and-bound.

### Information criteria

The general criterion used by the notebook is

\[
IC = -2\ell(\widehat{\boldsymbol\theta}) + k\,P(n,d,c),
\]

where \(\ell\) is the maximised log-likelihood, \(k\) is the parameter count used by the implementation, \(n\) is the sample size, \(d\) is the number of observed events, \(c\) is the realised censoring proportion, and \(P\) is the per-parameter penalty.

The notebook implements the following penalty families:

| Criterion | Per-parameter penalty |
|---|---|
| AIC | \(2\) |
| BIC | \(\log(n)\) |
| Events-based BIC | \(\log(d)\) |
| AIC1 | \(2(1+\alpha c)\) |
| AIC2 | \(2(1-c/\alpha)\) |
| BIC1 | \(\log(n)(1+\alpha c)\) |
| BIC2 | \(\log(n)(1-c/\alpha)\) |
| BIC3 | \(\log(n)+\alpha c\) |
| BIC4 | \(\log(n)+\alpha\log(1-c)\) |
| BIC power (increasing) | \(\log(n)(1+\beta c)^\alpha\) |
| BIC power (decreasing) | \(\log(n)(1-\beta c)^\alpha\) |

The notebook defines the parameter restrictions and numerical handling for each form in its implementation. The adjusted forms are designed to recover their corresponding conventional penalty at zero censoring.

### Evaluation

Model-selection performance is assessed using:

- **Exact recovery:** proportion of replications in which the selected covariate subset exactly matches the true subset.
- **True and false selections:** summaries of correctly included and incorrectly included covariates.
- **Selected model size:** number of parameters in the selected model.
- **Independent test-set negative log-likelihood:** predictive evaluation on separately generated test data.

The notebook tunes adjustment constants using a bracket scan and golden-section search, and includes held-out evaluations and stress tests across censoring levels, sample sizes, covariate structures, censoring mechanisms, and survival-time distributions. Comparisons use common simulated data within replications where implemented, supporting fair criterion-to-criterion comparisons.

## Experiments included

The notebook is organised into the following computational sections:

1. Broad comparison of AIC1, AIC2, BIC1, and BIC2 with conventional criteria.
2. Tuning of adjustment constants using bracket scanning and golden-section search.
3. Held-out validation and an additional 70% censoring evaluation.
4. Larger-scale validation with 25 candidate predictors and heavy censoring.
5. Additive BIC adjustment (BIC3).
6. Events-interpolated BIC adjustment (BIC4).
7. Two-constant power BIC forms.
8. Cross-distribution stress tests using Weibull, log-normal, and log-logistic data-generating distributions.
9. Distribution-robust retuning and validation.
10. Summary of selected constants and conclusions.
11. Diagnostic and reference materials, including experiment inventories, standard errors, batch summaries, search diagnostics, and a reproducibility checklist.

Consult the notebook for the full experiment definitions, numerical results, uncertainty summaries, and qualifications.

## Summary of findings

The stored simulation results in the notebook support the following qualified conclusions:

- **AIC1** is the most consistently supported AIC adjustment among the forms investigated. The notebook reports a Weibull-development tuning value of \(\alpha=2.3304\).
- The investigated **BIC adjustments do not show a robust, general improvement over conventional BIC** across the held-out and distribution-robust evaluations.
- Performance depends on the number of observed events as well as the censoring proportion. Very heavy censoring can leave limited event information for reliable model selection.
- These are simulation-based findings under the designs and model-fitting framework implemented in the notebook. They do not establish a universally optimal information criterion for all survival models or real-world datasets.

The notebook is the authoritative source for detailed numerical findings. Please refer to its results and limitations before quoting specific performance values.

## Getting started

### Requirements

- Python 3.10 or later
- Packages listed in [requirements.txt](requirements.txt)
- Jupyter Notebook or JupyterLab to run the notebook interactively

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

### Download the repository

```bash
git clone https://github.com/mahrabkabir041-glitch/adjusting-aic-bic-right-censored-survival-data.git
cd adjusting-aic-bic-right-censored-survival-data
```

Launch JupyterLab:

```bash
jupyter lab
```

Open `survival_ic_full_analysis.ipynb`.

### Notebook run modes

The notebook supports three modes, controlled by the `SURV_IC_MODE` environment variable:

| Mode | Purpose |
|---|---|
| `reference` (default) | Loads the stored reference results and produces the notebook's tables and figures without rerunning the full simulation study. |
| `quick` | Runs a reduced simulation (approximately 3% of the original replication counts) as a smoke test. Results will differ from the full reference results. |
| `recompute` | Reruns the simulations using the original seeds and replication counts and compares the recomputed results with the stored reference results. This is computationally intensive. |

Examples:

**Linux/macOS — quick mode**

```bash
SURV_IC_MODE=quick jupyter lab
```

**Windows PowerShell — quick mode**

```powershell
$env:SURV_IC_MODE="quick"
jupyter lab
```

Replace `quick` with `recompute` to run the full simulation. The notebook's first code cell configures single-threaded BLAS settings for reproducibility; run the notebook from the beginning after restarting the kernel if needed. Figures are saved to a local `figures/` directory.

The default reference mode is recommended for inspecting the analysis. Use quick mode to check execution and recompute mode when you have sufficient time and computational resources to rerun the full experiments.

## Reproducibility

The notebook specifies random seeds and uses common random numbers for criterion comparisons where implemented. It also stores reference results and includes checks that compare recomputed results against those stored values. Its reproducibility notes record the software environment used for the reference run; small numerical differences may occur across platforms and numerical-library versions.

For a full computational verification, run the notebook in `recompute` mode. The quick mode is intended only as an execution check, not as a substitute for the reported simulation results.

## Scope and limitations

This repository contains simulation code and generated results; it does not contain patient-level or identifiable human-subject data. The conclusions are conditional on the data-generating mechanisms, sample sizes, censoring designs, Weibull AFT fitting procedure, candidate model space, and evaluation measures considered. The tuning constants should not be treated as universal values beyond the investigated settings.

## Manuscript and citation

The associated manuscript has been **submitted to the *Journal of Statistical Computation and Simulation (JSCS)***. It is not identified here as accepted or published.

A suggested citation for the software repository is:

```text
Kabir, M. (2026). Censoring-adjusted AIC and BIC for right-censored
survival data: Simulation code and reproducibility materials.
GitHub repository.
https://github.com/mahrabkabir041-glitch/adjusting-aic-bic-right-censored-survival-data
```

Please replace or supplement this provisional software citation with the final manuscript citation and DOI if the paper is accepted and published.

## License

No license file is currently included. Until a license is added, the repository should not be assumed to be released under an open-source license.

## Contact and questions

Please use the GitHub Issues section of this repository for questions, reproducibility issues, or suggestions concerning the computational materials.
