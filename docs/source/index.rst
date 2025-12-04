####################
dsgrid
####################

Demand-Side Grid Toolkit
=========================

The dsgrid Python package enables the compilation of high-resolution load datasets
suitable for forward-looking power system and energy analyses. The toolkit
standardizes and aligns diverse datasets containing timeseries information about
future energy use, making comprehensive electricity demand modeling more accessible
and reliable.

For more information, see `NREL's dsgrid page <https://www.nrel.gov/analysis/dsgrid.html>`_.

Who Should Use This Documentation?
===================================

Different users have different needs. Choose your path:

.. grid:: 2
    :gutter: 3

    .. grid-item-card:: Clients & Funders
        :link: getting-started/for-clients-funders
        :link-type: doc

        **Understand dsgrid's capabilities and access high-quality load data.**

        dsgrid provides rigorously validated datasets describing electricity demand across
        scenarios, geographies, time periods, and sectors.

        +++
        :doc:`Browse datasets <data/published-datasets>` |
        :doc:`View projects <projects/current-projects>` |
        :doc:`Contact <contact>`

    .. grid-item-card:: Data Users
        :link: getting-started/for-data-users
        :link-type: doc

        **Access and analyze dsgrid datasets as quickly as possible.**

        Access published dsgrid datasets for your power system analysis, download pre-queried
        results, or write custom queries to extract exactly the data you need.

        +++
        :doc:`Published datasets <data/published-datasets>` |
        :doc:`Query data <data/querying-data>` |
        :doc:`How to cite <citation-attribution>`

    .. grid-item-card:: Dataset Submitters
        :link: getting-started/for-dataset-submitters
        :link-type: doc

        **Contribute your dataset to a dsgrid project.**

        Follow our clear workflow for testing, validating, and submitting datasets to dsgrid
        projects.

        +++
        :doc:`Submission workflow <getting-started/for-dataset-submitters>` |
        :doc:`When to use Spark <fundamentals/apache-spark>`

    .. grid-item-card:: Dataset Mappers
        :link: getting-started/for-dataset-mappers
        :link-type: doc

        **Map your dataset to different dimensions or geographies.**

        Use dsgrid's mapping capabilities to transform your data across time conventions,
        geographic boundaries, or sector classifications.

        +++
        :doc:`Mapping overview <data/mapping-data>` |
        :doc:`Dimension mappings <explanations/components/dimension_mappings>`

    .. grid-item-card:: Project Coordinators
        :link: getting-started/for-project-coordinators
        :link-type: doc

        **Create and manage comprehensive dsgrid projects.**

        Create dsgrid projects, coordinate dataset submissions, create derived datasets,
        write complex queries, and publish comprehensive load data.

        +++
        :doc:`Create projects <tutorials/create_project>` |
        :doc:`Apache Spark <fundamentals/apache-spark>`

    .. grid-item-card:: Developers
        :link: fundamentals/index
        :link-type: doc

        **Deep dive into the toolkit architecture and API.**

        Technical documentation for developers contributing to dsgrid or building
        integrations.

        +++
        :doc:`Architecture <reference/architecture>` |
        :doc:`API reference <reference/dsgrid_api/index>`

Quick Start
===========

.. grid:: 3
    :gutter: 2

    .. grid-item-card::
        :link: data/published-datasets
        :link-type: doc

        **Browse Datasets**
        ^^^

        Access published dsgrid datasets

    .. grid-item-card::
        :link: how_tos/installation
        :link-type: doc

        **Install dsgrid**
        ^^^

        Set up the dsgrid toolkit

    .. grid-item-card::
        :link: tutorials/index
        :link-type: doc

        **Start Tutorial**
        ^^^

        Step-by-step examples

Documentation Sections
======================

:doc:`Data <data/index>`
    Access published datasets, query projects, and understand data formats

:doc:`Projects <projects/index>`
    Learn about dsgrid projects and view current work

:doc:`Fundamentals <fundamentals/index>`
    Technical deep-dive into architecture, API, and Apache Spark

:doc:`How-To Guides <how_tos/index>`
    Quick recipes for common workflows

:doc:`Tutorials <tutorials/index>`
    Step-by-step learning through examples

:doc:`Explanations <explanations/index>`
    Understand concepts and design decisions

:doc:`Reference <reference/index>`
    Complete API and CLI documentation

.. attention::

    **dsgrid is under active development and does not yet have a formal
    package release.** Details listed here are subject to change. Please reach
    out to the :doc:`dsgrid coordination team <contact>` with any questions or
    feedback.

Additional Resources
====================

- :doc:`publications` - Academic papers and reports using dsgrid
- :doc:`citation-attribution` - How to cite dsgrid and its datasets
- :doc:`contact` - Get in touch with the team
- `NREL dsgrid website <https://www.nrel.gov/analysis/dsgrid.html>`_

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Getting Started

   getting-started/index
   getting-started/for-clients-funders
   getting-started/for-data-users
   getting-started/for-dataset-submitters
   getting-started/for-dataset-mappers
   getting-started/for-project-coordinators

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Documentation

   data/index
   projects/index
   fundamentals/index
   how_tos/index
   tutorials/index
   explanations/index
   reference/index

.. toctree::
   :maxdepth: 1
   :hidden:
   :caption: Resources

   publications
   citation-attribution
   contact

Indices and Search
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
