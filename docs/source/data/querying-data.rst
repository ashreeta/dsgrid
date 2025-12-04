.. _querying-data:

##############
Querying Data
##############

This guide explains how to query dsgrid projects and datasets to extract
exactly the data you need for your analysis.

Overview
========

dsgrid queries allow you to:

- **Filter** data by specific dimension records (e.g., only California, only 2030)
- **Aggregate** across dimensions (e.g., sum all sectors, average across hours)
- **Map** to supplemental dimensions (e.g., different geographic resolutions)
- **Export** results in various formats (Parquet, CSV, pandas DataFrame)

Query Types
===========

Project Queries
---------------

Query across all datasets in a project, with automatic dimension mapping:

.. code-block:: console

    $ dsgrid query project run query_config.json5

Project queries:

- Apply dataset-to-project mappings automatically
- Combine data from multiple datasets
- Support supplemental dimension mappings
- Handle aggregation and filtering

See :doc:`Query a project tutorial </tutorials/query_project>` for examples.

Dataset Queries
---------------

Query a single dataset directly:

.. code-block:: console

    $ dsgrid query dataset run query_config.json5

Dataset queries:

- Work with the dataset's native dimensions
- Don't require project context
- Useful for exploring individual data sources

See :doc:`Query a dataset tutorial </tutorials/query_dataset>` for examples.

Query Configuration
===================

Queries are defined in JSON5 configuration files:

.. code-block:: json5

    {
        // Project or dataset to query
        "project_id": "standard-scenarios-2024",

        // Dimension filtering
        "filters": {
            "geography": ["CA", "OR", "WA"],
            "model_year": ["2030", "2040"],
            "sector": ["residential", "commercial"]
        },

        // Dimension aggregation
        "aggregations": {
            "subsector": "sum",
            "time": "sum"
        },

        // Output configuration
        "output": {
            "format": "parquet",
            "path": "results/"
        }
    }

Query Components
================

Filtering
---------

Limit results to specific dimension records:

.. code-block:: json5

    "filters": {
        // Include only these states
        "geography": ["CA", "TX", "NY"],

        // Include only these years
        "model_year": ["2030"],

        // Include only residential sector
        "sector": ["residential"]
    }

Aggregation
-----------

Combine data across dimension records:

.. code-block:: json5

    "aggregations": {
        // Sum across all subsectors
        "subsector": "sum",

        // Sum across time (e.g., annual totals)
        "time": "sum",

        // Keep geography disaggregated (don't aggregate)
        "geography": null
    }

Supported aggregation methods:

- ``sum``: Add values together
- ``mean``: Calculate average
- ``max``: Maximum value
- ``min``: Minimum value

Dimension Mapping
-----------------

Map to supplemental dimensions defined in the project:

.. code-block:: json5

    "dimension_mapping": {
        // Map counties to states
        "geography": "state_level",

        // Map hourly to monthly
        "time": "monthly"
    }

Running Queries
===============

Using the CLI
-------------

.. code-block:: console

    # Query a project
    $ dsgrid query project run my_query.json5 -o results/

    # Query a dataset
    $ dsgrid query dataset run my_query.json5 -o results/

Using Python
------------

.. code-block:: python

    from dsgrid import RegistryManager

    # Load registry
    registry = RegistryManager.load("/path/to/registry")

    # Get project
    project = registry.get_project("standard-scenarios-2024")

    # Run query
    results = project.run_query("my_query.json5")

    # Convert to pandas
    df = results.to_pandas()

Query Examples
==============

Example 1: State-Level Annual Load
-----------------------------------

Get annual electricity load by state for 2030:

.. code-block:: json5

    {
        "project_id": "standard-scenarios-2024",
        "filters": {
            "model_year": ["2030"],
            "metric": ["electricity"]
        },
        "aggregations": {
            "time": "sum",        // Annual totals
            "subsector": "sum",   // Aggregate subsectors
            "sector": null        // Keep sectors separate
        },
        "dimension_mapping": {
            "geography": "state_level"
        }
    }

Example 2: Hourly Load Profile
-------------------------------

Get hourly load profile for a specific region:

.. code-block:: json5

    {
        "project_id": "standard-scenarios-2024",
        "filters": {
            "geography": ["CA"],
            "model_year": ["2030"],
            "scenario": ["reference"]
        },
        "aggregations": {
            "subsector": "sum",
            "sector": "sum"
        }
        // Keep time disaggregated for hourly profile
    }

Example 3: Peak Load by County
-------------------------------

Find peak hourly load for each county:

.. code-block:: json5

    {
        "project_id": "standard-scenarios-2024",
        "filters": {
            "model_year": ["2030"]
        },
        "aggregations": {
            "sector": "sum",
            "subsector": "sum",
            "time": "max"  // Peak hour
        }
    }

Performance Considerations
==========================

Large Queries
-------------

For queries returning large amounts of data:

- Use Apache Spark for processing
- Consider filtering to reduce data volume
- Aggregate where possible
- Use Parquet output format

See :doc:`Apache Spark guide </fundamentals/apache-spark>` for configuration.

Query Optimization
------------------

**Filter early:**
   Apply filters to reduce data volume before aggregation.

**Aggregate where possible:**
   Aggregating reduces output size and processing time.

**Use appropriate output format:**
   Parquet is more efficient than CSV for large results.

Troubleshooting
===============

Common Issues
-------------

**Query runs out of memory:**

- Increase Spark executor memory
- Add more filters to reduce data volume
- Aggregate more dimensions

**Query takes too long:**

- Check Spark configuration
- Increase parallelism (shuffle partitions)
- Consider pre-computing results

**Dimension not found:**

- Check dimension names match project/dataset
- Verify supplemental dimension is defined

Related Documentation
=====================

- :doc:`Query project tutorial </tutorials/query_project>`
- :doc:`Query dataset tutorial </tutorials/query_dataset>`
- :doc:`Dimensions </explanations/components/dimensions>`
- :doc:`Apache Spark </fundamentals/apache-spark>`
- :doc:`CLI reference </reference/cli>`
