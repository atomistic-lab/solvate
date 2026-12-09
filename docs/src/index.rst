solvate
=======

.. include:: ../../README.rst
   :start-after: inclusion-readme-intro-start
   :end-before: inclusion-readme-intro-end

Highlights
----------

.. include:: ../../README.rst
   :start-after: inclusion-readme-highlights-start
   :end-before: inclusion-readme-highlights-end

A 30-second example
-------------------

.. code-block:: python

    import solvate

    # A 30 Å cubic, empty box
    box = solvate.models.empty([30, 30, 30, 90, 90, 90])

    # Fill it with SPC/E water at ~1 g/cm^3 (≈ 0.033 molecules / Å³)
    water_box = solvate.SolvatePlanar(box, solvate.models.spce(), density=0.033)

    water_box.atoms.write("water_box.pdb")

Citing solvate
--------------

.. include:: ../../README.rst
   :start-after: inclusion-readme-cite-start
   :end-before: inclusion-readme-cite-end

.. toctree::
   :maxdepth: 2
   :caption: User documentation

   get-started
   user-guide
   api
