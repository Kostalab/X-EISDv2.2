Final-ensemble SAXS residual diagnostics
========================================

Enable reporting by appending ``--residual-plots`` to an existing matched
``score``, ``optimize``, ``cov score`` or ``cov optimize`` command. Optionally
provide a scientific system and condition using ``--residual-label``::

    xeisd score -df /path/to/inputs -nc 20 -nr 112 -o score.json \
        --residual-plots --residual-label 'Protein X, pH 7 SEC-SAXS'

    xeisd optimize -df /path/to/inputs -nc 20 -nr 112 -fc 2 -eps 5 \
        --output-folder new_search --residual-plots \
        --residual-label 'Protein X, pH 4 SAXS and chemical shifts'

    xeisd cov score --config condition.json --output new_scores \
        --residual-plots --residual-label 'Protein X, pH 7 SEC-SAXS'

The examples are shell-independent; existing backend, uncertainty, amplitude,
module, and filtering options must still describe the intended experiment.
Reporting does not change the likelihood, random choices, exchange acceptance,
or requested number of exchange attempts. A run ending after N attempts is
not proof of a local optimum. Reporting requires a finite, strictly increasing
q grid and positive experimental uncertainties.

Observation preservation
-------------------------

The plot uses the exact observations passed to the scorer, in their original
q order, after any explicitly requested upstream q filters. There is no
hard-coded lower or upper q bound and no plotting-only interpolation or
smoothing. The experimental CSV source is never rewritten. Source paths,
SHA-256 hashes, retained-row rules, exact selected lines, first/last rows,
and independent decimal-to-float parsing checks are stored in provenance.
Source numeric values and observation order must match those used for the
report. The source hash is checked again when reporting finishes.

Definitions
------------

Let B_i = sum_c w_c I_c(q_i), with the exact saved weights and their member
ordering, and r_i = I_exp(q_i) - alpha B_i. Alpha follows the selected scorer:
fixed, experimental-error LS, or covariance-mode GLS. Members are merged
before fitting amplitude. The reporting layer reproduces and checks the saved
SAXS score before plotting; it does not independently choose a new amplitude.

* ``z_exp`` = r_i / sigma_exp,i, the experimental-error standardized residual.
  This is the closest counterpart to a BioXTAS RAW BIFT normalized residual,
  but the predictions are the candidate ensemble rather than the BIFT fit.
* ``z_total`` = r_i / sqrt(C_ii). For the native discrepancy model,
  C_ii = sigma_exp,i**2 + sigma_bc,i**2. With pointwise correction disabled,
  the discrepancy variance is excluded because that scorer ignores sigma_bc.
  Covariance mode uses the diagonal of its frozen total covariance.
* ``z_after`` = (r_i - delta_i) / sigma_exp,i, where a discrepancy correction
  is defined. This is shrunk by fitting delta and is not expected to provide
  independent standard-normal noise samples. The discrepancy is also plotted
  in intensity units. Gaussian covariance reports include its posterior
  marginal uncertainty band.
* ``z_whitened`` = L**-1 r, where C = L L.T, for Gaussian covariance models.
  These are transformed coordinates, plotted against transformed coordinate
  index rather than physical q. Marginal standardization alone does not
  remove correlation. A variance-matched diagonal Student-t model has no
  separate Gaussian discrepancy posterior; none is fabricated.

The native scorer adds 1e-10 to each Gaussian penalty variance and applies
gamma to its quadratic penalties. The ordinary descriptive standardized
residuals above use the declared uncertainties, without gamma or that offset.
``z_after_likelihood`` and ``z_delta_prior_likelihood`` additionally preserve
the offset-adjusted native penalty coordinates. Their squared sums times
gamma reproduce the corresponding native quadratic penalty. These different
conventions are recorded explicitly; they must not be mixed in comparisons.

Files and selection
--------------------

Ordinary score writes ``<output-stem>_residuals/`` beside its JSON result.
Ordinary optimize writes ``<output-folder>/residuals/``. Covariance score and
optimize write ``<output>/residuals/``. Existing nonempty residual directories
are rejected rather than overwritten.

Each ``candidate_000000/`` directory contains:

* ``q_residuals.png`` and ``.pdf``: experimental and predicted curves, plus
  experimental-error, total-error and after-correction residuals in q sequence.
  When pointwise correction is enabled, the overlay also draws the corrected
  prediction as a dashed line.
  Reference lines are at zero, +/-1 and +/-2. No residuals are clipped.
* ``distributions.png`` and ``.pdf``: sequence, histogram, normal Q-Q and
  centered autocorrelation for the experimental and total residuals, plus
  Gaussian covariance-whitened coordinates where available. Standard normal
  references are not fitted to the observed spread. Student-t total-residual
  histograms also show the selected variance-matched Student-t reference.
* ``discrepancy.png`` and ``.pdf`` when delta is defined.
* ``residuals.npz``: authoritative float64 arrays, including q, experimental
  intensities/errors, merged and active profiles, residuals and diagnostic
  coordinates. Covariance reports also retain total covariance.
* ``summary.json``: exact member ordering and weights, reproduced score,
  amplitude, error convention, q bounds, descriptive statistics and settings.

The top-level ``provenance.json`` identifies immutable inputs. ``index.json``
maps candidate/epoch IDs to directories. ``best_summary.json`` points to the
best actual state in each comparison group, with its selection objective.
These are references to individual reports, not averaged residual curves.
The selected figures are also copied to ``best_00_<group>_q_residuals.png``
and corresponding PDF/distribution/discrepancy files at the report root, so
the best-epoch plots can be opened directly. Their exact filenames are listed
in ``best_summary.json``.

Ordinary score retains the exact selected SAXS indices, including random
subset selection. ``--grid-search-1`` adds a report for each scored monad.
Grid search 2 adds reports for its saved best SAXS and, where
available, best combined-score pair; it does not generate millions of pair
plots. Dual-backend reports and best summaries remain separate by backend.
When ``score --reweight`` is selected, a separate report reconstructs the
saved weighted profile. Covariance score reports each requested ensemble.

Each optimization epoch has its own final uniform report and, when enabled,
a second report with its saved reweighting vector. For ordinary searches the
best-epoch objective is the sum of optimized module scores. For reweight-driven
swaps it is the weighted total on joint SAXS plus CS runs, or the weighted
SAXS score for SAXS-only runs. Post-hoc reweighting uses the ordinary
search objective to select the epoch. Covariance optimization uses the sum
of selected module scores. Ties retain the first recorded state. No rejected
proposal or exchange trajectory is averaged into any final profile.

Interpretation
---------------

The reports describe residual mean, population spread, RMS, fractions beyond
two/three uncertainty units, sign changes, and centered autocorrelation.
Autocorrelation lags are observation steps; uneven q spacing must be considered.
Normality-test p-values and automatic pass/fail or model-switch rules are not
provided: fitted amplitudes, ensemble selection, and learned covariance affect
the null distribution. Comparisons requiring calibrated significance should
simulate data and repeat the same fitting/selection procedure.

Trends may reflect structural/forward-model bias, background, or correlation.
Heavy tails suggest checking outliers and robust likelihoods. Narrow or wide
spread can reflect uncertainty calibration, fitting, or model mismatch. A
normal histogram does not establish independence; GLS addresses covariance,
not systematic structural bias. Increasing uncertainty or fitting delta until
a residual plot looks quiet is not an independent validation. BIFT residuals
are useful complementary diagnostics, not independent evidence that a
particular conformational ensemble or hydration model is correct.
