X-EISDv2
========
.. image:: https://github.com/THGLab/X-EISDv2/blob/main/docs/xeisd_ascii.png

.. start-description

**Extended Experimental Inferential Structure Determination version 2**

X-EISD scores conformational ensembles against experimental observables.
This fork builds on `THGLab/X-EISDv2 <https://github.com/THGLab/X-EISDv2>`_
and the X-EISD method of the Forman-Kay and Head-Gordon groups. Cite the
original work when using this software.

.. end-description

Documentation
=============

Within the repository you can find:

#. Installation instructions in ``docs/installation.rst``.
#. Usage instructions in ``docs/usage.rst``.
#. End-to-end workflow in ``docs/workflow.rst`` using ``examples/study.json``.
#. Optional covariance scoring in ``docs/covariance.rst``.

Workflow Additions
==================

This fork adds SAXS workflows and diagnostics for SPyCi-PDB, CRYSOL, and
Pepsi-SAXS, with contributions by Kostantinos Vlasakakis.

Final-ensemble SAXS residual diagnostics
----------------------------------------

Add ``--residual-plots`` to ``xeisd score``, ``xeisd optimize``,
``xeisd cov score`` or ``xeisd cov optimize`` to write q-sequence residual
plots, histograms, normal Q-Q plots, autocorrelation, and full-precision
arrays. Use ``--residual-label 'Protein X, pH 7 SEC-SAXS'`` for an
informative scientific figure title. All diagnostics use the exact experimental
q points passed to scoring, after explicitly requested upstream filtering;
no particular q-window is imposed.

Each optimization epoch retains its own final-ensemble report, with an index
and best-epoch summary selected using the actual search objective. Exchange
trajectories and different epochs are never averaged. Reweighted runs retain
both uniform and saved-weight final profiles. Defaults and search decisions
are unchanged. See ``docs/residuals.rst`` for output paths, equations, bulk
score behavior, and interpretation limits.

Optional experimental covariance
--------------------------------

Use ``xeisd cov`` to test whether ensemble rankings are sensitive to the
assumed errors across SAXS points or chemical shifts. The diagnostic compares
error models on the same candidate pool. With independently estimated
covariance, the alternative score can account for groups of observations
whose errors move together.

Covariance configurations may supply a separate ``experimental_covariance``
artifact for SAXS or CS. The Gaussian scorer uses C = E + K, keeping
experimental measurement covariance E separate from backend discrepancy K.
Artifacts require matching experimental hashes and observation order, an
explicit experimental role, and unchanged marginal experimental error bars.
Omitting the artifact preserves the diagonal experimental-error default.
No experimental correlation, GLS amplitude, or new noise model is selected
automatically. See ``docs/covariance.rst`` for the input format and limitations.

Install from a source checkout with ``python -m pip install .``. The package
uses pinned public revisions of IDPConformerGenerator and SPyCi-PDB.
See ``docs/installation.rst`` for compiler requirements, environment setup,
and optional back-calculator executables.

Automatic SAXS q-grid interpolation
-----------------------------------

``xeisd optimize`` and ``xeisd score`` now automatically interpolate
back-calculated SAXS curves onto the experimental q-grid before scoring.

This applies in both cases:

#. when a precomputed ``bc_*.saxs`` JSON file already exists in the data folder
#. when SAXS is back-calculated internally from PDBs with CRYSOL or Pepsi-SAXS

This replaces the older exact-q matching behavior for SAXS. The X-EISD scoring
model itself is unchanged; only SAXS preprocessing was updated so mismatched
q-grids no longer require a separate manual interpolation script.

New SAXS CLI flags for ``optimize`` and ``score``
-------------------------------------------------

Both ``xeisd optimize`` and ``xeisd score`` now support:

``--saxs-scale-factor``
    Multiply the interpolated back-calculated SAXS intensities by a constant
    factor after interpolation. Use this to reproduce earlier manual workflows
    such as ``* 2`` scaling.

``--rg``
    Radius of gyration used for optional SAXS qRg filtering.

``--saxs-qrg-max``
    Optional qRg cutoff. Experimental SAXS points are filtered to keep only
    points satisfying ``q * Rg <= saxs_qrg_max`` before interpolation and scoring.

``--saxs-q-units {angstrom,nm}``
    Declare the q units in the experimental file. The default is inverse
    ångströms. Use ``nm`` for inverse nanometers. Conversion to inverse
    ångströms occurs in memory; intensities and uncertainties stay in the
    supplied units. Calculator grids and q cutoffs use inverse ångströms.

``--saxs-allow-extrapolation``
    Reproduce historical linear extrapolation with a warning. By default,
    every retained experimental point must lie inside the calculated grid.

``--saxs-qmax``
    Optional absolute q cutoff in inverse angstroms. Experimental points above
    this value are removed before interpolation and automatic ``--ns`` and
    ``--smax`` selection. If qRg and absolute-q filters are both supplied,
    both conditions must be satisfied.

``--saxs-dmax``
    Experimental maximum particle dimension in angstroms. When supplied, this
    physical length replaces the legacy residue-count proxy in the Shannon
    oversampling correction. Omitting it preserves the historical score.

Notes:

#. ``--rg`` is only used if ``--saxs-qrg-max`` is provided.
#. Interpolation itself does not require ``Rg``; ``Rg`` is only for optional q-range filtering.
#. ``--saxs-qmax`` does not require ``--rg``.
#. A permissive cutoff such as ``--saxs-qrg-max 1000`` usually keeps nearly all SAXS points.
#. A more restrictive cutoff such as ``--saxs-qrg-max 1.3`` behaves more like a classic low-q filter.

Example: optimize using an existing ``bc_*.saxs`` file in the data folder::

    xeisd optimize \
        -df /path/to/data_dir \
        -nc 19359 \
        -nr 211 \
        -fc 65 \
        -eps 20000 \
        -m max \
        -nex 1000 \
        --saxs-scale-factor 2.0 \
        --saxs-qmax 0.796 \
        --saxs-dmax 221 \
        -of /path/to/output_dir

Example: score using the same SAXS preprocessing choices::

    xeisd score \
        -df /path/to/data_dir \
        -nc 19359 \
        -nr 211 \
        --saxs-scale-factor 2.0 \
        --saxs-qmax 0.796 \
        --saxs-dmax 221 \
        -o score_output.json

LS-aligned SAXS optimization
-----------------------------

``xeisd optimize`` has an opt-in amplitude-aligned SAXS objective. Native
X-EISD behavior remains the default (``fixed`` amplitude with the pointwise
correction enabled).

``--saxs-amplitude-mode {fixed,ls-aligned}``
    ``fixed`` scores the interpolated profile at its supplied amplitude.
    ``ls-aligned`` first constructs the complete ensemble profile and then
    fits one nonnegative global intensity scale.

``--saxs-pointwise-correction {on,off}``
    ``on`` applies the existing X-EISD pointwise nuisance correction after
    amplitude alignment. ``off`` omits the nuisance term and gives the
    experimental-error-only control with either amplitude mode.

For normalized weights :math:`\sum_i w_i=1`, the implementation first forms

.. math::

    B_{\mathrm{ens}}(q)=\sum_i w_i B_i(q),

and then fits

.. math::

    \alpha=\max\!\left(0,
    \frac{\sum_q B_{\mathrm{ens}}(q)I_{\exp}(q)/\sigma_{\exp}(q)^2}
    {\sum_q B_{\mathrm{ens}}(q)^2/\sigma_{\exp}(q)^2}\right).

The reported ``saxs_ls_chi2`` is the mean squared standardized residual
between :math:`I_{\exp}` and :math:`\alpha B_{\mathrm{ens}}`. With correction
enabled, the native pointwise :math:`\delta(q)` and X-EISD log-likelihood are
evaluated on :math:`\alpha B_{\mathrm{ens}}`; with correction disabled,
:math:`\delta(q)` is absent. Setting ``sigma_bc`` to zero is not used as a
substitute for disabling the correction.

The same merge-then-fit rule is used for every existing reweighting mode.
Individual conformers are never aligned before merging, so the requested
weights retain their population meaning. Run CRYSOL and Pepsi-SAXS separately;
their likelihoods are not summed as two independent SAXS observations.

Example LS-to-delta run with Pepsi-SAXS::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 2 -eps 10000 -nex 10000 -m max \
        --saxs-backend pepsi \
        --saxs-amplitude-mode ls-aligned \
        --saxs-pointwise-correction on \
        --saxs-scale-factor 1.0 \
        --saxs-dmax 221.32 \
        -ce saxs:0.006 \
        -of /path/to/pepsi_ls_delta

For the pure-LS-equivalent ordering, change only
``--saxs-pointwise-correction off``. For a matched CRYSOL run, change only the
backend and its forward-model arguments. Reweighting flags can be added without
changing the amplitude procedure.

In LS-aligned mode, equal-weight rows add ``saxs_ls_scale`` and
``saxs_ls_chi2``. Reweighted rows add ``saxs_rw_ls_scale`` and
``saxs_rw_ls_chi2`` alongside ``saxs_rw_rmse``, ``saxs_rw_score``,
``saxs_neff``, and the weights. Every LS-aligned run also writes
``.saxs_synergy.log``. That log exactly scores every loaded monad under the
same settings and reports score gains for the best equal-weight and reweighted
ensembles. A reweighted ensemble is called synergistic only when its gain is
greater than ``1e-12`` and :math:`N_{\mathrm{eff}}>1+10^{-12}`.

A global rescaling of every input profile changes the fitted alpha inversely
but not the aligned profile or ranking. LS alignment deliberately removes
absolute-I(0) information. Absolute scores must not be compared across q
windows, correction modes, ``sigma_bc`` values, or back-calculator protocols.

Chemical-shift back-calculation controls
----------------------------------------

Both ``xeisd optimize`` and ``xeisd score`` accept these UCBShift controls:

``--cs-ph``
    pH passed to live UCBShift back-calculation. The default is ``5``.

``--cs-chain-mode``
    ``first`` preserves the historical first matching residue prediction.
    ``mean-equivalent`` averages predictions for every matching residue number
    across equivalent chains and requires at least two matches.

The chain mode is applied consistently to live predictions and precomputed
``bc_*.cs`` JSON. For a condition-matched pH 4 homodimer, add
``--cs-ph 4 --cs-chain-mode mean-equivalent`` to either command. Live chemical
shift prediction requires SPyCi-PDB with UCBShift/CSpred installed.

SAXS Overlay Plot (``--plot``)
------------------------------

The ``xeisd score`` subcommand now supports an optional ``--plot`` flag that
generates a SAXS overlay plot after scoring is complete.

When ``--plot`` is provided and SAXS data was scored, the plot includes:

#. **Black solid line** -- experimental I(q)
#. **Semi-transparent cornflowerblue lines** -- all individual back-calculated conformer profiles
#. **Firebrick dashed line** -- average ensemble I(q)

The y-axis is log-scaled. Both a PNG (300 dpi) and a PDF are saved next to the
output JSON file.

When to use ``--plot``:

- After running ``xeisd score`` when you want a quick visual sanity check
  of how well the ensemble back-calculations match the experimental SAXS curve
- When preparing figures for publications or presentations
- When debugging whether ``--saxs-scale-factor``, ``--rg``, or
  ``--saxs-qrg-max`` settings are producing reasonable results

The output filenames are derived from the ``-o`` output path.  For example,
if ``-o score_output.json`` is used, the plots will be:

- ``score_output_saxs_overlay.png``
- ``score_output_saxs_overlay.pdf``

The plot uses the non-interactive ``Agg`` matplotlib backend, so it works on
HPC nodes without a display.

Example::

    xeisd score \
        -df /path/to/data_dir \
        -nc 964 \
        -nr 211 \
        --saxs-scale-factor 2.0 \
        --rg 74 \
        --saxs-qrg-max 1000 \
        --plot \
        -o score_output.json

Exhaustive grid searches
------------------------

Use ``xeisd score --grid-search-1`` to score every single conformer, and
``--grid-search-2`` to score every distinct unordered pair at equal weights.
With 10,000 candidates the pair search scores 49,995,000 ensembles. The
result is exhaustive for the supplied pool, ensemble size, weights, and
scoring settings. The optimizer samples larger ensembles by exchanging members.

The names replace ``--per-conformer`` and ``--per-conformer-pairs``.
Existing grid flag spellings are accepted for script compatibility. The
original default output paths, ``per_conformer_scores.csv`` and
``per_conformer_pairs.csv.gz``, also work with older consumers. Set new paths
with ``--grid-search-1-output`` and ``--grid-search-2-output``.
``--grid-search-2-top-n`` sets how many rows each pair summary retains.

Run both grids in one command to compare the best pair with the best single
conformer under identical settings::

    xeisd score -df condition_data -pdbs conformers \
        --modules saxs cs --saxs-backend pepsi \
        --grid-search-1 --grid-search-1-output singles.csv \
        --grid-search-2 --grid-search-2-output pairs.csv.gz \
        -o ensemble_score.json

Use ``--modules saxs`` for SAXS alone. For SAXS plus CS the tables include
``total_score = saxs_score + cs_score``, and the pair grid writes a
``*_top_total.csv`` summary. The scores use the selected amplitude and
pointwise-correction settings. ``saxs_ls_chi2`` is the separate
amplitude-fitted least-squares diagnostic.

Grid tables retain zero-based ``tes_index`` or ``tes_index_1`` and
``tes_index_2``, plus PDB filenames when a pool is supplied. For two live
backends on SAXS alone, ``--saxs-backend both --plot-saxs-ls-extremes``
selects the lowest and highest amplitude-fitted chi-square for each backend.
It saves an LS overlay and a second figure showing the actual X-EISD profiles
and residual terms. The LS extremes can differ from the highest and lowest
X-EISD scores.

Use standard ``bc_*.saxs`` inputs for precomputed curves. The old NPZ loader,
feature catalog join and external reference CSV have been archived. Run both grids together for matched
best-single comparison CSVs. To extract the highest-scoring pairs or the
singles with lowest SAXS RMSE, use the same PDB pool with ``subset``::

    xeisd subset -pdbs conformers -r pairs_top_total.csv -ne 25 -of best_pairs
    xeisd subset -pdbs conformers -r singles.csv -ne 25 \
        --sort-by saxs_rmse -of lowest_rmse

The score command accepts the same SAXS amplitude controls as the optimizer.
Run each treatment and backend separately::

    # Native fixed-amplitude X-EISD
    --saxs-amplitude-mode fixed --saxs-pointwise-correction on

    # Globally aligned experimental-error likelihood (pure-LS ordering)
    --saxs-amplitude-mode ls-aligned --saxs-pointwise-correction off

    # Sequential global alignment followed by the X-EISD delta(q) correction
    --saxs-amplitude-mode ls-aligned --saxs-pointwise-correction on

The raw ``saxs_ls_chi2`` remains a diagnostic and is never added directly to
the chemical-shift score. ``total_score`` instead adds the selected SAXS
log-likelihood to the chemical-shift log-likelihood.

CRYSOL Parameter Tuning
------------------------

When ``-pdbs`` is provided and SAXS back-calculation is performed internally,
the code calls CRYSOL for each PDB.  The following CLI flags
expose the most commonly adjusted CRYSOL v3 parameters:

``--lm``
    Order of spherical harmonics.  Higher values give more accurate profiles
    for larger or more aspherical particles but are slower.
    **Default:** 20.  Typical range: 15--50.

``--ns``
    Number of points in the calculated SAXS profile.
    By default this is derived from the retained experimental q-grid.

``--smax``
    Maximum scattering vector in the computed profile (in inverse angstroms).
    By default this is 1.05 times the largest retained experimental q value.

``--shell``
    Solvent shell model. Accepted values: ``water``, ``directional``.
    **Default:** ``water``.

``--dns``
    Solvent density (in e/Å³).
    **Default:** 0.334.

``--dro``
    Contrast of the hydration shell (in e/Å³).
    **Default:** 0.03.

``--fb``
    Order of the Fibonacci grid used for orientational average.
    **Default:** 17.

These flags are available on both ``xeisd optimize`` and ``xeisd score``.

Example -- higher harmonics order for a large particle::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 65 \
        -eps 20000 \
        -m max \
        -nex 1000 \
        --lm 30 \
        --ns 200 \
        --smax 0.6 \
        --saxs-scale-factor 2.0 \
        -of /path/to/output_dir

Example -- score with custom CRYSOL settings::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --lm 30 \
        --ns 200 \
        --dro 0.05 \
        --plot \
        -o crysol_custom_score.json

Pepsi-SAXS Back-Calculator Backend
-----------------------------------

As an alternative to CRYSOL, you can use `Pepsi-SAXS <https://team.inria.fr/nano-d/software/pepsi-saxs/>`_
as the SAXS back-calculation engine.  This is activated via:

``--saxs-backend``
    Choose the SAXS back-calculator.  Accepted values: ``crysol`` (default),
    ``pepsi``.

When ``--saxs-backend pepsi`` is specified, the code uses ``Pepsi-SAXS``
(which must be on ``$PATH`` or installed at ``~/.local/bin/Pepsi-SAXS``)
instead of CRYSOL.

The shared profile-grid parameters have the same command-line names:

- ``--ns`` controls the number of output profile points
- ``--smax`` controls the maximum scattering vector (mapped to Pepsi-SAXS ``-ms``)

Hydration contrast must use backend-specific units. CRYSOL ``--dro`` is an
absolute excess electron density in ``e/A^3``. Pepsi-SAXS ``--dro`` is a
percentage of the bulk solvent density. X-EISD therefore exposes the following
Pepsi-only controls and never forwards CRYSOL ``--dro`` to Pepsi-SAXS:

``--pepsi-dro-percent``
    Hydration-shell contrast as a percentage of bulk solvent. If omitted,
    Pepsi-SAXS uses its native prediction default.

``--pepsi-bulk-sld``
    Bulk solvent scattering-length density in the units accepted by
    Pepsi-SAXS (``10^-6 A^-2``). If omitted, Pepsi-SAXS uses its water default.

``--pepsi-ncoeff``
    Explicit spherical-harmonic expansion order. If omitted, the order is
    selected adaptively by Pepsi-SAXS.

``--pepsi-esmodel``
    Excluded-solvent model: ``0`` selects the Fraser model (default), and ``1``
    selects numeric density integration.

The CRYSOL-only flags ``--lm``, ``--shell``, ``--dns``, ``--dro``, and ``--fb``
are ignored when Pepsi-SAXS is selected. Solvent and hydration parameters
should be fixed across all conformers in one ensemble-selection study; fitting
them independently can bias conformer ranking.

Example -- optimize using Pepsi-SAXS::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 65 \
        -eps 20000 \
        -m max \
        -nex 1000 \
        --saxs-backend pepsi \
        --saxs-qmax 0.796 \
        --saxs-dmax 221 \
        --saxs-scale-factor 0.749 \
        --pepsi-dro-percent 5 \
        --pepsi-bulk-sld 3.45 \
        --pepsi-esmodel 0 \
        -of /path/to/output_dir

Example -- score using Pepsi-SAXS with a plot::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --saxs-backend pepsi \
        --saxs-qmax 0.796 \
        --saxs-dmax 221 \
        --saxs-scale-factor 0.749 \
        --pepsi-dro-percent 5 \
        --pepsi-bulk-sld 3.45 \
        --pepsi-esmodel 0 \
        --plot \
        -o pepsi_score.json

The ``0.796``, ``221``, ``0.749``, ``5``, and ``3.45`` values above are a
system-specific example based on an experimentally assessed q-range, Dmax,
peak concentration, fixed hydration protocol, and high-salt buffer. They are
not universal defaults.

Top-scoring subset selection
----------------------------

Use ``xeisd subset -r`` with a grid-search score table, or with the
``results.csv`` and ``indices.csv`` from one optimization run. The default
ranks by the weighted total when available, otherwise the weighted module
score or the total native score. Override it with ``--sort-by``. For example,
``saxs_rw_score`` ranks by absolute weighted SAXS score and ``saxs_rmse``
ranks by ascending error.

Example::

    xeisd subset \
        -i /path/to/indices.csv \
        -r /path/to/results.csv \
        -pdbs /path/to/pdb_dir \
        -ne 5 \
        --sort-by saxs_rw_score \
        -of /path/to/subset_output

Inter-Swap Conformer Reweighting (``--reweight``)
-------------------------------------------------

X-EISDv2.2 adds an optional inter-swap reweighting step to ``xeisd optimize``
via the ``--reweight`` flag.  This original mode is preserved and still scans
one emphasized conformer at a time.

After each conformer exchange attempt (accepted or rejected), the code tests
non-uniform per-conformer weight vectors drawn from the single-heavy anchor
list (defaults to ``0.33, 0.67``) for every ensemble member.  For an ensemble
of size ``fc = N``, this produces ``N × k`` trial weight vectors per scan,
where ``k`` is the number of anchors (e.g. 12 trials per fixed-ensemble scan
for ``fc=6`` and the default 2 anchors). A non-driven run performs one scan
after each exchange attempt; a driven run also scans the initial ensemble.

For each trial the weighted-average SAXS curve is scored against the
experimental data.  The best-scoring weight vector (or the uniform baseline
if no trial improves it) is stored in ``best_rw_state`` and written to the
extra columns in ``results.csv`` at the end of each epoch.

``--reweight-combinatorial`` enables a separate mode where every position in
the current ``fc``-member ensemble independently receives one anchor value from
``--reweight-values`` and the full vector is then normalized to sum to 1.
For example, with anchors ``0.33,0.67,1.0`` and ``fc=6``, one candidate state
can be proportional to ``[1, 2/3, 1, 1/3, 1/3, 1]`` before normalization.

Because that mode evaluates ``k ** fc`` candidates per fixed-ensemble scan,
the CLI includes
``--reweight-max-combos`` as a hard guard.  The default limit is 5000
candidates per scan, which allows ``3 ** 6 = 729`` but blocks much larger
requests unless you raise the threshold explicitly.

``--reweight-simplex`` enables a strictly positive discrete probability grid.
Each final weight is selected directly from ``--reweight-values`` and only
vectors that already sum to 1 are retained; the values are not normalized
after assignment. The default grid is ``0.1,0.2,...,1.0``. For ``fc > 1``,
this excludes both zero-weight passengers and one-hot states. ``fc=1`` remains
the physically required ``[1.0]`` state.

The equal-weight state remains the scientific baseline even when it is not on
the requested grid, such as ``[1/3,1/3,1/3]`` for ``fc=3``. This guarantees
that the reported reweighted score cannot be worse than the unweighted score.
With the default decile grid, the unique candidate counts including this
baseline are 1, 9, 37, 85, and 126 for ``fc=1`` through ``fc=5``.

``--reweight-simplex-sampled`` provides the corresponding scalable search for
larger ensembles. In this mode, ``--reweight-values`` are multipliers of the
uniform weight ``1/fc`` rather than absolute weights. The default relative grid
is ``0.5,1.0,1.5,2.0,2.5,3.0``. Thus every final weight lies between
``0.5/fc`` and ``3/fc`` and valid vectors already sum to one without
normalization. The uniform vector is always retained, and a deterministic
sample selected from ``--random-seed`` keeps the complete per-scan candidate
budget at ``--reweight-simplex-samples`` (126 by default). This avoids both
zero-weight members and exhaustive high-dimensional enumeration.

**Key design points:**

* The default swap decision uses the flat uniform average. With
  ``--reweight-driven-swaps``, the best weighted score for the active SAXS,
  CS, or joint objective drives acceptance.
* Each weight scan includes the trial ensemble's uniform vector. For joint
  scoring, every tested vector applies to both observables.
* The original ``--reweight`` mode can still use anchor lists that exclude
    ``1.0`` if you want to avoid fully collapsed single-conformer states.
* The combinatorial mode allows anchors such as ``1.0`` because the full
    vector is normalized only after assigning anchors to all positions.

For a joint run, supply SAXS and CS in the input folder and use
``xeisd optimize --reweight --reweight-driven-swaps``. The acceptance score is
the sum of the native SAXS and CS scores at the best shared weight vector.
The optimizer retains the current weighted score and scans each proposed
ensemble before comparing the two. This costs more than scoring saved ensembles.

**Columns added to ``results.csv`` when reweighting is active:**

.. list-table::
   :header-rows: 1

   * - Column
     - Description
   * - ``saxs_rw_rmse``
     - RMSE of best reweighted SAXS curve vs experiment
   * - ``saxs_rw_score``
     - Log-likelihood of best reweighted SAXS curve
   * - ``saxs_chi2``
     - Fixed-mode chi-squared of best reweighted curve
   * - ``saxs_neff``
     - Effective ensemble size of best weight vector
   * - ``w_1`` ... ``w_N``
     - Per-conformer weights for the best weight vector

In ``--saxs-amplitude-mode ls-aligned``, ``saxs_chi2`` is replaced by the
unambiguous ``saxs_rw_ls_scale`` and ``saxs_rw_ls_chi2`` columns. The
equal-weight result in the same row also carries ``saxs_ls_scale`` and
``saxs_ls_chi2``. Fixed-mode headers and values remain unchanged.

**Effective ensemble size** is defined as:

.. math::

    N_{\text{eff}} = \exp\!\left(-\sum_i w_i \ln w_i\right)

For uniform weights :math:`N_{\text{eff}} = N` (maximum diversity).
For a single conformer with weight 1.0, :math:`N_{\text{eff}} = 1`.

Example enable reweighting::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 6 \
        -eps 20000 \
        -m max \
        -nex 2000 \
        --reweight \
        -of /path/to/output_dir

Example enable combinatorial reweighting with custom anchors::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 6 \
        -eps 20000 \
        -m max \
        -nex 2000 \
        --reweight-combinatorial \
        --reweight-values 0.33,0.67,1.0 \
        --reweight-max-combos 5000 \
        -of /path/to/output_dir

Example enable reweight-driven swap acceptance::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 4 \
        -eps 2000 \
        -m max \
        -nex 500 \
        --reweight-combinatorial \
        --reweight-values 0.33,0.67,1.0 \
        --reweight-driven-swaps \
        --reweight-max-combos 5000 \
        -of /path/to/output_dir

Example enable positive-grid reweight-driven swaps::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 5 \
        -eps 10000 \
        -nex 10000 \
        --reweight-simplex \
        --reweight-values 0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8,0.9,1.0 \
        --reweight-driven-swaps \
        -of /path/to/output_dir

Operational note
----------------

If ``-pdbs`` is supplied to ``optimize`` or ``score``, the code infers
``nconfs`` and ``nres`` from the PDB ensemble. In those runs, manually supplied
``-nc`` and ``-nr`` values are effectively redundant.

How to Cite
-----------

.. start-citing

If you use X-EISDv2, please cite::

    (1) James Lincoff, Mojtaba Haghighatlari, Mickael Krzeminski, Joao Teixeira, Gregory Neal-Gomes, Claudu Gardinaru,
    Julie Forman-Kay, Teresa Head-Gordon, https://www.nature.com/articles/s42004-020-0323-0
    
    (2) David H. Brookes, and Teresa Head-Gordon, Experimental Inferential Structure Determination of Ensembles for
    Intrinsically Disordered Proteins, JACS 138, 2016, 4530-4538 DOI: 10.1021/jacs.6b00351

.. end-citing

Engineering Walkthrough
=======================

This section describes what the main commands do internally in this local
``X-EISDv2.1`` workflow.

``xeisd score``
---------------

``score`` evaluates one full ensemble against the experimental data without
trying to improve the ensemble composition.

High-level flow:

#. read experimental files from the data directory
#. read existing back-calculated files if they are present
#. if some back-calculated files are missing and ``-pdbs`` is provided,
   generate them internally with CRYSOL or Pepsi-SAXS
#. for SAXS, optionally filter the experimental q-grid using absolute q and/or qRg cutoffs
#. for SAXS, interpolate each back-calculated curve onto the experimental q-grid
#. for SAXS, optionally apply ``--saxs-scale-factor`` after interpolation
#. compute module scores and module RMSE values for the whole ensemble
#. write a JSON summary with score, RMSE, and average back-calculated values

For SAXS specifically, profile averaging and Bayesian likelihood evaluation are
unchanged. Misaligned q-grids and optional q filtering are handled before
scoring, and ``--saxs-dmax`` can replace the historical residue-count proxy in
the Shannon oversampling correction.

``xeisd optimize``
------------------

``optimize`` performs repeated Monte Carlo style subset optimization over the
starting pool and writes the per-epoch results to ``results.csv`` plus the
chosen conformer indices to ``indices.csv``.

Preparation stage:

#. read experimental data
#. read or generate back-calculated data
#. for SAXS, optionally apply absolute-q and/or qRg filtering to the experimental q-grid
#. for SAXS, interpolate all back-calculated profiles onto that final q-grid
#. for SAXS, optionally apply the scale factor
#. build an internal ``XEISD`` object using the processed experimental and
   back-calculated data

What one epoch means:

Each epoch is one independent optimization run started from a new random seed.
If you request ``--epochs 20000``, then ``optimize`` launches 20,000 separate
optimization trials. Each trial produces one row in ``results.csv`` and one row
in ``indices.csv``.

What happens inside one epoch:

#. randomly choose an initial ensemble of size ``--final-confs`` from the full pool
#. compute the initial module scores for that starting ensemble
#. perform ``--num-exchange`` exchange attempts

What one ``-nex`` attempt means:

During each exchange attempt:

#. randomly remove one conformer from the current ensemble
#. randomly propose one replacement conformer from the full pool that is not
   already present
#. recompute the updated ensemble score
#. if ``--mode max`` is used, accept the move only if the new total score is better
#. if ``--mode mc`` is used, use the Metropolis criterion with ``--mc-beta`` to
   decide whether to accept the move
#. if accepted, keep the new conformer; otherwise restore the old one

At the end of the epoch:

#. collect each module's final RMSE and score
#. write one row to ``results.csv``
#. write the final selected conformer indices to ``indices.csv``

Why many epochs are useful:

Because the optimizer starts from random subsets and proposes random exchanges,
different epochs can land in different local optima. Running many epochs gives
you a larger set of candidate solutions to inspect or subset later.

``xeisd subset``
----------------

Use ``subset`` with an optimizer's ``indices.csv`` to extract final ensembles,
or with a grid-search score table to extract individual conformers or pairs.
Providing ``--results`` ranks the ensembles and writes a
``selected_results.csv`` manifest. With only optimizer indices, selection is
random and can be reproduced using ``--random-seed``. When weighted scores
are present, the default ranking uses the weighted objective.

About the SAXS score / chi-squared logic
----------------------------------------

The SAXS intensity-averaging and Bayesian likelihood equations are unchanged.
The code still:

#. computes the ensemble-averaged back-calculated SAXS profile
#. combines experimental uncertainty with the prescribed back-calculator error
#. optimizes nuisance/error parameters in the X-EISD framework
#. evaluates the final SAXS log-likelihood based score

The local changes affect preprocessing and, when ``--saxs-dmax`` is supplied,
the global Shannon oversampling factor. Legacy behavior is retained when the
new option is omitted.

Output note: RMSE naming
------------------------

The optimizer now labels the error columns in ``results.csv`` as ``*_rmse``.
This is a more accurate label than ``*_rmsd`` because the code computes root
mean squared error values.


SAXS and CS reweighting in 2.2.3
--------------------------------

Use ``xeisd score --reweight`` to test weights for one ensemble.
The ``xeisd optimize`` reweighting flags support chemical shifts alongside
SAXS, using shared weights for joint scoring.
Use ``xeisd optimize --reweight --reweight-driven-swaps`` to score each
proposed exchange with its best tested weights before admitting it.
