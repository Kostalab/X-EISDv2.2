============
Installation
============

Install X-EISD from the source checkout with Python, Git for cloning the
checkout, and a C++ compiler for the IDPConformerGenerator extension.
The package installs pinned public revisions of IDPConformerGenerator and
SPyCi-PDB alongside its numerical dependencies.

Install in a virtual environment
--------------------------------

From the cloned checkout, create and activate a Python 3.10 environment::

    python3.10 -m venv .venv
    source .venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install "setuptools>=70,<80" wheel "pybind11>=2.13.6,<3"
    python -m pip install --no-build-isolation .
    xeisd --version

In tcsh, activate it with ``source .venv/bin/activate.csh``. For development,
use ``python -m pip install --no-build-isolation -e .`` after installing the
build tools above. The pinned IDPConformerGenerator source declares
pybind11 2.6.x for its isolated build; that older version can fail on recent
C++ compilers. The explicit build-tool installation and ``--no-build-isolation``
use a compatible version without modifying the upstream source.

Install with Python 3.13
------------------------

For Python 3.13, create and activate the environment with ``python3.13``.
The upstream IDPConformerGenerator source declares an older pybind11 build
dependency. Install a compatible pybind11 into this environment and use it
for the source build::

    python -m pip install --upgrade pip
    python -m pip install "setuptools>=70,<80" wheel "pybind11>=2.13.6,<3"
    python -m pip install --no-build-isolation .
    xeisd --version

Install with Conda
------------------

From the same checkout, create the supplied environment and install the package::

    conda env create -f requirements.yml
    conda activate xeisd
    python -m pip install "setuptools>=70,<80" wheel "pybind11>=2.13.6,<3"
    python -m pip install --no-build-isolation .
    xeisd --version

Scoring and optional back-calculators
-------------------------------------

Supply a pool of PDBs from IDPConformerGenerator, LDRS, or another generator.
Include existing back-calculations in the input directory as ``bc_*.saxs``,
``bc_*.cs``, or the corresponding observable format. See :doc:`usage` for the
file layouts and scoring commands.

To generate back-calculations during a run, install the relevant tool:

* **CRYSOL** is the default SAXS backend. Install CRYSOL from
  `ATSAS <https://www.embl-hamburg.de/biosaxs/software.html>`__.
  Make ``crysol`` available on ``PATH`` or set ``ATSAS`` to the installation
  root containing ``bin/crysol``. The software is distributed separately
  under the ATSAS license.
* **Pepsi-SAXS** is selected with ``--saxs-backend pepsi``. Place
  the `Pepsi-SAXS executable <https://team.inria.fr/nano-d/software/pepsi-saxs/>`__
  on ``PATH``.
* **Live chemical shifts** use UCBShift. Follow the
  `SPyCi-PDB installation guide <https://spyci-pdb.readthedocs.io/en/latest/installation.html>`__
  and put the directory containing ``CSpred.py`` on ``PYTHONPATH``.
* Live J-coupling, NOE, PRE, and smFRET calculations use the public
  `SPyCi-PDB package <https://github.com/julie-forman-kay-lab/SPyCi-PDB>`__
  installed with X-EISD.
