.. _projects:

########
Projects
########

A dsgrid project is a collection of datasets that describe energy demand for a
specific region over a specific timeframe. Projects define the common framework
(base dimensions) that all contributing datasets map into.

.. grid:: 2
    :gutter: 3

    .. grid-item-card:: Current Projects
        :link: current-projects
        :link-type: doc

        View active and completed dsgrid projects.

    .. grid-item-card:: Publications
        :link: /publications
        :link-type: doc

        Academic papers and reports using dsgrid data.

What is a dsgrid Project?
=========================

A dsgrid project:

- **Defines scope**: Geographic region, time period, sectors covered
- **Establishes base dimensions**: The common dimensional framework
- **Coordinates datasets**: Specifies expected data contributions
- **Enables queries**: Provides unified access to combined data
- **Publishes results**: Makes data available to users

Key Concepts
============

Base Dimensions
---------------

Every project defines **base dimensions**---the common framework that all
datasets must map into. This includes:

- **Geography**: The spatial resolution (e.g., counties, states)
- **Time**: The temporal coverage and resolution
- **Sector/Subsector**: The sectoral breakdown
- **Scenario**: The scenarios to be analyzed
- **Model Year**: The projection years
- **Weather Year**: The weather patterns used

See :doc:`Dimensions </explanations/components/dimensions>` for details.

Dimension Mappings
------------------

Because datasets use different dimensional representations, each dataset
submission includes **dimension mappings** that transform the dataset's
dimensions to the project's base dimensions.

See :doc:`Dimension mappings </explanations/components/dimension_mappings>`.

Derived Datasets
----------------

Projects can create **derived datasets** by combining, transforming, or
calculating from submitted datasets. Common uses include:

- Calculating residuals (e.g., "other" sector)
- Applying growth rates
- Creating scenario variations
- Aggregating across dimensions

See :doc:`Derived datasets </explanations/components/derived_datasets>`.

Queries
-------

Projects support **queries** that extract data subsets:

- Filter by dimension records
- Aggregate across dimensions
- Map to supplemental dimensions
- Export in various formats

See :doc:`Queries </explanations/queries>`.

Project Workflow
================

.. code-block:: text

    1. Project Creation
       ├── Define scope and base dimensions
       ├── Specify expected datasets
       └── Define supplemental dimensions

    2. Dataset Submission
       ├── Contributors prepare datasets
       ├── Define dimension mappings
       └── Submit and validate

    3. Data Integration
       ├── Create derived datasets
       ├── Run validation queries
       └── Check data completeness

    4. Publication
       ├── Final quality checks
       ├── Generate outputs
       └── Publish data and documentation

Roles
=====

**Project Coordinators**
   Create and manage projects, coordinate submissions, create derived datasets,
   run queries, and publish results.

   :doc:`Getting started for coordinators </getting-started/for-project-coordinators>`

**Dataset Contributors**
   Prepare datasets, create dimension mappings, and submit to projects.

   :doc:`Getting started for submitters </getting-started/for-dataset-submitters>`

**Data Users**
   Access published data through downloads or queries.

   :doc:`Getting started for data users </getting-started/for-data-users>`

Related Documentation
=====================

**Concepts:**

- :doc:`Projects explained </explanations/components/projects>`
- :doc:`Datasets explained </explanations/components/datasets>`
- :doc:`Derived datasets </explanations/components/derived_datasets>`
- :doc:`Dimension mappings </explanations/components/dimension_mappings>`

**Tutorials:**

- :doc:`Create a project </tutorials/create_project>`
- :doc:`Submit a dataset </tutorials/create_and_submit_dataset>`
- :doc:`Create derived datasets </tutorials/create_derived_dataset>`
- :doc:`Query a project </tutorials/query_project>`

**Reference:**

- :doc:`CLI reference </reference/cli>`
- :doc:`Data models </reference/data_models/project>`

.. toctree::
   :maxdepth: 1
   :hidden:

   current-projects
