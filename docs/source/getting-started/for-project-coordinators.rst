.. _getting-started-project-coordinators:

##########################################
Getting Started: Project Coordinators
##########################################

Welcome! This guide provides an overview of creating and managing dsgrid projects,
coordinating dataset submissions, and publishing comprehensive load data.

What is a Project Coordinator?
==============================

A project coordinator is responsible for:

- **Creating dsgrid projects** that define the scope and structure for load data
- **Coordinating dataset submissions** from multiple contributors
- **Creating derived datasets** by combining and transforming submitted data
- **Writing and running queries** to produce analysis-ready outputs
- **Publishing data** for use by data users and stakeholders

This is typically the most technical role in the dsgrid ecosystem, requiring
familiarity with the full dsgrid workflow and often Apache Spark.

Project Coordinator Workflow
============================

.. code-block:: text

    1. Design Project
           ↓
    2. Create Project Configuration
           ↓
    3. Register Project
           ↓
    4. Coordinate Dataset Submissions
           ↓
    5. Create Derived Datasets
           ↓
    6. Run Queries
           ↓
    7. Publish Results

Step 1: Design Your Project
============================

Before creating configuration files, define:

**Scope:**

- What geographic region does this project cover?
- What time period? (historical, future projections, or both)
- What sectors? (residential, commercial, transportation, industrial)
- What scenarios will be included?

**Base Dimensions:**

Define the project's base dimensions---the common framework all datasets will
map into:

- :doc:`Geography dimension </explanations/components/dimensions>` (e.g., counties, states, utility territories)
- Time dimension (e.g., hourly 2018-2050)
- Sector and subsector dimensions
- Scenario and model year dimensions

**Expected Datasets:**

- What datasets will be submitted?
- What dimensions will each dataset provide?
- What mappings will be needed?

Step 2: Create Project Configuration
=====================================

A dsgrid project requires several configuration components:

**Project config file:**

Defines project metadata and dimension requirements.

.. code-block:: json5

    {
        "project_id": "my_project_2024",
        "name": "My Load Study 2024",
        "description": "Regional electricity load analysis...",
        "dimensions": {
            // Base dimension definitions
        },
        "datasets": [
            // Expected dataset submissions
        ]
    }

**Base dimension files:**

CSV files defining each base dimension's records.

**Supplemental dimensions (optional):**

Alternate dimension resolutions for query flexibility.

See :doc:`Create a project </tutorials/create_project>` for a complete example.

Step 3: Register Your Project
==============================

Register the project with dsgrid:

.. code-block:: console

    $ dsgrid registry projects register project_config.json5 -r /path/to/registry

This validates the configuration and adds the project to the registry.

Step 4: Coordinate Dataset Submissions
=======================================

Work with dataset contributors to submit their data:

1. **Share project requirements** with contributors

   - Base dimension definitions
   - Required dimension mappings
   - Data format specifications
   - Validation requirements

2. **Review submitted datasets**

   - Check mapping completeness
   - Validate data quality
   - Verify dimension consistency

3. **Troubleshoot issues**

   - Help with mapping problems
   - Resolve dimension mismatches
   - Support Spark configuration

See :doc:`Dataset submission guide </getting-started/for-dataset-submitters>` for
the contributor perspective.

Step 5: Create Derived Datasets
================================

Derived datasets combine and transform submitted datasets:

**Common uses:**

- Calculate residuals (e.g., "other" sector by subtraction)
- Apply growth rates to historical data
- Aggregate across dimensions
- Create scenario variations

.. code-block:: console

    $ dsgrid query project run derived_dataset_query.json5

See :doc:`Create derived datasets </tutorials/create_derived_dataset>` for details.

Step 6: Run Queries
===================

Queries extract data in specific formats for analysis:

**Query capabilities:**

- Filter by dimension records (e.g., specific states, scenarios)
- Aggregate across dimensions (e.g., sum sectors, average time)
- Map to supplemental dimensions
- Export to various formats

.. code-block:: console

    $ dsgrid query project run my_query.json5

See :doc:`Query a project </tutorials/query_project>` for examples.

Step 7: Publish Results
=======================

Make data available to users:

- Export to common formats (Parquet, CSV)
- Document data provenance and methodology
- Create data dictionaries
- Publish to appropriate repositories

Technical Requirements
======================

**Computing Resources:**

Most project coordination tasks require significant computing resources:

- **Local machine**: Suitable for small test projects and development
- **HPC (Kestrel)**: Required for production-scale projects

**Apache Spark:**

Project coordinators typically need Spark for:

- Processing large dataset submissions
- Creating derived datasets
- Running complex queries
- Handling dimension mappings that explode data size

See :doc:`Apache Spark guide </fundamentals/apache-spark>` for setup instructions.

**Registry Access:**

- Development: Use local registries for testing
- Production: Coordinate with dsgrid team for shared registry access

Key Tutorials
=============

Complete these tutorials to learn the full workflow:

1. :doc:`Create a project </tutorials/create_project>`

   Set up project configuration and dimensions

2. :doc:`Create and submit a dataset </tutorials/create_and_submit_dataset>`

   Understand the contributor experience

3. :doc:`Map a dataset </tutorials/map_dataset>`

   Learn dimension mapping mechanics

4. :doc:`Create a derived dataset </tutorials/create_derived_dataset>`

   Combine datasets and apply transformations

5. :doc:`Query a project </tutorials/query_project>`

   Extract data for analysis

Reference Documentation
=======================

- :doc:`Projects concept </explanations/components/projects>`
- :doc:`Datasets concept </explanations/components/datasets>`
- :doc:`Dimension mappings </explanations/components/dimension_mappings>`
- :doc:`CLI reference </reference/cli>`
- :doc:`API reference </reference/dsgrid_api/index>`

Best Practices
==============

**Start small:**
   Create a test project with sample data before scaling up.

**Document thoroughly:**
   Future users and contributors will rely on your documentation.

**Validate early:**
   Catch problems in dataset submissions before they propagate.

**Plan for scale:**
   Consider data sizes and Spark requirements from the start.

**Coordinate closely:**
   Maintain close communication with dataset contributors.

Getting Help
============

**Technical questions:**

- :doc:`Contact the dsgrid team </contact>`
- `GitHub Issues <https://github.com/dsgrid/dsgrid/issues>`_
- `GitHub Discussions <https://github.com/dsgrid/dsgrid/discussions>`_

**Examples:**

- Review existing dsgrid projects for reference
- Check the tutorials for working examples

Next Steps
==========

Ready to create a project?

1. Review :doc:`project concepts </explanations/components/projects>`
2. Complete the :doc:`create project tutorial </tutorials/create_project>`
3. Set up :doc:`Apache Spark </fundamentals/apache-spark>`
4. :doc:`Contact the team </contact>` for shared registry access

**Other roles:**

- :doc:`Submit datasets </getting-started/for-dataset-submitters>` - Contribute data
- :doc:`Query data </getting-started/for-data-users>` - Access existing datasets
- :doc:`Map datasets </getting-started/for-dataset-mappers>` - Transform dimensions
