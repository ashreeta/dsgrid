.. _getting-started-dataset-submitters:

######################################
Getting Started: Dataset Submitters
######################################

Welcome! This guide walks you through the process of submitting your dataset to
a dsgrid project.

What You'll Do
==============

As a dataset submitter, you will:

1. **Prepare your dataset** according to dsgrid requirements
2. **Create configuration files** that describe your dataset
3. **Test and validate** your dataset before submission
4. **Submit to a project** (either offline or through the shared registry)
5. **Work with the project coordinator** to ensure successful integration

The Submission Workflow
========================

Step 1: Understand Requirements
--------------------------------

Before starting, review:

- :doc:`Dimensions </explanations/components/dimensions>` - What dimensions you must define
- :doc:`Data formats </reference/dataset_formats>` - One-table or two-table format
- :doc:`Projects </explanations/components/projects>` - Specific requirements from your project coordinator

**Key questions to answer:**

- What dimension types does your dataset cover? (geography, time, sector, etc.)
- What resolution is your data? (hourly? annual? county-level? state-level?)
- What scenarios or model years does it include?
- How large is your dataset? (this affects whether you need Spark)

Step 2: Prepare Your Data
--------------------------

Format your dataset according to dsgrid requirements:

**Choose your format:**

- **One-table format** - Simpler, good for smaller datasets
- **Two-table format** - More efficient for larger datasets

See :doc:`Data formats </reference/dataset_formats>` for details.

**Ensure data quality:**

- No missing values (use appropriate fill values)
- Consistent units (usually kWh or MWh for electricity)
- Valid dimension records (no typos, consistent naming)
- Proper temporal resolution (no gaps in timeseries)

**Tools:**

- Use pandas for small/medium datasets
- Use PySpark for large datasets (see :ref:`when-spark` below)

Step 3: Create Configuration Files
-----------------------------------

Create the required configuration files:

1. **Dataset config** - Describes your dataset metadata and dimensions
2. **Dimension records files** - CSV files defining each dimension
3. **Mapping config** (if submitting to a project) - How to map to project dimensions

:doc:`How to create datasets </how_tos/create_dataset_dimensions>`

**Example minimal dataset config:**

.. code-block:: json5

    {
        "dataset_id": "my_residential_load_2024",
        "dataset_type": "modeled",
        "data_source": "ResStock 2024",
        "dimensions": {
            "geography": {
                "dimension_id": "us_states",
                "dimension_type": "geography"
            },
            "time": {
                "dimension_id": "hourly_2018",
                "dimension_type": "time"
            }
            // ... other dimensions
        }
    }

Step 4: Validate Your Dataset
------------------------------

Test your dataset before submitting:

.. code-block:: console

    $ dsgrid registry datasets register --help

This checks:

- Configuration file syntax
- Data file format compliance
- Dimension consistency
- Record completeness

**Common validation errors:**

- Dimension records in data file but not in dimension definition
- Inconsistent dimension record names
- Missing required dimensions
- Data type mismatches

Step 5: Submit to Project
--------------------------

Choose your submission method:

**Offline submission** (recommended for first-time submitters):

Work with pre-created registry data locally before submitting to shared registries.

**Registry submission** (for experienced users):

Submit directly to the shared registry after validation passes.

:doc:`Full submission tutorial </tutorials/create_and_submit_dataset>`

.. _when-spark:

When Do I Need Apache Spark?
=============================

Use this decision tree to determine if you need Spark:

**You likely DO need Spark if:**

- Your dataset is > 10 GB
- You're performing complex dimension mappings that explode data size
- You're working with hourly data across many years and geographies
- You're submitting to a project with many other large datasets

**You likely DON'T need Spark if:**

- Your dataset is < 5 GB
- You're just validating configuration files
- You're doing a test submission with sample data
- You're submitting a single small dataset

**Still unsure?** Start without Spark. If validation/submission fails or takes
too long, switch to Spark.

:doc:`Apache Spark setup guide </fundamentals/apache-spark>`

Testing Best Practices
======================

Before submitting your full dataset:

1. **Create a test subset**

   - Subset to 1-2 geographies
   - Subset to 1 week or month of data
   - Validate this small version first

2. **Check dimension mappings**

   - Ensure all your dimension records map to project dimensions
   - Check for unmapped records
   - Verify mapping logic makes sense

3. **Validate incrementally**

   - Check config files first (fast)
   - Then check data format (medium)
   - Finally check full consistency (slow)

4. **Use offline mode first**

   - Test submission offline before using shared registry
   - Verify outputs look correct
   - Get feedback from project coordinator

Common Issues and Solutions
============================

**Issue:** "Dimension record 'XYZ' not found in dimension definition"

**Solution:** Check your dimension CSV file. Either:

- Add the missing record to your dimension file, or
- Remove it from your data file (if it's an error)

---

**Issue:** Validation takes forever or runs out of memory

**Solution:** You need Apache Spark. See :ref:`when-spark` above.

---

**Issue:** "Cannot map dimension record 'ABC' to project dimension"

**Solution:** Check the project's base dimensions. You may need to:

- Add a mapping in your dataset-to-project mapping config
- Work with project coordinator to add mapping to project
- Use a different dimension record that already maps

---

**Issue:** Submission fails with Spark errors

**Solution:** Common Spark configuration issues:

- Increase executor memory: ``spark.executor.memory 15g``
- Increase shuffle partitions: ``spark.sql.shuffle.partitions 1000``
- See :doc:`Spark troubleshooting </fundamentals/apache-spark>`

Tutorials
=========

Step-by-step guides:

1. :doc:`Create and submit a dataset </tutorials/create_and_submit_dataset>`

   Complete walkthrough of the entire process

2. :doc:`Create dataset dimensions </how_tos/create_dataset_dimensions>`

   How to properly define your dimensions

Getting Help
============

**Before submitting:**

- Review all documentation thoroughly
- Test with a small subset first
- Validate offline before using shared registry

**If stuck:**

- Contact your project coordinator
- Post on `GitHub Discussions <https://github.com/dsgrid/dsgrid/discussions>`_
- :doc:`Contact dsgrid support </contact>`

**What to include when asking for help:**

- Your dataset config file
- Full error message
- What you've tried already
- Dataset size and characteristics

Next Steps
==========

Ready to submit your dataset?

1. :doc:`Review dimensions </explanations/components/dimensions>`
2. :doc:`Choose your format </reference/dataset_formats>`
3. :doc:`Create config files </how_tos/create_dataset_dimensions>`
4. :doc:`Submit to project </tutorials/create_and_submit_dataset>`

**Other roles:**

- :doc:`Query data </getting-started/for-data-users>` - Access existing datasets
- :doc:`Coordinate projects </getting-started/for-project-coordinators>` - Lead a project
