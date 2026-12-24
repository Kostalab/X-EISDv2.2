============
Installation
============

Prerequisites and Python version
--------------------------------

Install from the source checkout on Linux. Use Git, Python 3.10 or 3.12,
a C++ compiler and Python development headers, and network access to PyPI
and public GitHub source archives. X-EISD installs public, commit-pinned
revisions of IDPConformerGenerator and SPyCi-PDB alongside its numerical
dependencies. No private cluster files or user credentials are needed for
the synthetic example.

On Ubuntu 24.04, the system Python is 3.12. With administrator access::

    sudo apt update
    sudo apt install git build-essential python3 python3-venv python3-dev

On other Linux distributions, install the equivalent prerequisites. On an
HPC system, use a site-provided Python/compiler module or a personal Conda
environment instead of sudo. Confirm that ``python3 --version`` reports the
version you intend to use before creating the environment.

Install in a virtual environment
--------------------------------

From a terminal (bash or another POSIX-compatible shell)::

    git clone https://github.com/Kostalab/X-EISDv2.2.git
    cd X-EISDv2.2
    python3 --version
    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install "setuptools>=70,<80" wheel "pybind11>=2.13.6,<3"
    python -m pip install --no-build-isolation .
    python -m pip check
    xeisd --version

Use ``python3.10`` or ``python3.12`` in place of ``python3`` if that is the
name of your selected interpreter. In tcsh, activate with
``source .venv/bin/activate.csh``. Check ``which python`` and ``which xeisd``
to confirm both commands come from this environment. Activate the same
environment again when opening a new terminal; you need not reinstall.

The pinned IDPConformerGenerator source declares pybind11 2.6.x for its
isolated build; that older version can fail on recent C++ compilers.
The explicit build-tool installation and ``--no-build-isolation`` use a
compatible version without modifying the upstream source. For development,
use ``python -m pip install --no-build-isolation -e .`` instead of the regular
installation after installing the build tools.

Python 3.9 and 3.13
-------------------

The same installation procedure can be used with these interpreters.
See :doc:`validation` for the versions covered by automated checks. Prefer
Python 3.10 or 3.12 for a new installation.

Install with Conda
------------------

If your system lacks Python 3.10, and Conda is already available, create a
dedicated environment instead of the virtual environment above. From the
cloned checkout, with a C++ compiler available::

    conda create -n xeisd python=3.10 pip
    conda activate xeisd
    python -m pip install --upgrade pip
    python -m pip install "setuptools>=70,<80" wheel "pybind11>=2.13.6,<3"
    python -m pip install --no-build-isolation .
    python -m pip check
    xeisd --version

Alternatively, the supplied ``requirements.yml`` describes a Conda
environment with the numerical packages. Create it with
``conda env create -f requirements.yml`` and follow the same activation and
pip installation steps. The automated Linux tests use virtual environments,
not the Conda resolver.

Verify the installation
-----------------------

From the repository root, after activating the environment::

    export MPLBACKEND=Agg
    xeisd workflow examples/toy/study.json --output toy_results
    test -f toy_results/COMPLETE
    cat toy_results/joint/ensemble_sizes.csv

This uses only bundled synthetic data and already calculated predictions.
No CRYSOL, Pepsi-SAXS or UCBShift installation is needed. Use a fresh output
directory on a repeat run. See the
`hands-on tutorial <../examples/toy/README.rst>`__ for expected results and
a SAXS-only adaptation. To run the software tests, see :doc:`validation`.

If installation fails
---------------------

* Check ``python --version``, ``which python`` and ``c++ --version``.
  If Python or the compiler is unavailable, install or load the
  corresponding prerequisite for your platform.
* For a pybind11/C++ build error, confirm that you installed the build
  tools in the active environment and used ``--no-build-isolation``.
* For a download error, check that your site permits access to PyPI and
  the public GitHub source archives. A network failure is not a score failure.
* For a missing external calculator, either install the requested program
  or use precomputed predictions as in the bundled example.
* With a headless Linux session, use ``MPLBACKEND=Agg`` for plot generation.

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
