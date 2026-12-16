Scoring and interpretation
==========================

Ensemble prediction
-------------------

For a linearly averaged observable such as SAXS or chemical shifts, the
prediction for an ensemble is :math:`b_j=\sum_i w_i b_{ij}`, with
:math:`w_i\geq 0` and :math:`\sum_i w_i=1`. Other modules can use
observable-specific averages and nuisance parameters. Equal weights are
the default. Native SAXS and CS may also share one fitted weight vector.

Native SAXS score
-----------------

Let :math:`y_j` be experimental intensity, :math:`s_j` its positive standard
uncertainty, :math:`t` the SAXS back-calculation standard uncertainty, and
:math:`r_j=y_j-\alpha b_j`. The default multiplier :math:`\alpha=1` keeps
the supplied profile amplitude after any fixed preprocessing scale. The
shape-only option fits one nonnegative multiplier after merging the ensemble:

.. math::

   \widehat\alpha=\max\left(0,\frac{\sum_j b_j y_j/s_j^2}{\sum_j b_j^2/s_j^2}\right).

With pointwise correction enabled, the scorer uses

.. math::

   \widehat\delta_j=\frac{t^2}{t^2+s_j^2}r_j.

The native contribution is the sum of the log Gaussian terms for
:math:`\widehat\delta_j` and :math:`r_j-\widehat\delta_j`. In the
implementation, each term at error :math:`x` and standard deviation
:math:`\sigma` is

.. math::

   -\frac12\log(2\pi(\sigma^2+\epsilon))
   -\frac{\gamma x^2}{2(\sigma^2+\epsilon)},\qquad \epsilon=10^{-10}.

For SAXS, :math:`\gamma=D(q_{\max}-q_{\min})/(\pi N_q)` is the native
Shannon oversampling factor. :math:`D` is the supplied scattering
:math:`D_{\max}` in Å, or the legacy residue-count proxy when
``--saxs-dmax`` is omitted. Disabling pointwise correction keeps only the
measurement term. With covariance scoring, the Gaussian alternative
marginalizes the discrepancy using :math:`C=E+K`, where :math:`E` describes
measurements and :math:`K` describes the forward model:

.. math::

   \log p(y\mid b)=-\tfrac12(r^T C^{-1}r+\log\det C+n\log(2\pi)).

See `the covariance guide <covariance.rst>`__ for supported estimators,
amplitude options and artifact validation, and
`the residual guide <residuals.rst>`__ for residual definitions. The native
and covariance scores use different likelihood conventions.

Ensemble search
---------------

The optimizer initializes independent ensembles at a specified size and
proposes exchanges of one member for another from the candidate pool.
Max mode accepts improving moves. Monte Carlo mode accepts a change
in total score :math:`\Delta S` with probability
:math:`\min(1,\exp(\beta\Delta S))`. When driven reweighting is enabled, candidate weights enter
the objective before an exchange is accepted. The exhaustive grid commands
evaluate all single conformers or all equal-weight pairs for a SAXS-containing
condition. Larger-size exchange searches are stochastic and can settle in
local optima. Repeat searches with independent seeds or larger budgets when
the result depends on a small score gain.

The workflow reports ensemble complementarity as the final ensemble score
minus the best single-conformer score under identical settings. A positive
gain indicates better fit within that pool and condition. Larger ensembles
can fit more flexibly, and multiple ensembles can explain the same data.
Treat scores across different datasets, uncertainty settings, or likelihoods
as separate quantities. Use independent observables or held-out measurements
to assess predictive fit. A single good fit cannot identify kinetic exchange,
populations with known accuracy, or a unique structure.
