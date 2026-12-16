Usage
=====

This page documents the input formats and commands for X-EISDv2.2.

Optional ``--residual-plots`` on score/optimize writes final-ensemble SAXS
residuals in experimental q order, with distribution and dependence checks.
Covariance score/optimize share this reporting option. Each epoch is kept
separate, and the best summary uses the actual search objective. See
``residuals.rst`` for equations, output files and examples.

Overview
========

The typical workflow is:

#. prepare a data directory containing experimental files named ``exp_*.saxs``,
   ``exp_*.cs``, etc.
#. optionally place precomputed back-calculated files in the same directory
   using the ``bc_*`` prefix
#. run ``xeisd optimize`` to search for high-scoring subsets
#. inspect ``results.csv`` and ``indices.csv``
#. run ``xeisd subset`` to materialize chosen ensembles as PDB folders
#. optionally run ``xeisd score`` on a complete ensemble for a direct score report

The local additions documented here focus on SAXS handling:

#. automatic interpolation of back-calculated SAXS profiles to the experimental q-grid
#. optional SAXS intensity scaling after interpolation
#. optional qRg filtering of the experimental SAXS grid before scoring
#. top-scoring subset selection from ``results.csv``

Data Layout
===========

``xeisd`` expects a data folder containing experimental files with the
``exp_`` prefix and, optionally, back-calculated files with the ``bc_`` prefix.

Examples::

    exp_example.saxs
    bc_example.saxs
    exp_example.cs
    bc_example.cs

For SAXS, a common local workflow is:

#. generate a SAXS JSON file from SPyCi-PDB / CRYSOL
#. rename or copy it into the data directory as ``bc_*.saxs``
#. run ``xeisd optimize`` or ``xeisd score`` directly on that folder

SAXS q is in inverse ångströms. For an experimental CSV use
``index,value,error``; for a calculated SAXS JSON file supply a ``format``
array of q values and one intensity array per PDB. In native score and
optimize, put the profiles in the same natural filename order as the PDB
pool. The integrated workflow aligns precomputed predictions to the pool
by basename. Ensure the calculated grid spans every retained experimental
q value. Native score and optimize use linear extrapolation outside it.

Use experimentally reported uncertainties in the same units as each
observable. Chemical shifts and their uncertainties are in ppm, J couplings
and RDCs are in Hz, and geometric distances and hydrodynamic radii are
in ångströms. See ``components/parser.py`` for columns supported by each
CSV or NMR-STAR adapter.

Chemical-shift pH and equivalent chains
========================================

The chemical-shift controls are shared by ``xeisd optimize`` and
``xeisd score``:

``--cs-ph INT``
    Pass the experimental pH to live UCBShift prediction. It defaults to 5 and
    has no effect when no live chemical-shift back-calculation is required.

``--cs-chain-mode first|mean-equivalent``
    ``first`` retains the legacy first residue-number match.
    ``mean-equivalent`` averages all predictions with the same residue number,
    which is appropriate only when those chains are experimentally equivalent.
    It fails explicitly if fewer than two matching predictions are available.

The selected chain mode also aligns precomputed ``bc_*.cs`` JSON. For an
equivalent homodimer measured at pH 4, use::

    xeisd score \
        -df /path/to/condition_matched_data \
        -pdbs /path/to/homodimer_pdbs \
        --cs-ph 4 \
        --cs-chain-mode mean-equivalent \
        -o score.json

The optimizer accepts the same two options. Experimental chemical-shift rows
remain in their ordinary ``index,resnum,atomname,value,error`` format.

See **Exhaustive grid searches** below for single-conformer and pair scoring.

``xeisd optimize``
==================

Purpose
-------

``optimize`` searches for high-scoring subsets of conformers from a larger pool.

High-level behavior
-------------------

For each optimization run, the code:

#. reads the experimental data
#. reads existing back-calculated data if present
#. or generates missing back-calculated data from ``-pdbs`` if needed
#. preprocesses SAXS data so experimental and back-calculated curves use the same q-grid
#. runs many independent optimization epochs
#. writes summary results to ``results.csv`` and selected indices to ``indices.csv``

Epoch and exchange logic
------------------------

One epoch is one independent optimization trial started from a random initial
subset of size ``--final-confs``.

Inside one epoch, the code performs ``--num-exchange`` exchange attempts:

#. remove one conformer from the current subset
#. propose one replacement conformer from the full pool
#. recompute the ensemble score
#. accept or reject the move

Acceptance depends on ``--mode``:

``max``
    Keep the change only if the new score is better.

``mc``
    Use the Metropolis criterion with ``--mc-beta`` so some worse moves may be
    accepted probabilistically.

At the end of each epoch, one row is written to ``results.csv`` and one row is
written to ``indices.csv``.

Important SAXS options
----------------------

``--saxs-scale-factor``
    Multiply back-calculated SAXS intensities after interpolation.

``--rg``
    Radius of gyration used only when qRg filtering is requested.

``--saxs-qrg-max``
    Keep only experimental SAXS points satisfying ``q * Rg <= cutoff`` before
    interpolation and scoring.

Notes:

#. Interpolation itself does not use ``Rg``.
#. ``Rg`` is only used for optional q-range filtering.
#. ``--saxs-qrg-max 1000`` is a permissive cutoff that usually keeps most or all points.
#. ``--saxs-qrg-max 1.3`` is much stricter.

Example using an existing ``bc_*.saxs`` file::

    xeisd optimize \
        -df /path/to/data_dir \
        -nc 19359 \
        -nr 211 \
        -fc 65 \
        -eps 20000 \
        -m max \
        -nex 1000 \
        --saxs-scale-factor 2.0 \
        --rg 74 \
        --saxs-qrg-max 1000 \
        -of /path/to/output_dir

Example where back-calculation is done from PDBs::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 75 \
        -eps 2000 \
        -m mc \
        -nex 1000 \
        --saxs-scale-factor 2.0 \
        --rg 74 \
        --saxs-qrg-max 1000 \
        -of /path/to/output_dir

Operational note:

If ``-pdbs`` is supplied, the code infers ``nconfs`` and ``nres`` from the PDB
ensemble, so manual ``-nc`` and ``-nr`` values are redundant in that case.

LS-aligned SAXS objective
-------------------------

The optimizer defaults to the native fixed-amplitude, pointwise-corrected
SAXS objective. To fit one global amplitude after constructing each candidate
ensemble profile, use::

    --saxs-amplitude-mode ls-aligned

For weights that sum to one, the optimizer calculates

.. math::

    B_{\mathrm{ens}}(q)=\sum_iw_iB_i(q)

before fitting

.. math::

    \alpha=\max\!\left(0,
    \frac{\sum_q B_{\mathrm{ens}}I_{\exp}/\sigma_{\exp}^2}
    {\sum_q B_{\mathrm{ens}}^2/\sigma_{\exp}^2}\right).

No member receives its own scale. This merge-before-fit rule is shared by
equal weighting, single-heavy, combinatorial, simplex, sampled-simplex, and
reweight-driven searches.

``--saxs-pointwise-correction on`` then applies the native X-EISD
:math:`\delta(q)` model to :math:`\alpha B_{\mathrm{ens}}`. Use
``--saxs-pointwise-correction off`` for the experimental-error-only control,
whose ordering matches ascending ``saxs_ls_chi2``. Correction-off omits the
nuisance variable entirely and is available only in LS-aligned mode. With the
correction on, ``-ce saxs:VALUE`` supplies the positive finite ``sigma_bc``.

Example::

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
        -of /path/to/ls_delta_output

Use a separate run for ``--saxs-backend crysol``. Do not sum Pepsi and CRYSOL
scores, because they are alternate forward models for the same SAXS data.

LS-aligned rows add ``saxs_ls_scale`` and ``saxs_ls_chi2`` for the uniform
ensemble. Reweighted rows add ``saxs_rw_ls_scale`` and
``saxs_rw_ls_chi2``. The optimizer also writes ``.saxs_synergy.log``, which
scores all loaded monads exactly under the same configuration and compares the
best ensemble with that ES=1 reference. The log reports score differences,
their exponentials, identities, weights, and effective ensemble size. A
reweighted result is labeled synergistic only when its score gain exceeds
``1e-12`` and its effective size exceeds ``1+1e-12``.

LS alignment removes absolute-amplitude/I(0) information. Scores are comparable
only within the same q-grid, backend protocol, pointwise-correction setting,
and ``sigma_bc``. A common input scale such as ``--saxs-scale-factor`` changes
the fitted alpha inversely but does not change the aligned profile.

SAXS and CS Reweighting (2.2.3)
-------------------------------

``xeisd score --reweight`` adds the simple scan to scoring one fixed
ensemble. The JSON keeps the usual equal-weight results by observable and adds
a ``reweight`` record with weights, member order, effective size, weighted
component scores and weighted total. The default anchors are 0.33 and
0.67. Use ``--reweight-values`` to set a different simple anchor grid.
Use the optimizer for combinatorial and simplex weight searches.
The exhaustive score grids evaluate fixed equal weights.

``xeisd optimize`` supports the existing reweighting flags for SAXS and
chemical shifts. Each weight scan includes the uniform vector (each conformer
has weight ``1/fc``). For a joint SAXS/CS run, include both observables in the
same input folder. The optimizer applies each candidate vector to both
predictions and chooses the largest sum of the two native scores. The native
likelihood settings determine each observable's influence on that sum.
Run ``xeisd optimize --reweight --reweight-driven-swaps`` to use the simple
grid during selection. The optimizer scans weights for the initial ensemble
and for each proposed exchange, then compares the proposal's best weighted
score with the current ensemble's best weighted score. The final member
indices and weights record the same accepted state.
CS-containing runs add ``cs_rw_score``, ``cs_rw_rmse``, ``rw_total_score``
and ``rw_neff``. For a joint run, ``rw_total_score`` equals
``saxs_rw_score + cs_rw_score``, using the same ``w_1`` through ``w_fc`` for
both components.

Inter-Swap Reweighting (``--reweight``)
---------------------------------------

X-EISDv2.2 adds an optional inter-swap reweighting step controlled by the
``--reweight`` flag.

After every conformer exchange attempt (accepted or rejected), the optimizer
tests the values supplied by ``--reweight-values`` as the weight for each
conformer in turn, distributing the remaining weight uniformly across all
other conformers. The default values are ``[0.33, 0.67]``.

Decoupling from swap logic
~~~~~~~~~~~~~~~~~~~~~~~~~~

By default, swap acceptance uses the flat uniform average and reweighting is
reported without steering composition. With ``--reweight-driven-swaps``, the
best tested reweighted score for the active SAXS and/or CS objective controls
swap acceptance. The optimizer scores the initial membership once, scans each
proposed membership before the decision, and keeps the weighted state of the
accepted membership. It records that state in ``results.csv`` at the end of
each epoch.

Interpretation of a 1.0 test weight
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Setting ``w_j = 1.0`` assigns zero weight to all other conformers, collapsing
the ensemble to a single structure.  This is single-structure fitting, not
ensemble reweighting. The default range ``[0.33, 0.67]`` keeps all conformers
contributing, while a user-provided value of ``1.0`` explicitly permits the
effective ensemble to collapse to one member.

Positive discrete simplex mode
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Use ``--reweight-simplex`` when every contributing conformer must have one of
the explicitly requested final weights. Unlike combinatorial reweighting, this
mode does not normalize an arbitrary anchor vector. It retains only vectors
whose supplied values already sum to 1.

The default values are ``0.1,0.2,...,1.0``. Zero is rejected at parsing, and a
multi-conformer vector containing 1.0 cannot sum to one while all other entries
remain positive, so one-hot states are excluded automatically. The ordinary
uniform state remains an eligible baseline even when it is off-grid.

Example::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 3 \
        -eps 10000 \
        -nex 10000 \
        --reweight-simplex \
        --reweight-values 0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8,0.9,1.0 \
        --reweight-driven-swaps \
        -of /path/to/output_dir

The default candidate counts, including the uniform baseline, are:

=.. list-table::
   :header-rows: 1

   * - Ensemble size
     - Candidates
   * - 1
     - 1
   * - 2
     - 9
   * - 3
     - 37
   * - 4
     - 85
   * - 5
     - 126

Scalable sampled simplex mode
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For larger ``fc`` values, use ``--reweight-simplex-sampled``. Its supplied
values are relative multipliers of the uniform weight ``1/fc``. The default
grid ``0.5,1.0,1.5,2.0,2.5,3.0`` therefore imposes direct final weights from
``0.5/fc`` through ``3/fc``. Only positive vectors that sum to one are
eligible; no post-selection normalization occurs.

The uniform baseline plus a deterministic sample of valid nonuniform vectors
forms a fixed candidate budget. The default is 126 candidates and the sample
is reproducible from ``--random-seed``::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 25 -eps 10000 -nex 10000 -rs 0 \
        --reweight-simplex-sampled \
        --reweight-values 0.5,1.0,1.5,2.0,2.5,3.0 \
        --reweight-simplex-samples 126 \
        --reweight-driven-swaps \
        -of /path/to/output_dir

This mode uses the simplex batch scorer to evaluate a fixed number of weight vectors.

New ``results.csv`` columns when ``--reweight`` is active
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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
     - Per-conformer weights for the best configuration

In LS-aligned mode, the reweighted diagnostic columns are instead
``saxs_rw_ls_scale`` and ``saxs_rw_ls_chi2``. The fixed-mode schema is
unchanged.

Effective ensemble size is:

.. math::

    N_{\mathrm{eff}} = \exp\!\left(-\sum_i w_i \ln w_i\right)

Uniform weights give :math:`N_{\mathrm{eff}} = N`; a single-conformer
solution gives :math:`N_{\mathrm{eff}} = 1`.

Example enabling reweighting::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 6 \
        -eps 20000 \
        -m max \
        -nex 2000 \
        --reweight \
        -of /path/to/output_dir

``xeisd score``
===============

Purpose
-------

``score`` evaluates one complete ensemble against the experimental data without
performing subset optimization.

High-level behavior
-------------------

The code:

#. reads experimental data
#. reads existing back-calculated data, or generates missing back-calculated data if ``-pdbs`` is provided
#. for SAXS, optionally filters the experimental q-grid by qRg
#. interpolates back-calculated SAXS profiles onto the final experimental q-grid
#. optionally applies the SAXS scale factor
#. computes X-EISD scores and RMSE values
#. writes a JSON output report

The underlying Bayesian / X-EISD scoring equations are unchanged. The local
change is the SAXS preprocessing needed to align mismatched q-grids cleanly.

SAXS-only module filter
-----------------------

Add ``--modules saxs`` to restrict ``xeisd score`` to SAXS even when other
experimental modules are present in the data directory.

Example::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --modules saxs \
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

Example::

    xeisd score \
        -df /path/to/data_dir \
        -nc 19359 \
        -nr 211 \
        --saxs-scale-factor 2.0 \
        --rg 74 \
        --saxs-qrg-max 1000 \
        -o score_output.json

SAXS overlay plot
-----------------

Add ``--plot`` to generate a publication-quality SAXS overlay after scoring::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --plot \
        -o score_output.json

When SAXS data is present, the plot shows:

#. **Black solid line** -- experimental I(q)
#. **Cornflowerblue semi-transparent lines** -- individual back-calculated conformer profiles
#. **Firebrick dashed line** -- average ensemble I(q)

Outputs are ``score_output_saxs_overlay.png`` (300 dpi) and
``score_output_saxs_overlay.pdf``.  The ``Agg`` backend is used so the plot
works on headless HPC nodes.

Output
------

``score`` writes a JSON file containing, for each module:

#. ``score``
#. ``rmse``
#. ``avg_bc_value``

CRYSOL Parameter Tuning
========================

Overview
--------

When SAXS back-calculation is performed internally (i.e.\ ``-pdbs`` is
provided and no precomputed ``bc_*.saxs`` file is found), each PDB is
processed by CRYSOL v3.  The default CRYSOL settings work
well in many situations, but large or aspherical particles (such as IDPs
with extended conformations) may benefit from adjusted parameters.

Seven CRYSOL parameters are now exposed via the command line in both
``xeisd optimize`` and ``xeisd score``.

Available parameters
--------------------

.. list-table::
   :header-rows: 1

   * - Flag
     - Description
     - Default
     - Typical range
   * - ``--lm``
     - Order of spherical harmonics
     - 20
     - 15 -- 50
   * - ``--ns``
     - Number of profile points
     - 101
     - 51 -- 501
   * - ``--smax``
     - Maximum scattering vector (Å⁻¹)
     - 0.5
     - 0.3 -- 1.0
   * - ``--shell``
     - Solvent shell model (``water`` or ``directional``)
     - ``water``
     -
   * - ``--dns``
     - Solvent density (e/Å³)
     - 0.334
     - 0.33 -- 0.34
   * - ``--dro``
     - Contrast of hydration shell (e/Å³)
     - 0.03
     - 0.00 -- 0.06
   * - ``--fb``
     - Fibonacci grid order
     - 17
     - 15 -- 18

When to change the defaults
---------------------------

``--lm`` (spherical harmonics order)
    Increase ``--lm`` when the protein is large (Rg > ~50 Å) or highly
    aspherical (elongated IDPs, multidomain proteins).  Values of 30--50 are
    common for IDP ensembles.  Higher values give more accurate CRYSOL
    profiles at the cost of longer computation time.

``--ns`` (number of profile points)
    Increase ``--ns`` when your experimental data has a dense q-grid and you
    want finer resolution in the back-calculated profile.  The default of 101
    is enough for most SEC-SAXS beamline data.  200--300 is more appropriate
    when the experimental file has 300+ data points.

``--smax`` (maximum q)
    Set this to match or slightly exceed the highest q-value in your
    experimental data.  If your experimental SAXS file extends to q = 0.8 Å⁻¹
    but ``--smax`` is only 0.5, the interpolation will have to extrapolate
    (a warning is printed).  Setting ``--smax 0.85`` avoids that.

``--dro`` (hydration shell contrast)
    The default 0.03 works for most globular proteins.  IDPs with more solvent
    exposure sometimes benefit from a slightly higher value (0.04--0.05).
    If you suspect hydration shell density mismatch, run ``xeisd score --plot``
    with different ``--dro`` values and compare the overlay plots.

Tutorial: typical CRYSOL tuning workflow
-----------------------------------------

This is a step-by-step example of tuning CRYSOL parameters for a large IDP.

**Step 1: baseline score with defaults.**

Run ``xeisd score`` first to get a baseline SAXS RMSE::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --plot \
        -o base_score.json

Check the RMSE and inspect the overlay plot.

**Step 2: increase harmonics for a large protein.**

If the overlay plot shows systematic deviations at mid-to-high q, increase
``--lm``::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --lm 30 \
        --plot \
        -o lm30_score.json

**Step 3: match ns and smax to the experimental grid.**

If the experimental data has 383 points up to q = 0.87 Å⁻¹::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --lm 30 \
        --ns 400 \
        --smax 0.9 \
        --plot \
        -o hires_score.json

**Step 4: compare hydration shell settings.**

Test a higher hydration shell contrast::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --lm 30 \
        --ns 400 \
        --smax 0.9 \
        --dro 0.05 \
        --plot \
        -o dro05_score.json

Compare the RMSE and overlay plots between ``hires_score.json`` and
``dro05_score.json``.

**Step 5: run a full optimization with the best settings.**

Once you have identified the CRYSOL settings that give the lowest score RMSE,
use them in the full optimization::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 65 \
        -eps 20000 \
        -m max \
        -nex 1000 \
        --lm 30 \
        --ns 400 \
        --smax 0.9 \
        --dro 0.05 \
        -of /path/to/output_dir

Pepsi-SAXS Backend
==================

Overview
--------

`Pepsi-SAXS <https://team.inria.fr/nano-d/software/pepsi-saxs/>`_ is an
alternative SAXS back-calculator that uses an adaptive multipole expansion
method.  It can be significantly faster than CRYSOL for large structures and
may produce comparable-quality profiles.

Activation
----------

Select the backend with ``--saxs-backend``::

    --saxs-backend pepsi      # use Pepsi-SAXS
    --saxs-backend crysol     # use CRYSOL (the default)

Prerequisites
-------------

Pepsi-SAXS must be installed and available on the system.  The code looks for
the ``Pepsi-SAXS`` executable on ``$PATH`` (or at ``~/.local/bin/Pepsi-SAXS``).

Verify it is installed::

    Pepsi-SAXS --help

If the command is not found, download the binary from the
`Pepsi-SAXS website <https://team.inria.fr/nano-d/software/pepsi-saxs/>`_ and
place it in ``~/.local/bin/`` or another directory on your ``$PATH``.

Parameter mapping
-----------------

When Pepsi-SAXS is selected, the following ``xeisd`` flags are mapped to
Pepsi-SAXS arguments:

.. list-table::
   :header-rows: 1

   * - ``xeisd`` flag
     - Pepsi-SAXS argument
     - Notes
   * - ``--ns``
     - ``-ns``
     - number of profile points
   * - ``--smax``
     - ``-ms``
     - maximum scattering vector
   * - ``--dro``
     - ``--dro``
     - hydration shell contrast

The remaining CRYSOL-specific flags (``--lm``, ``--shell``, ``--dns``,
``--fb``) are silently ignored when ``--saxs-backend pepsi`` is selected.

Tutorial: Pepsi-SAXS workflow
------------------------------

**Step 1: quick score with Pepsi-SAXS.**

::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --saxs-backend pepsi \
        --plot \
        -o pepsi_base_score.json

**Step 2: compare with CRYSOL.**

Run the same command with the default backend and compare RMSE values::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        --saxs-backend crysol \
        --lm 30 \
        --plot \
        -o crysol_lm30_score.json

Compare the overlay plots side-by-side and choose the backend that gives
the lower RMSE for your system.

**Step 3: optimize using Pepsi-SAXS.**

::

    xeisd optimize \
        -df /path/to/data_dir \
        -pdbs /path/to/pdb_dir \
        -fc 65 \
        -eps 20000 \
        -m max \
        -nex 1000 \
        --saxs-backend pepsi \
        --ns 200 \
        --smax 0.5 \
        -of /path/to/output_pepsi

**Step 4: extract top subsets.**

::

    xeisd subset \
        -i /path/to/output_pepsi/indices.csv \
        -r /path/to/output_pepsi/results.csv \
        -pdbs /path/to/pdb_dir \
        -ne 10 \
        -of /path/to/pepsi_subsets

**Step 5: score the top subset with a plot.**

::

    xeisd score \
        -df /path/to/data_dir \
        -pdbs /path/to/pepsi_subsets/ensemble_1 \
        --saxs-backend pepsi \
        --plot \
        -o pepsi_ensemble1_score.json

CRYSOL vs Pepsi-SAXS: when to use which
-----------------------------------------

- **CRYSOL** is the default and most extensively tested for IDP ensembles.
  Use it when you need fine control over harmonics order (``--lm``) and
  solvent parameters (``--dns``, ``--shell``).
- **Pepsi-SAXS** is often faster and may be preferable for initial exploratory
  runs on large pools (thousands of conformers) or when CRYSOL is not
  installed.  It has fewer tunable parameters.
- For a final publication-quality result, it is good practice to run both
  backends and compare the RMSE and overlay plots.

``xeisd subset``
================

Use ``subset`` to copy PDB files for optimizer ensembles or grid-search hits.
With only optimizer indices, it randomly samples epochs using
``--random-seed``. With a score table, it selects the top rows.

Ranked extraction
-----------------

For optimizer output, supply both ``-i indices.csv`` and ``-r results.csv``
from the same run. For grid-search output, supply just the CSV or CSV.GZ
via ``-r``. Use the original PDB pool in both cases. The command writes
``ensemble_1/``, ``ensemble_2/``, and so on, with a
``selected_results.csv`` manifest with the selected scores, ordered PDB
names, and member indices.

The default ranking uses ``rw_total_score`` when present, then the available
weighted module score, then the reported total or sum of native module
scores. Use ``--sort-by`` to override the metric. RMSE and chi-square
columns rank from lowest to highest. For dual-backend grids, choose one
backend explicitly using, for example, ``--sort-by pepsi_saxs_score``.

Extract the best joint weighted ensembles::

    xeisd subset -pdbs conformers -i optimize_output/indices.csv \
        -r optimize_output/results.csv -ne 25 -of best_weighted

Output Files
============

``results.csv`` from ``optimize``
---------------------------------

Contains one row per epoch. The standard columns are:

.. list-table::
   :header-rows: 1

   * - Column
     - Description
   * - ``index``
     - Zero-based epoch number
   * - ``accepts``
     - Number of swaps accepted in this epoch
   * - ``saxs_rmse``
     - RMSE of uniform ensemble vs experiment
   * - ``saxs_score``
     - Log-likelihood of uniform ensemble

When ``--reweight`` is active, the following extra columns are appended:

.. list-table::
   :header-rows: 1

   * - Column
     - Description
   * - ``saxs_rw_rmse``
     - RMSE of best reweighted curve vs experiment
   * - ``saxs_rw_score``
     - Log-likelihood of best reweighted curve
   * - ``saxs_chi2``
     - Reduced chi-squared of best reweighted curve
   * - ``saxs_neff``
     - Effective ensemble size of best weight vector
   * - ``w_1`` ... ``w_N``
     - Per-conformer weights (N = ``--final-confs``)

``indices.csv`` from ``optimize``
---------------------------------

Contains one row per epoch with the conformer indices selected in that final
optimized subset.

``score_output.json`` from ``score``
------------------------------------

Contains per-module score summaries for one full ensemble.

Attribution
===========

These local workflow additions for ``X-EISDv2.1`` were made by Kostantinos
Vlasakakis, PhD Candidate.
