SASBDB curves and reference systems
===================================

This guide describes the development branch.

Read a deposited curve
----------------------

Download the curve from its entry and copy it byte for byte to the input
directory with the name ``exp_<accession>.saxs``. The SAXS parser reads
q, intensity, and intensity uncertainty from a three-column SASBDB curve
or ``index,value,error`` CSV. Use the unit of the downloaded file. SASBDB
plots may display q in a different unit.

The default is inverse ångströms. With ``--saxs-q-units nm`` the parser
converts inverse nanometers to inverse ångströms, :math:`q_{Å^{-1}}=q_{nm^{-1}}/10`.
The conversion occurs in memory and leaves intensity, uncertainty and
source spelling intact. Back-calculated q grids, ``--smax``, ``--saxs-qmax``
and Guinier windows always use inverse ångströms. Residual reports record
the source digest, exact rows and units.

Every retained experimental point must lie within the calculated q range.
Extend the forward calculation or choose a justified experimental window
when coverage is insufficient. ``--saxs-allow-extrapolation`` reproduces
historical linear extrapolation in native commands and emits a warning.
Covariance mode requires coverage and declares the input unit as
``experiments.saxs.q_units`` in the JSON configuration.

Use exact PDB basenames including the extension for entries in
``bc_*.saxs`` and ``bc_*.cs``. With ``-pdbs``, score and optimize order
predictions to match the selected structures. A larger prediction library
can supply a PDB subset. Missing or ambiguous names cause an error. Runs
that supply only counts use the prediction file's order.

For a live back-calculation followed by a search with cached profiles, set
``inputs`` to the directory containing the renamed curve and ``pool`` to a
library for the deposited construct. The example uses inverse ångströms
and fits a single amplitude after merging each ensemble::

    xeisd optimize -df inputs -pdbs pool -fc 1 -eps 1 --monads-only \
        --saxs-backend pepsi --saxs-q-units angstrom --saxs-amplitude-mode ls-aligned \
        --save-saxs-profiles inputs/bc_reference.saxs -of monads
    xeisd optimize -df inputs -pdbs pool -fc 2 -eps 10 -nex 100 -rs 0 \
        --saxs-backend pepsi --saxs-q-units angstrom --saxs-amplitude-mode ls-aligned \
        -of pairs

Use ``--saxs-backend crysol`` and a separate input/output directory for
the CRYSOL branch. For concatenated CS predictions and experiments use
the same deposited construct, consistent residue numbering and the chosen
experimental condition.

Software verification on public SAXS files
------------------------------------------

The raw downloads for
`SASDUE4 <https://www.sasbdb.org/data/SASDUE4/>`__ (223 observations,
0.0103382–0.9948663 Å⁻¹) and
`SASDPT4 <https://www.sasbdb.org/data/SASDPT4/>`__ (200 observations,
0.005–1.0 Å⁻¹) were exercised through native score and optimize with
Pepsi-SAXS and CRYSOL. Both downloaded curves use inverse ångströms.
Reversing the prediction JSON order gave identical results and a shortened
forward grid failed the coverage check. These checks used fixture PDBs
to test the software and data path. The downloads can be obtained directly
from SASBDB.

Reference panels for scientific benchmarking
--------------------------------------------

The entries below define future studies. Sizes are deposited estimates in Å.
Track Guinier and :math:`P(r)` estimates separately. Match construct, assembly,
buffer, amplitude and q window within a comparison. Each sample may have a
different usable q range and intensity scale.

* **XLF homodimer (SASDU47)** provides a folded-head, coiled-coil and
  disordered-tail comparator. The batch dataset is at pH 6.5 in
  150 mM KCl, with Guinier :math:`R_g=36` and :math:`D_{\max}=121`.
  `Deposit <https://www.sasbdb.org/data/SASDU47/>`__ and
  `study <https://doi.org/10.1038/s41594-024-01339-x>`__.
* **SFPQ homodimer (SASDV57)** provides high-salt SEC-SAXS from a larger
  construct. The full-length and :math:`\Delta 599\text{–}707` entries
  use pH 7.4 and 500 mM KNO₃. The full-length deposit gives Guinier
  :math:`R_g=79`, :math:`P(r)` :math:`R_g=95` and :math:`D_{\max}=425`.
  `Full-length and truncated deposits <https://www.sasbdb.org/project/2311/>`__
  and `study <https://doi.org/10.1107/S2059798325005303>`__.
* **PPARγ monomer (SASDWX3)** provides a mixed ordered/disordered monomer
  in pH 7.4, 150 mM KCl. The full-length deposit gives Guinier
  :math:`R_g=37`, :math:`P(r)` :math:`R_g=39` and :math:`D_{\max}=165`.
  The N-terminal truncation uses a different buffer. Compare the constructs
  with that difference in mind.
  `Full-length <https://www.sasbdb.org/data/SASDWX3/>`__ and
  `truncation <https://www.sasbdb.org/data/SASDWY3/>`__.
