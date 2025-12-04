.. _citation-attribution:

######################
Citation & Attribution
######################

This page provides guidelines for citing dsgrid and datasets produced using
the toolkit.

Citing the dsgrid Toolkit
=========================

When using the dsgrid toolkit in your research, please cite:

.. code-block:: bibtex

    @software{dsgrid,
      author = {NREL dsgrid Team},
      title = {dsgrid: Demand-Side Grid Toolkit},
      url = {https://github.com/dsgrid/dsgrid},
      institution = {National Renewable Energy Laboratory}
    }

Citing dsgrid Datasets
======================

Each published dataset has its own citation requirements. When using data from
a dsgrid project:

1. **Cite the specific dataset** using the DOI provided in the
   :doc:`published datasets catalog </data/published-datasets>`

2. **Cite the dsgrid toolkit** (see above)

3. **Acknowledge underlying data sources** as appropriate (e.g., ResStock,
   ComStock, TEMPO)

Example Dataset Citation
------------------------

.. code-block:: bibtex

    @techreport{dsgrid_standard_scenarios_2024,
      title = {Standard Scenarios 2024: Hourly Electricity Load Profiles},
      author = {NREL dsgrid Team},
      institution = {National Renewable Energy Laboratory},
      year = {2024},
      doi = {10.XXXX/XXXXX}
    }

Acknowledging Underlying Data
=============================

dsgrid datasets typically integrate data from multiple sources. When using
dsgrid data, please also acknowledge the underlying data sources:

**ResStock**
   Residential building energy model data. See
   `ResStock documentation <https://resstock.readthedocs.io/>`_ for citation
   requirements.

**ComStock**
   Commercial building energy model data. See
   `ComStock documentation <https://nrel.github.io/ComStock.github.io/>`_ for
   citation requirements.

**TEMPO**
   Transportation electrification projections. Contact the dsgrid team for
   citation requirements.

**Other Sources**
   Check the documentation for specific datasets for additional attribution
   requirements.

License
=======

dsgrid is open-source software released under the BSD 3-Clause License.

Published datasets may have their own licensing terms. Check the documentation
for each dataset for specific license information.

Questions
=========

For questions about citation or attribution:

- :doc:`Contact the dsgrid team </contact>`
- `GitHub Discussions <https://github.com/dsgrid/dsgrid/discussions>`_

See Also
========

- :doc:`publications` - Related publications
- :doc:`data/published-datasets` - Available datasets
- :doc:`contact` - Get in touch
