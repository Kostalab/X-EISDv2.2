From a conformer library to an ensemble-size comparison
========================================================

Copy ``examples/study.json`` into your study directory and edit the paths,
protein label, search settings, and branches. Paths in the config resolve
relative to the config file. After installing X-EISD, run::

    xeisd workflow study.json

The example sets 10,000 candidate structures, 10,000 epochs, and 10,000 exchange
attempts per epoch. For a first check, reduce those three settings and the
ensemble-size list. All three budgets and the list of sizes are editable.
Run the normal ``xeisd score`` and ``xeisd optimize`` commands directly for
standalone jobs. Each searched ensemble size must be smaller than the
candidate pool. A production run can require substantial CPU time and storage.

1. Supply the conformer generator
---------------------------------

Use ``generator.command: "ldrs"`` with a FASTA, torsion-database JSON and folded
template, or use ``"build"`` with a FASTA and database for a full IDP.
``generator.args`` accepts ordinary IDPConformerGenerator options such as
``-ff``, ``-tol``, ``-etbb``, ``-etss``, ``-rs`` and ``-n``.
Use absolute paths for extra file arguments in these lists. The generator
runs in the study output directory.

For CSSS-guided LDRS, use the optional patched executable documented in
``integrations/README.rst``. Its config adds a ``generator.csss`` path and
``--dloop-off`` to ``generator.args``. It also sets ``generator.executable``
to the patched environment's command. If you already have PDBs from either
generator, replace the ``generator`` object with ``"pool": "path/to/pdbs"``.
Optionally supply ``expected_pool_count``. Inspect the generated structures
for chain coverage, junction geometry, and clashes before interpreting scores.

2. Set the experimental inputs and forward models
-------------------------------------------------

A branch points to one experimental condition. Use the native ``exp_*`` and
``bc_*`` files for whichever observables are included, with one experiment
per observable per branch. The workflow copies experiments byte for byte
and records source hashes. Precomputed predictions must use the matching
PDB basenames and are aligned to the pool order. The same protein can have
SAXS-only, CS-only, combined, or other native X-EISD conditions in separate
data directories.

Choose ``pepsi`` or ``crysol`` to generate SAXS profiles once for the branch,
or ``precomputed`` to use the SAXS files supplied with the data. Two branches
can share the same experiment and use different SAXS calculators. In a live
branch, the requested calculator supplies the curves. Options in
``score_args`` apply to the reference and all ensemble sizes, including
q cutoffs, amplitude treatment, pointwise correction, custom errors,
SAXS backend settings, and chemical-shift chain settings.

For a fixed concentration match, set the branch's ``score_args`` to include
``"--saxs-amplitude-mode", "fixed", "--saxs-scale-factor", "2.0"`` when the
measured sample is at 2 mg/mL and the calculated intensity is on a compatible
1 mg/mL scale. The multiplier applies once to the calculated intensities
after interpolation, for either SAXS backend or precomputed curves. Use the
concentration ratio only when the curves share an absolute intensity
convention and intensity scales linearly with concentration. In
``ls-aligned`` mode the fitted amplitude absorbs this uniform multiplier,
so use fixed amplitude to retain the concentration-matched I(0).

For a SASBDB reference, retain the accession, original scattering file,
construct and oligomeric state, solution conditions, and q and intensity
units. Place a byte-for-byte copy of the downloaded curve in the branch input
directory as ``exp_<accession>.saxs``. X-EISD reads the three-column data
directly, including the comment headers or ATSAS metadata present in many
downloads. The custom ``index,value,error`` CSV also works.

Confirm the units of the downloaded file from the deposit or publication.
The SAXS plot on the SASBDB entry can display different q units from the
download. For a curve tabulated in inverse nanometers, set
``"score_args": ["--saxs-q-units", "nm"]`` or append those arguments to a
branch's existing settings. The default is inverse ångströms. The conversion
affects q in memory, including the Guinier fit, and keeps the source file,
intensity and uncertainty intact. Define calculator grids, ``--saxs-qmax``
and ``guinier_window_Ainv`` in inverse ångströms. The profile grid must
cover every retained experimental q value.

With ``-pdbs``, native score and optimize match precomputed ``bc_*.saxs``
and ``bc_*.cs`` entries by exact PDB basename (including ``.pdb``).
A prediction file can contain a larger pool. Missing or duplicate model
identities raise an error. Runs using only conformer and residue counts use
the prediction file's order.

3. Search and rank across ensemble sizes
----------------------------------------

Use ``search_args`` for the native optimizer's max or Monte Carlo mode
and its optional weight search. The workflow scores every single conformer
exactly under each branch's scoring settings and uses the best as its
reference. It then calls ``xeisd optimize`` for each larger size and scores
the winning epoch against that same reference. The default ``rank_by`` is
``search``, which follows the weighted total for driven swaps and the
uniform objective for ordinary searches. For an explicit choice, use
``uniform`` or ``weighted``. A weighted ranking requires weighted scores
for every active observable.

Inspect each branch's ``ensemble_sizes.csv`` and
``total_score_vs_ensemble_size.png``. Ensemble complementarity is the
winning total minus the matched best single-conformer total. For a fixed
branch these two rankings are equivalent across ensemble size. Each
search records the original ``results.csv`` and ``indices.csv``, and
``winning_members.csv`` gives the PDB names, order, weights, and dimensions.
Run alternate ``xeisd score`` grids or the optional covariance workflow
on selected candidates when those comparisons are of interest. Use
``commands.jsonl`` to trace or schedule individual commands. The workflow
runs locally or inside your own allocation.

4. Compare reference proteins
------------------------------

Use a row per accession, condition and scoring branch in your comparison.
Record the highest total and individual observable scores, ensemble size,
and matched complementarity. Compare raw likelihoods within matched input
and error settings. For comparisons across proteins, report q coverage,
observable count, amplitude policy, residuals and a clearly defined
normalized fit metric alongside the raw scores.

The member table reports geometric Cα Rg and maximum Cα separation for
each winning PDB. The ensemble's merged SAXS prediction is saved separately
as ``winning_profile.csv`` in raw back-calculator intensity units. For
optional experimental and calculated Guinier Rg values, give the branch a
``guinier_window_Ainv`` containing the two limits of a justified low-q
interval. The outputs record the fitted window and its maximum qRg.
Use a documented P(r) analysis for scattering Dmax, for example a deposited
SASBDB result or a consistently rerun GNOM or BIFT analysis. Record the
method, units, and window for both experiment and prediction. A scattering
Dmax and a maximum Cα separation describe different measurements.

See the `SASBDB help <https://www.sasbdb.org/help/>`__ and the
`SAS publication guidelines <https://journals.iucr.org/d/issues/2017/09/00/jc5010/index.html>`__
for sample metadata and reporting conventions.
