Optional covariance scoring
===========================

Use the optional ``cov`` command to ask whether the leading ensembles change
when the error model accounts for correlated observations. Run a comparison on
a fixed candidate set before using a different scorer to select ensembles::

    xeisd cov diagnose --config condition.json --pool cohort.csv \
        --candidates ensembles.json --amplitude-mode ls-aligned --output new_diagnostics
    xeisd cov score --config condition.json --covariance correlated \
        --rho 1 --output new_scores
    xeisd cov optimize --config condition.json --covariance correlated \
        -fc 2 -nex 100 --epochs 5 --random-seed 42 --output new_search

Output directories must be new or empty. The optimization command uses the
existing X-EISD exchange optimizer with equal weights. ``cov score``
evaluates a supplied ensemble, while ``cov optimize`` searches for its
members. Covariance controls how residuals across q points or chemical-shift
observations are scored. It does not estimate new population weights.
Diagnosing and scoring never launch a new ensemble search. The
``-fc/--final-confs`` option sets ensemble size, as in regular ``optimize``.
The old ``cov optimize --nconfs`` spelling still works for existing commands.
``--random-seed`` controls both optimization and simulated diagnostic noise,
and defaults to zero.

Append ``--residual-plots`` to ``cov score`` or ``cov optimize`` for individual
final-ensemble reports with q-sequence standardized residuals, histograms,
normal Q-Q plots, dependence checks and Gaussian covariance-whitened
coordinates. ``--residual-label`` supplies a scientific figure title. See
``residuals.rst`` for definitions and interpretation. ``cov diagnose`` retains
its existing grid diagnostics and does not accept this score/optimize option.

Configuration
-------------

One configuration describes a backend and condition. Paths resolve relative
to its JSON file. Example::

    {
      "label": "Protein X, pH 7, Pepsi-SAXS",
      "nres": 112,
      "dmax": 120.0,
      "experiments": {
        "saxs": {
          "experiment": "exp.saxs",
          "profiles": "bc_example.saxs",
          "covariance": "covariance.npz",
          "experimental_covariance": "experimental_covariance.npz",
          "profile_scale": 1.0
        },
        "cs": {
          "experiment": "exp.cs",
          "profiles": "bc_example.cs"
        }
      }
    }

Experimental custom CSV files retain their original numeric tokens and are
read with checked float64 conversion. SAXS accepts ``index,value,error``
CSV and three-column SASBDB downloads. Set ``experiments.saxs.q_units``
to ``"nm"`` for q tabulated in inverse nanometers. The default is
``"angstrom"``; calculated grids always use inverse ångströms. CS CSV also
needs ``resnum,atomname``. NPZ profile files contain ``names,profiles`` and
SAXS ``q``. Regular ``bc_*.saxs`` and ``bc_*.cs`` JSON files also work.
The config keeps the measurement files, back-calculations, and optional
covariance sources together for reproducibility.
CS JSON supports explicit ``chain_mode`` (``first`` or ``mean-equivalent``).
Conformer identities must agree across blocks; row ordering is aligned by
name. No extrapolation or silent missing-observation filtering is allowed.

Covariance NPZ files contain ``covariance``, ``observation_ids``, and
``experimental_sha256``. Observation order and source hashes must match. SAXS observation IDs use
the source q tokens, with a `` nm^-1`` suffix for nm-unit input.
A missing empirical covariance supports constant diagonal models only.
The current engine has SAXS and CS adapters; other experimental types fail
explicitly rather than silently imposing an inappropriate error model.

``covariance`` specifies backend discrepancy K. The separate, optional
``experimental_covariance`` specifies E in observable-squared units for either
SAXS or CS. Its NPZ contains ``covariance``, Unicode ``observation_ids``,
``experimental_sha256``, and the scalar string ``covariance_role=experimental``.
Order and immutable experimental-file hashes must match. E must be finite,
symmetric, positive semidefinite, and have diagonal equal to the supplied
experimental ``error`` squared. It replaces the diagonal approximation;
experimental variances are not added a second time. Changing those marginal
errors requires a separately validated experimental input. No correlation is
inferred from the conformer library or fitted residuals.

The optional ``experimental_covariance_status`` describes calibration provenance
in output records; a supplied matrix is not automatically classified as a
measured covariance. Without the artifact, E remains diagonal and previous
defaults are unchanged. Altered E artifacts invalidate dependent runs just as
altered experimental files do.

An optional ensemble JSON lists records with ``id``, ``members`` and
``weights``. Weights must be finite, nonnegative and sum to one. Optional
cohort CSV files identify monads with ``pdb_name``. Predictions are merged
before amplitude fitting or discrepancy correction.

Checking for experimental error correlation
--------------------------------------------

An experimental ``error`` value is a standard uncertainty at a single
observation. Correlation describes how deviations at two observations vary
together across repeats. For SAXS, compare repeated, independently reduced
curves from the same stable sample and condition. Center the intensities at
each q over the repeats, then estimate the covariance of those centered
curves. Use repeats of the same kind of reduced curve being scored. For SEC,
screen for evolving concentration, sample changes, and a shared buffer
estimate before treating peak frames as replicates. Sample and buffer
averaging, shared scale factors, and regridding can affect the covariance.

A residual wave from a single fitted ensemble can also reflect structural,
background, or forward-model mismatch. With only a processed curve and its
pointwise uncertainties, use the diagonal approximation and report the
correlation as unknown.

Models and interpretation
-------------------------

For SAXS, ``--sigma-bc`` overrides the configuration's
``baseline_sigma_bc``. If neither is supplied, the median experimental
uncertainty provides an exploratory starting scale in the correct intensity
units. It is not a calibration of the forward model. Diagnostics sweep
0.1 to 10 times that median and include any explicitly configured
``historical_sigmas`` and the empirical scale when supplied.

``constant`` uses sigma squared times identity. ``diagonal`` retains empirical
q-dependent marginal variances. ``correlated`` mixes that diagonal with the
full empirical shape. ``correlation`` has constant marginal variance with
the learned correlation structure. Sigma is the RMS marginal discrepancy
standard deviation on the retained grid. ``rho`` is in [0,1].

The Gaussian likelihood marginalizes one discrepancy with covariance K and
experimental covariance E. Its posterior mean K(E+K)^-1 r and posterior
standard deviations are output without applying a second uncertainty penalty.
There is no Shannon multiplier in normalized covariance likelihoods.
The numerical engine uses Cholesky solves; it does not add hidden jitter.
Scores and Gaussian discrepancy posteriors support correlated E. Magnitude
sweeps in ``diagnose`` additionally require positive definite E for whitening.
Outputs store E, K, and their sum separately. Whitened coordinates combine
observations and are not individual q points. After-correction residuals are
conditional quantities, not independent experimental-noise realizations.

Student-t uses diagonal, variance-matched marginal residual distributions
with degrees of freedom greater than two. It does not specify a separate
Gaussian discrepancy posterior; none is reported. GLS amplitude fitting is
available for a fixed Gaussian covariance, separately from experimental-error
weighted LS amplitude. CS is never amplitude-scaled.
Independent Student-t models require both E and K to be diagonal. With
correlated E, ``score`` rejects that incompatible likelihood and ``diagnose``
records skipped Student-t comparisons in ``skipped_models.csv``. Exact legacy
comparators retain their historical diagonal experimental errors and are
labeled separately; they do not silently acquire a new error model.

CS referencing offsets are optional sensitivity hypotheses per nucleus group.
They are not measured calibration errors. Cross-experiment error covariance,
GP kernels, spectral likelihoods, instrumental deconvolution, and new hydration
physics are not silently introduced.

Diagnostic outputs
------------------

The diagnostic grid separates legacy, historical clipping, gamma, epsilon,
Gaussian, Student-t, covariance shape, amplitude and CS uncertainty controls.
It stores full-precision score arrays, model descriptions, rank correlations,
panel-relative ensemble gains and descriptive residual figures. Conditional
rankings in a saved candidate library are not new global ensemble optima.

Experimental files are never overwritten. Provenance records source hashes,
exact first/last rows and parsing checks. A covariance artifact whose source
hash changed is rejected; failed runs receive a FAILED.json marker. Historical
results remain recoverable and are not treated as current covariance results.

Correlated residuals from an inadequate candidate do not establish correlated
experimental noise. Equal weights on deterministic parameter settings are an
exploratory prior. Use held-out perturbation checks, physical calibration and
ranking stability before interpreting covariance as an improved uncertainty
model. Absolute scores across likelihood definitions are not a leaderboard.
