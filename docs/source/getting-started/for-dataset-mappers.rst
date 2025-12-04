.. _getting-started-dataset-mappers:

##################################
Getting Started: Dataset Mappers
##################################

Welcome! This guide helps you understand how to map datasets across different
dimensions, geographies, and time conventions using dsgrid.

What is Dataset Mapping?
========================

Dataset mapping is the process of transforming data from one dimensional representation
to another. This is essential when:

- Combining datasets with different geographic resolutions (e.g., states to counties)
- Aligning time conventions across datasets (e.g., different weather years)
- Reconciling sector or subsector classifications between data sources
- Translating between different building type taxonomies

dsgrid provides a robust framework for defining, validating, and applying these mappings
consistently across large datasets.

What You Can Do
===============

As a dataset mapper, you can:

- **Define dimension mappings** between source and target dimensions
- **Use pre-constructed registries** with common mappings already defined
- **Apply complex transformations** like disaggregation or aggregation
- **Validate mappings** before applying them to ensure consistency
- **Chain multiple mappings** together for multi-step transformations

Key Concepts
============

Dimension Types
---------------

dsgrid supports mappings across all dimension types:

- **Geography**: Counties, states, census regions, utility territories, etc.
- **Time**: Different weather years, time zones, temporal resolutions
- **Sector**: Residential, commercial, industrial, transportation
- **Subsector**: Building types, vehicle types, end-use categories
- **Metric**: Energy, power, emissions, costs
- **Scenario**: Reference cases, policy scenarios, technology pathways
- **Model Year**: Projection years for forward-looking analysis
- **Weather Year**: Historical weather patterns used in simulations

See :doc:`Dimension types </explanations/components/dimensions>` for full details.

Mapping Types
-------------

dsgrid supports two main mapping types:

**Dataset-to-Project Mappings**
   Transform a dataset's dimensions to match a project's base dimensions.
   These are defined when submitting a dataset to a project.

**Base-to-Supplemental Mappings**
   Transform a project's base dimensions to supplemental (alternate) dimensions.
   These are defined when creating a project and used in queries.

See :doc:`Dimension mappings </explanations/components/dimension_mappings>` for details.

Mapping Operations
------------------

Common mapping operations include:

- **One-to-one**: Simple renaming or relabeling
- **Many-to-one (aggregation)**: Combining multiple records into one
- **One-to-many (disaggregation)**: Splitting one record into multiple
- **Filtering**: Excluding certain records from the output

Getting Started
===============

Step 1: Understand the Source and Target
-----------------------------------------

Before creating mappings:

1. **Identify source dimensions**: What dimensions does your dataset use?
2. **Identify target dimensions**: What dimensions does the project require?
3. **Determine the relationship**: Are records one-to-one, many-to-one, or one-to-many?

Step 2: Create Mapping Files
-----------------------------

Dimension mappings are defined in CSV files that specify the relationship between
source and target dimension records.

**Example: Geography mapping (states to regions)**

.. code-block:: text

    from_id,to_id
    CA,Pacific
    OR,Pacific
    WA,Pacific
    NV,Mountain
    AZ,Mountain
    ...

**Example: Disaggregation with fractions**

.. code-block:: text

    from_id,to_id,from_fraction
    Census_Division_9,CA,0.35
    Census_Division_9,OR,0.15
    Census_Division_9,WA,0.20
    Census_Division_9,NV,0.10
    Census_Division_9,AZ,0.20

Step 3: Register Mappings
--------------------------

Mappings are registered with dsgrid as part of dataset submission or project
configuration.

See :doc:`Dimension mappings tutorial </tutorials/map_dataset>` for a complete example.

Common Mapping Scenarios
=========================

Geographic Disaggregation
-------------------------

**Scenario:** Your data is at the state level but the project needs county-level data.

**Approach:**

1. Create a mapping file with state-to-county relationships
2. Include population or other weighting factors as ``from_fraction``
3. dsgrid will distribute the state-level values to counties

**Example:**

.. code-block:: text

    from_id,to_id,from_fraction
    CA,06001,0.023  # Alameda County
    CA,06003,0.001  # Alpine County
    CA,06005,0.012  # Amador County
    ...

Time Zone Alignment
-------------------

**Scenario:** Datasets use different time conventions that need alignment.

**Approach:**

1. Define time mappings that account for timezone differences
2. Handle daylight saving time transitions
3. dsgrid applies temporal shifts during queries

Sector Harmonization
--------------------

**Scenario:** One dataset uses EIA building types, another uses NREL building types.

**Approach:**

1. Create a crosswalk mapping between the two taxonomies
2. Use many-to-one or one-to-many as appropriate
3. Document any assumptions about partial matches

Best Practices
==============

**Document your mappings:**
   Explain the rationale for mapping decisions, especially for disaggregation fractions.

**Validate early:**
   Test mappings on a small subset before applying to full datasets.

**Use existing mappings:**
   Check if the project already has relevant mappings defined.

**Consider edge cases:**
   Handle missing or unknown records explicitly rather than ignoring them.

**Preserve traceability:**
   Keep records of source data so mapped results can be traced back.

Tutorials and How-Tos
=====================

- :doc:`Map a dataset to project dimensions </tutorials/map_dataset>`
- :doc:`Create dimension mappings </how_tos/create_project_base_dimensions>`
- :doc:`Understanding dimension mappings </explanations/components/dimension_mappings>`

Technical Reference
===================

- :doc:`Dimension types </explanations/components/dimensions>`
- :doc:`Data formats </reference/dataset_formats>`
- :doc:`CLI reference </reference/cli>`

Getting Help
============

**Questions about mappings:**

- :doc:`Contact the dsgrid team </contact>`
- `GitHub Discussions <https://github.com/dsgrid/dsgrid/discussions>`_

**Related documentation:**

- :doc:`Dimension mappings explained </explanations/components/dimension_mappings>`
- :doc:`Project structure </explanations/components/projects>`

Next Steps
==========

Ready to create mappings?

1. Review :doc:`dimension mappings concepts </explanations/components/dimension_mappings>`
2. Try the :doc:`mapping tutorial </tutorials/map_dataset>`
3. Check existing project mappings as examples

**Other roles:**

- :doc:`Submit datasets </getting-started/for-dataset-submitters>` - Contribute data
- :doc:`Query data </getting-started/for-data-users>` - Access existing datasets
- :doc:`Coordinate projects </getting-started/for-project-coordinators>` - Lead a project
