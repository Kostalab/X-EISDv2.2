Authors and attribution
=======================

X-EISDv2.2 is a research extension of the original X-EISDv2 implementation.
The original scientific methods, inherited software, and new extensions
are distinct contributions.

* **Kostantinos (Kosta) Vlasakakis** developed and maintains the X-EISDv2.2 extensions. These include the
  SAXS preprocessing and backend controls, shared SAXS/CS reweighting,
  residual and covariance workflows, and ensemble-size comparisons.
  `GitHub profile <https://github.com/Kostalab>`__.
* **Zi Hao (Nemo) Liu** (`@menoliu <https://github.com/menoliu>`__) is the
  original software author credited by the
  `upstream X-EISDv2 implementation <https://github.com/THGLab/X-EISDv2>`__.
* Vlasakakis identified, tested and reported the initial-index scoring bug
  with AI assistance; Liu committed and merged the upstream fix on July 2,
  2026 (`PR #22 <https://github.com/THGLab/X-EISDv2/pull/22>`__).
* The upstream project infrastructure is based on João M. C. Teixeira's
  `Python-Project-Skeleton <https://github.com/joaomcteixeira/python-project-skeleton>`__.
  Some inherited reusable code originates from IDPConformerGenerator.
* The original **X-EISD method** is by James Lincoff, Mojtaba Haghighatlari,
  Mickael Krzeminski, João M. C. Teixeira, Gregory-Neal W. Gomes,
  Claudiu C. Gradinaru, Julie D. Forman-Kay and Teresa Head-Gordon.
  `Communications Chemistry 3, 74 (2020) <https://doi.org/10.1038/s42004-020-0323-0>`__.
* **David H. Brookes and Teresa Head-Gordon** introduced EISD.
  `Journal of the American Chemical Society 138, 4530–4538 (2016)
  <https://doi.org/10.1021/jacs.6b00351>`__.

Conformer generation and experimental back-calculators
------------------------------------------------------

These independently developed tools and methods should be cited when their
corresponding workflows are used:

* **IDPConformerGenerator** — João M. C. Teixeira, Zi Hao Liu, Ashley Namini,
  Jie Li, Robert M. Vernon, Mickaël Krzeminski, Alaa A. Shamandy, Oufan Zhang,
  Mojtaba Haghighatlari, Lei Yu, Teresa Head-Gordon and Julie D. Forman-Kay
  (`2022 publication <https://doi.org/10.1021/acs.jpca.2c03726>`__;
  `source <https://github.com/julie-forman-kay-lab/IDPConformerGenerator>`__).
* **Local Disordered Region Sampling (LDRS)** — Zi Hao Liu, João M. C.
  Teixeira, Oufan Zhang, Thomas E. Tsangaris, Jie Li, Claudiu C. Gradinaru,
  Teresa Head-Gordon and Julie D. Forman-Kay
  (`2023 publication <https://doi.org/10.1093/bioinformatics/btad739>`__).
  The optional CSSS-guided integration extends this upstream work.
* **SPyCi-PDB** — Zi Hao Liu, Oufan Zhang, João M. C. Teixeira, Jie Li,
  Teresa Head-Gordon and Julie D. Forman-Kay
  (`2023 publication <https://doi.org/10.21105/joss.04861>`__;
  `source <https://github.com/julie-forman-kay-lab/SPyCi-PDB>`__).
* **CRYSOL / ATSAS** — D. I. Svergun, C. Barberato and M. H. J. Koch
  (`original CRYSOL publication <https://doi.org/10.1107/S0021889895007047>`__);
  for CRYSOL 3, cite D. Franke, M. V. Petoukhov, P. V. Konarev, A. Panjkovich,
  A. Tuukkanen, H. D. T. Mertens, A. G. Kikhney, N. R. Hajizadeh,
  J. M. Franklin, C. M. Jeffries and D. I. Svergun
  (`ATSAS 2.8 publication <https://doi.org/10.1107/S1600576717007786>`__).
  See the `official CRYSOL citation guidance <https://www.embl-hamburg.de/biosaxs/crysol.html>`__.
* **Pepsi-SAXS** — Sergei Grudinin, Maria Garkavenko and Andrei Kazennov
  (`2017 publication <https://doi.org/10.1107/S2059798317005745>`__).
* **UCBShift** — Jie Li, Kochise C. Bennett, Yuchen Liu, Michael V. Martin
  and Teresa Head-Gordon (`2020 publication <https://doi.org/10.1039/C9SC06561J>`__).

For additional SPyCi-PDB calculation options, when used:

* **DEER-PREdict** — Giulio Tesei, João M. Martins, Micha B. A. Kunze,
  Yong Wang, Ramon Crehuet and Kresten Lindorff-Larsen
  (`2021 publication <https://doi.org/10.1371/journal.pcbi.1008551>`__).
* **HullRadSAS** — Patrick J. Fleming, John J. Correia and Karen G. Fleming
  (`2023 publication <https://doi.org/10.1007/s00249-022-01627-8>`__).
* **PALES** — Markus Zweckstetter and Ad Bax
  (`software and original references <https://spin.niddk.nih.gov/bax/software/PALES/>`__).

This project also relies on the work of the Python, NumPy, SciPy, pandas,
natsort, Matplotlib and Numba communities.

Acknowledgments
---------------

Steven M. Pascal, Julie D. Forman-Kay and Zi Hao Liu are gratefully
acknowledged for scientific discussions and guidance on the cl-Par-4
SAXS and X-EISD research. These acknowledgments are distinct from
authorship of the v2.2-specific software extensions.

Licensing and citations
-----------------------

The original X-EISDv2 copyright and terms are preserved in
`LICENSE <../LICENSE>`__ (The Regents of the University of California).
The optional IDPConformerGenerator integration retains its
`upstream Apache 2.0 license <../integrations/LICENSE-IDPConformerGenerator>`__.
External dependencies and calculators retain their own authorship and terms.
Cite EISD, X-EISD, the software version and the relevant calculators used.
See `CITATION.cff <../CITATION.cff>`__ for machine-readable citation metadata.
