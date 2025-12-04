.. _data:

####
Data
####

This section covers everything related to accessing, understanding, and working
with dsgrid data.

.. grid:: 2
    :gutter: 3

    .. grid-item-card:: Published Datasets
        :link: published-datasets
        :link-type: doc

        Browse the catalog of published dsgrid datasets available for download
        and analysis.

    .. grid-item-card:: Querying Data
        :link: querying-data
        :link-type: doc

        Learn how to write queries to extract exactly the data you need from
        dsgrid projects.

    .. grid-item-card:: Mapping Data
        :link: mapping-data
        :link-type: doc

        Transform data across dimensions, geographies, and time conventions.

    .. grid-item-card:: Input Datasets
        :link: input-datasets/index
        :link-type: doc

        Requirements and formats for contributing datasets to dsgrid projects.

Data Overview
=============

dsgrid manages multi-dimensional timeseries data describing electricity demand
and other energy metrics. Data is organized in a hierarchical structure:

**Projects**
   Top-level containers that define scope (geography, time period, sectors)
   and coordinate multiple datasets.

**Datasets**
   Individual data contributions from various sources (models, surveys,
   historical data) that are mapped to project dimensions.

**Derived Datasets**
   Created by combining, transforming, or querying project datasets.

Data Dimensions
---------------

All dsgrid data is organized along these dimension types:

- **Geography**: Spatial resolution (counties, states, regions, etc.)
- **Time**: Temporal resolution (hourly, daily, monthly, annual)
- **Sector**: Economic sectors (residential, commercial, industrial, transportation)
- **Subsector**: Detailed categorizations within sectors
- **Metric**: What is being measured (energy, power, emissions, etc.)
- **Scenario**: Future pathways or policy scenarios
- **Model Year**: Projection years for forward-looking analysis
- **Weather Year**: Historical weather patterns used in simulations

See :doc:`Dimensions </explanations/components/dimensions>` for detailed documentation.

Data Access Patterns
====================

**For quick analysis:**
   Download pre-computed datasets from the :doc:`published datasets <published-datasets>`
   catalog.

**For custom queries:**
   Use the dsgrid CLI or Python API to :doc:`query <querying-data>` specific data subsets.

**For data contribution:**
   Follow the :doc:`input datasets <input-datasets/index>` guide to prepare and
   submit your data.

Quick Links
===========

**Access Data:**

- :doc:`Published Datasets <published-datasets>` - Download ready-to-use data
- :doc:`Current Projects </projects/current-projects>` - View active projects
- :doc:`Query Data <querying-data>` - Extract custom subsets

**Understand Data:**

- :doc:`Data Formats </reference/dataset_formats>` - File format specifications
- :doc:`Dimensions </explanations/components/dimensions>` - Dimension types and records
- :doc:`Datasets </explanations/components/datasets>` - Dataset structure

**Contribute Data:**

- :doc:`Input Datasets <input-datasets/index>` - Submission requirements
- :doc:`Dataset Submission Guide </getting-started/for-dataset-submitters>` - Step-by-step workflow

.. toctree::
   :maxdepth: 2
   :hidden:

   published-datasets
   querying-data
   mapping-data
   input-datasets/index
