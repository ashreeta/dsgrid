.. _fundamentals:

############
Fundamentals
############

This section provides technical deep-dives into dsgrid's architecture,
components, and the technologies it uses.

.. grid:: 2
    :gutter: 3

    .. grid-item-card:: Apache Spark
        :link: apache-spark
        :link-type: doc

        Setting up and configuring Spark for dsgrid workloads.

    .. grid-item-card:: Architecture
        :link: /reference/architecture
        :link-type: doc

        Technical architecture of the dsgrid system.

    .. grid-item-card:: CLI Reference
        :link: /reference/cli
        :link-type: doc

        Complete command-line interface documentation.

    .. grid-item-card:: API Reference
        :link: /reference/dsgrid_api/index
        :link-type: doc

        Python API documentation.

Overview
========

dsgrid is built on two key technologies:

**SQL Database (SQLite)**
   Holds dsgrid registries---metadata on and relationships between dsgrid
   components (dimensions, datasets, dimension mappings, projects, derived
   datasets, queries).

**Big Data Engine (Apache Spark)**
   Performs database operations across a cluster of computational nodes,
   enabling processing of terabyte-scale datasets.

Understanding when and how to use these technologies is essential for
effective dsgrid usage.

When Do I Need Spark?
=====================

**You likely DO need Spark if:**

- Your dataset is > 10 GB
- You're performing complex dimension mappings that increase data size
- You're working with hourly data across many years and geographies
- You're running queries that join multiple large datasets
- You're creating derived datasets from large source datasets

**You likely DON'T need Spark if:**

- Your dataset is < 5 GB
- You're just validating configuration files
- You're doing development or testing with sample data
- You're accessing pre-computed published datasets

**Still unsure?**
Start without Spark. If operations fail or take too long, switch to Spark.

See :doc:`Apache Spark guide <apache-spark>` for setup instructions.

Computing Environments
======================

dsgrid supports two main computing environments:

Standalone (Local)
------------------

Running on a personal laptop or single server:

- Suitable for development, testing, small datasets
- Limited by local memory and CPU
- Spark runs in local mode or local standalone cluster

See :doc:`Apache Spark <apache-spark>` for local setup.

HPC (Kestrel)
-------------

Running on NREL's high-performance computing cluster:

- Required for production-scale projects
- Provides distributed computing resources
- Spark runs across multiple compute nodes

See :doc:`Apache Spark <apache-spark>` for HPC setup.

Technical Documentation
=======================

**Architecture & Design:**

- :doc:`System architecture </reference/architecture>`
- :doc:`Data models </reference/data_models/index>`

**Interfaces:**

- :doc:`CLI reference </reference/cli>`
- :doc:`CLI fundamentals </reference/cli_fundamentals>`
- :doc:`Python API </reference/dsgrid_api/index>`

**Concepts:**

- :doc:`Dimensions </explanations/components/dimensions>`
- :doc:`Datasets </explanations/components/datasets>`
- :doc:`Projects </explanations/components/projects>`
- :doc:`Queries </explanations/queries>`

.. toctree::
   :maxdepth: 2
   :hidden:

   apache-spark
