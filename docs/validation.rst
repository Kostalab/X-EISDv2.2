Validation and reproducibility
==============================

Software checks
---------------

From an installed source checkout::

    python -m pip install pytest
    python -m pytest tests
    xeisd workflow examples/toy/study.json --output toy_results

GitHub Actions installs the package and runs the suite and synthetic
quick start on Python 3.9 and 3.10 using Ubuntu 24.04 runners and the
compatible build-tool installation documented in :doc:`installation`. The tests cover likelihood calculations,
input precision, ensemble averaging, weight and score consistency, residual
reports, and matched single-conformer references. The synthetic fixture
uses predetermined measurements, predictions and model identities.
A successful result includes a ``COMPLETE`` file and a
``joint/ensemble_sizes.csv`` table with a positive complementarity value
for the two-conformer ensemble.

The optional patched IDPConformerGenerator tests need the setup described
in `the integration guide <../integrations/README.rst>`__. Live CRYSOL,
Pepsi-SAXS and UCBShift need separate installations. The automated quick
start uses precomputed profiles.

Scientific validation
---------------------

Software checks establish that the specified calculations and I/O agree
with tested expectations. To evaluate structural inference, keep the
candidate pool and scoring settings matched across the comparisons and use
experimentally characterized systems. Record the construct, oligomeric state,
buffer, acquisition method, q units and window, intensity amplitude policy,
and how the uncertainties were obtained. Compare against independent
measurements if available. A fit to the restraints used for selection
measures agreement with those restraints. Report sensitivity to the
candidate library, scoring settings, and search depth.
