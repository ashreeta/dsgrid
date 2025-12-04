.. _getting-started-data-users:

##############################
Getting Started: Data Users
##############################

Welcome! This guide helps you quickly access and use dsgrid datasets for your
power system analysis.

What You Can Do
===============

As a data user, you can:

- **Access published datasets** describing electricity demand across scenarios,
  geographies, and time periods
- **Query existing projects** to extract specific subsets of data
- **Download pre-computed results** for common analysis scenarios
- **Map data** to different time conventions or geographies

Your Quick Path to Data
========================

Follow these steps to get started:

1. **Browse Available Datasets**

   Start by exploring what datasets are available:

   - :doc:`Published Datasets </data/published-datasets>` - Catalog of available data
   - :doc:`Current Projects </projects/current-projects>` - Active dsgrid projects

2. **Understand the Data Structure**

   Learn how dsgrid organizes data:

   - :doc:`Data Formats </reference/dataset_formats>` - How data is structured
   - :doc:`Dimensions </explanations/components/dimensions>` - Understanding dataset dimensions
   - :doc:`Datasets </explanations/components/datasets>` - Conceptual overview

3. **Access the Data**

   Choose your access method:

   - **Download pre-queried data**: Many projects provide ready-to-use datasets
   - **Query yourself**: Write custom queries for your specific needs
     (:doc:`querying guide </data/querying-data>`)
   - **Use the API**: Programmatic access (:doc:`API reference </reference/dsgrid_api/index>`)

4. **Cite Your Work**

   When using dsgrid data in publications:

   - :doc:`Citation and Attribution </citation-attribution>` - Proper citation guidelines

What You'll Need
================

**Minimum requirements:**

- Python 3.10 or later (for custom queries)
- Basic familiarity with pandas DataFrames (for custom queries)
- Web browser (for browsing published datasets)

**For custom queries:**

- Installed dsgrid package (:doc:`installation guide </how_tos/installation>`)
- Understanding of SQL-like query syntax (helpful but not required)

**You typically do NOT need:**

- Apache Spark (pre-computed results don't require Spark)
- Deep understanding of dsgrid internals
- Dataset submission access

Common Use Cases
================

Browse Published Datasets
-------------------------

**Goal:** Find and download a dataset for your analysis

**Steps:**

1. Visit :doc:`Published Datasets </data/published-datasets>`
2. Find a dataset matching your needs (geography, time period, scenarios)
3. Download the dataset or access link
4. Load into your analysis tool (Python, R, Excel, etc.)

Query a Project
---------------

**Goal:** Extract a specific subset of data from a dsgrid project

**Steps:**

1. Install dsgrid (:doc:`installation </how_tos/installation>`)
2. Choose your project from :doc:`current projects </projects/current-projects>`
3. Write a query (:doc:`how-to guide </how_tos/query_project>`)
4. Execute and download results

**Example query:**
"Give me 2030 residential electricity load for California counties,
summed by end-use, at hourly resolution"

Map Data to Your Geography
---------------------------

**Goal:** Convert a dataset to your specific geographic boundaries

**Steps:**

1. Identify the dataset's current geography
2. Check available mapping options (:doc:`mapping guide </data/mapping-data>`)
3. Apply the mapping transformation
4. Export mapped data

Tutorials
=========

We recommend starting with these tutorials:

1. :doc:`Query a dsgrid project </tutorials/query_project>`

   Learn to extract custom subsets of data

2. :doc:`Query a dataset </tutorials/query_dataset>`

   Understand how to query individual datasets

Frequently Asked Questions
==========================

**Do I need Apache Spark to use dsgrid data?**

No! Spark is only needed if you're:

- Creating or submitting datasets
- Running queries on very large projects (multi-TB scale)
- Performing complex dimension mappings

For accessing published datasets or running small queries, Spark is not required.

**What file formats does dsgrid use?**

dsgrid primarily uses Parquet format for efficient storage and querying of large
datasets. You can easily convert to CSV or other formats using Python.

**Can I access data without coding?**

Yes! Many dsgrid projects provide:

- Pre-computed CSV files for common scenarios
- Downloadable summary reports

**How do I cite dsgrid data?**

See our :doc:`Citation and Attribution Guide </citation-attribution>` for
specific citation requirements for each dataset.

**Where can I get help?**

- :doc:`Contact page </contact>` - Reach out to the dsgrid team
- `GitHub Issues <https://github.com/dsgrid/dsgrid/issues>`_ - Report bugs or request features

Next Steps
==========

Ready to dive deeper?

- :doc:`Browse published datasets </data/published-datasets>` - Start exploring data
- :doc:`Query a project </tutorials/query_project>` - Write your first query
- :doc:`Installation guide </how_tos/installation>` - Set up dsgrid
- :doc:`Data querying </data/querying-data>` - Learn advanced querying

Need something different?

- :doc:`Dataset submission </getting-started/for-dataset-submitters>` - Contribute data
- :doc:`Project coordination </getting-started/for-project-coordinators>` - Lead a project
- :doc:`Fundamentals </fundamentals/index>` - Technical deep-dive
