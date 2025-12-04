.. _published-datasets:

####################
Published Datasets
####################

This page catalogs dsgrid datasets available for public use. All datasets are
validated, documented, and citable.

.. note::

    This page will be populated as datasets are formally published. Check back
    regularly for updates, or :doc:`contact the dsgrid team </contact>` for
    information about upcoming releases.

Available Datasets
==================

.. note::

    **Coming Soon**

    The dsgrid team is actively working on publishing datasets. Information
    about available datasets will be added here as they become available.

    In the meantime:

    - :doc:`Contact the team </contact>` for early access or collaboration
    - Check :doc:`current projects </projects/current-projects>` for ongoing work
    - Review the :doc:`tutorials </tutorials/index>` using example data

Data Access Guide
=================

When datasets are published, they will be accessible through multiple methods:

Download Pre-Computed Data
--------------------------

Published datasets will provide pre-computed outputs in multiple formats:

**Available formats:**

- **Parquet**: Efficient for large datasets, works with Python/R
- **CSV**: Universal compatibility, good for smaller subsets

**Typical structure:**

.. code-block:: text

    dataset_name/
    ├── load_data/           # Time series data
    │   ├── by_county/       # Geographic partitioning
    │   └── by_sector/       # Sector partitioning
    ├── dimensions/          # Dimension metadata
    ├── metadata.json        # Dataset metadata
    └── README.md            # Documentation

Query Datasets Directly
------------------------

For custom analysis, query datasets directly using the dsgrid toolkit:

.. code-block:: python

    from dsgrid import RegistryManager

    registry = RegistryManager.load("/path/to/registry")
    project = registry.get_project("project-id")

    # Run a query
    results = project.run_query(query_config)
    results.to_pandas()

:doc:`Full query guide </data/querying-data>`

Work with Data
--------------

**Python example:**

.. code-block:: python

    import pandas as pd

    # Load Parquet file
    df = pd.read_parquet("load_data/by_county/county_001.parquet")

    # Basic operations
    annual_load = df.groupby("year")["value"].sum()
    peak_load = df.groupby("county")["value"].max()

**R example:**

.. code-block:: r

    library(arrow)

    # Load Parquet file
    df <- read_parquet("load_data/by_county/county_001.parquet")

    # Basic operations
    annual_load <- aggregate(value ~ year, df, sum)
    peak_load <- aggregate(value ~ county, df, max)

Understanding the Data
=======================

Data Structure
--------------

dsgrid datasets are multi-dimensional:

- **Geography**: Counties, states, utility territories, etc.
- **Time**: Hour of year, time-of-day, season, year
- **Sector**: Residential, commercial, transportation, industrial
- **Subsector**: Building types, vehicle types, etc.
- **End-use**: Heating, cooling, appliances, etc.
- **Scenario**: Reference, high electrification, policy scenarios
- **Metric**: Energy consumption, power demand, etc.

:doc:`Learn more about dimensions </explanations/components/dimensions>`

Data Quality
------------

All published datasets undergo:

- Automated validation checks
- Peer review by project coordinator
- Comparison with historical data where available
- Documentation of known limitations

Units and Conventions
---------------------

**Standard units:**

- Energy: Kilowatt-hours (kWh) or Megawatt-hours (MWh)
- Power: Kilowatts (kW) or Megawatts (MW)
- Time: Hours (local time)

**Time conventions:**

- Hourly data represents the average power during that hour
- Hour 1 = 12:00 AM - 1:00 AM
- All times in local time (adjusted for timezone)

**Geographic conventions:**

- FIPS codes for counties
- State abbreviations for states
- Custom geography defined in project

Dataset Updates
===============

Published datasets follow these update patterns:

- **Major releases**: Comprehensive updates with new model runs
- **Minor updates**: Bug fixes and data corrections
- **Documentation updates**: Improved metadata and guidance

Subscribe to the dsgrid mailing list or watch the GitHub repository for
release announcements.

Citation & Attribution
======================

When using dsgrid datasets:

1. Cite the specific dataset (DOI provided with each release)
2. Cite the dsgrid toolkit
3. Acknowledge underlying data sources (ResStock, ComStock, etc.)
4. Follow any additional attribution requirements

:doc:`Complete citation guide </citation-attribution>`

Support
=======

**Questions about data:**
   :doc:`Contact the dsgrid team </contact>`

**Technical issues:**
   `GitHub Issues <https://github.com/dsgrid/dsgrid/issues>`_

**General questions:**
   `GitHub Discussions <https://github.com/dsgrid/dsgrid/discussions>`_

See Also
========

- :doc:`Query data </data/querying-data>` - Write custom queries
- :doc:`Data formats </reference/dataset_formats>` - Understand data structure
- :doc:`Current projects </projects/current-projects>` - Active dsgrid work
- :doc:`Data user guide </getting-started/for-data-users>` - Getting started
