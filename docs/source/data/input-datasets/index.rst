.. _input-datasets:

##############
Input Datasets
##############

This section covers everything you need to know about preparing and submitting
datasets to dsgrid projects.

Overview
========

To contribute a dataset to dsgrid, you need to:

1. **Format your data** according to dsgrid's data format specifications
2. **Define dimensions** that describe your dataset's structure
3. **Create configuration files** that document your dataset
4. **Validate** that your dataset meets all requirements
5. **Submit** to a project (with dimension mappings if required)

.. grid:: 2
    :gutter: 3

    .. grid-item-card:: Data Formats
        :link: /reference/dataset_formats
        :link-type: doc

        Learn about the one-table and two-table formats for dataset files.

    .. grid-item-card:: Dimensions
        :link: /explanations/components/dimensions
        :link-type: doc

        Understand dimension types and how to define dimension records.

    .. grid-item-card:: Dataset Configuration
        :link: /how_tos/create_dataset_dimensions
        :link-type: doc

        Create configuration files for your dataset.

    .. grid-item-card:: Submission Workflow
        :link: /getting-started/for-dataset-submitters
        :link-type: doc

        Step-by-step guide to the submission process.

Dataset Requirements
====================

All dsgrid datasets must:

**Define all dimension types:**
   Every dataset must define a dimension for each of the dsgrid
   :ref:`dimension types <explanations/components/dimensions:dimension types>`.
   Dimensions can be "trivial" (single record) if the dataset doesn't vary
   along that dimension.

**Use a supported data format:**
   Data files must use one of the :doc:`supported formats </reference/dataset_formats>`:

   - **One-table format** - All data in a single table
   - **Two-table format** - Separates dimension records from values

**Pass validation:**
   Datasets must pass dsgrid's validation checks for:

   - Configuration file syntax
   - Data format compliance
   - Dimension record consistency
   - Value completeness

**Provide metadata:**
   Datasets must include descriptive metadata:

   - Dataset ID (unique identifier)
   - Name and description
   - Data source information
   - Dimension definitions

Dimension Types
===============

Every dataset must define these dimensions:

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Dimension Type
     - Description
     - Examples
   * - Geography
     - Spatial extent
     - Counties, states, census regions
   * - Time
     - Temporal resolution
     - Hourly 2018, annual 2020-2050
   * - Sector
     - Economic sector
     - Residential, commercial, industrial
   * - Subsector
     - Detailed categorization
     - Building types, vehicle classes
   * - Metric
     - What is measured
     - Energy consumption, peak demand
   * - Scenario
     - Future pathway
     - Reference, high electrification
   * - Model Year
     - Projection year
     - 2020, 2030, 2040, 2050
   * - Weather Year
     - Weather pattern year
     - 2012, TMY3

See :doc:`Dimensions </explanations/components/dimensions>` for complete documentation.

Getting Started
===============

**New to dataset submission?**
   Start with the :doc:`Getting Started guide </getting-started/for-dataset-submitters>`.

**Ready to create a dataset?**
   Follow the :doc:`Create and submit dataset tutorial </tutorials/create_and_submit_dataset>`.

**Need format details?**
   Review the :doc:`Data formats reference </reference/dataset_formats>`.

**Questions?**
   :doc:`Contact the dsgrid team </contact>` for assistance.

Related Documentation
=====================

- :doc:`Getting started for submitters </getting-started/for-dataset-submitters>`
- :doc:`Create and submit dataset tutorial </tutorials/create_and_submit_dataset>`
- :doc:`Data formats reference </reference/dataset_formats>`
- :doc:`Dimensions </explanations/components/dimensions>`
- :doc:`Dimension mappings </explanations/components/dimension_mappings>`
- :doc:`Apache Spark guide </fundamentals/apache-spark>` (for large datasets)
