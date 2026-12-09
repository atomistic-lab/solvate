solvate: A simple tool to create solvated molecular systems in python
=====================================================================

|zenodo|

.. inclusion-readme-intro-start

**solvate** is a lightweight Python package for quickly building initial structures for
molecular dynamics simulations. It is built on top of `MDAnalysis`_, so it interoperates
cleanly with the rest of the MDAnalysis ecosystem and supports every file format
MDAnalysis can read or write.

It is inspired by tools such as GROMACS ``solvate``, but exposes a small, scriptable
Python API that is easy to compose with your own pre-processing pipeline.

.. _`MDAnalysis`: https://www.mdanalysis.org

.. inclusion-readme-intro-end

Highlights
----------

.. inclusion-readme-highlights-start

- **Geometric insertion** — fill rectangular, cylindrical, or spherical regions with
  arbitrary molecules.
- **Fast solvation** — the ``Solvate*`` variants use spatial tiling to populate large
  boxes orders of magnitude faster than naive insertion.
- **Specify** ``n`` **or density** — ask for an exact number of molecules or a target
  number density; solvate figures out the rest.
- **Built-in water models** — SPC/E, TIP3P, and TIP4P/ε are included; custom 3- and
  4-site models are one function call away.
- **MDAnalysis-native** — inputs and outputs are MDAnalysis ``Universe`` objects, so
  writing to any supported format is a one-liner.

.. inclusion-readme-highlights-end

Installation
------------

.. inclusion-readme-installation-start

Install the latest release from PyPI:

.. code-block:: bash

    pip install solvate

Or install the development version directly from GitHub:

.. code-block:: bash

    git clone https://github.com/atomistic-lab/solvate.git
    cd solvate
    pip install .

.. inclusion-readme-installation-end

Usage
-----

See the `documentation`_ for detailed usage instructions and examples.

Also check out the `examples`_ directory for practical use cases.

.. _`documentation`: https://atomistic-lab.github.io/solvate/
.. _`examples`: https://github.com/atomistic-lab/solvate/tree/main/examples

Contributing
------------

Contributions are welcome! Feel free to `open issues`_ and `submit pull requests`_.

.. _`open issues`: https://github.com/atomistic-lab/solvate/issues
.. _`submit pull requests`: https://github.com/atomistic-lab/solvate/pulls

Reference
---------

.. inclusion-readme-cite-start

If you use solvate for your work, please cite it via its `Zenodo`_ record. The DOI
`10.5281/zenodo.20395882`_ always resolves to the latest release; to refer to the exact
version you used, cite that release's DOI as listed on Zenodo.

.. code-block:: bibtex

    @software{solvate,
       title = {solvate},
       author = {Stooß, Henrik
          and Loche, Philip
          and Fischer, Kira
          and Stärk, Philipp
          and Schlaich, Alexander},
       publisher = {Zenodo},
       year = {2026},
       doi = {10.5281/zenodo.20395882},
       url = {https://doi.org/10.5281/zenodo.20395882},
    }

.. _`Zenodo`: https://doi.org/10.5281/zenodo.20395882
.. _`10.5281/zenodo.20395882`: https://doi.org/10.5281/zenodo.20395882

.. inclusion-readme-cite-end

Similar Software
----------------

- `packmol <https://github.com/m3g/packmol>`_
- `mdapackmol <https://github.com/MDAnalysis/MDAPackmol>`_
- `moltemplate <https://moltemplate.org/>`_
- `autosolvate <https://autosolvate.readthedocs.io/en/latest/>`_

.. |zenodo| image:: https://zenodo.org/badge/DOI/10.5281/zenodo.20395882.svg
   :alt: Zenodo DOI
   :target: https://doi.org/10.5281/zenodo.20395882
