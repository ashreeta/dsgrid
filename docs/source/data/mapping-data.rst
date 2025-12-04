.. _mapping-data:

############
Mapping Data
############

This guide explains how dimension mappings work in dsgrid and how to use them
to transform data across different dimensional representations.

Overview
========

Dimension mappings are the mechanism dsgrid uses to reconcile differences between
datasets. Because different data sources often use different:

- Geographic boundaries (census divisions vs. counties vs. utility territories)
- Sector classifications (EIA vs. NREL building types)
- Time conventions (different weather years, time zones)

dsgrid provides explicit, validated mappings to transform data consistently.

Why Mappings Matter
===================

Consider combining two datasets:

- **Dataset A**: Residential load by census division, annual
- **Dataset B**: Commercial load by county, hourly

To combine these, we need mappings to:

1. Disaggregate census divisions to counties
2. Disaggregate annual data to hourly (if needed)

dsgrid makes these mappings explicit, documented, and programmatically validated.

Types of Mappings
=================

Dataset-to-Project Mappings
---------------------------

Transform a dataset's dimensions to match a project's base dimensions:

.. code-block:: text

    Dataset Dimension  →  Project Base Dimension
    ─────────────────────────────────────────────
    Census Division 9  →  CA, OR, WA, NV, AZ (with weights)
    "Single Family"    →  "single_family_detached"
    2018 Weather Year  →  2018 (pass-through)

These mappings are defined when submitting a dataset to a project.

Base-to-Supplemental Mappings
-----------------------------

Transform a project's base dimensions to supplemental (alternate) dimensions:

.. code-block:: text

    Base Dimension  →  Supplemental Dimension
    ──────────────────────────────────────────
    County FIPS     →  State abbreviation
    Hourly          →  Monthly
    Building type   →  Sector only

These mappings are defined when creating a project and used in queries.

Mapping Operations
==================

One-to-One
----------

Simple relabeling or renaming:

.. code-block:: text

    from_id     to_id
    ───────────────────
    res         residential
    com         commercial
    Calif       CA

Many-to-One (Aggregation)
-------------------------

Combine multiple records into one:

.. code-block:: text

    from_id     to_id
    ───────────────────
    06001       CA      # Alameda County → California
    06003       CA      # Alpine County → California
    06005       CA      # Amador County → California

One-to-Many (Disaggregation)
----------------------------

Split one record into multiple, with weighting:

.. code-block:: text

    from_id          to_id    from_fraction
    ──────────────────────────────────────────
    Census_Div_9     CA       0.50
    Census_Div_9     OR       0.20
    Census_Div_9     WA       0.25
    Census_Div_9     AZ       0.03
    Census_Div_9     NV       0.02

The ``from_fraction`` column specifies how to distribute values.

Creating Mapping Files
======================

Mapping files are CSV files with specific columns:

**Simple mapping (one-to-one or many-to-one):**

.. code-block:: text

    from_id,to_id
    res,residential
    com,commercial
    ind,industrial

**Weighted mapping (one-to-many):**

.. code-block:: text

    from_id,to_id,from_fraction
    Census_Div_9,CA,0.50
    Census_Div_9,OR,0.20
    Census_Div_9,WA,0.30

**Bidirectional mapping:**

.. code-block:: text

    from_id,to_id,from_fraction,to_fraction
    A,X,0.5,0.4
    A,Y,0.5,0.6
    B,X,0.3,0.6
    B,Y,0.7,0.4

Mapping Validation
==================

dsgrid validates mappings to ensure:

- **Completeness**: All source records have mappings
- **Consistency**: Fractions sum to 1.0 for disaggregation
- **Validity**: Target records exist in target dimension
- **No orphans**: No unmapped records in source or target

Validation happens during:

- Mapping registration
- Dataset submission
- Query execution

Common Mapping Scenarios
========================

Geographic Disaggregation
-------------------------

Distribute regional data to finer geography using population or other weights:

.. code-block:: text

    # Region to state mapping with population weights
    from_id,to_id,from_fraction
    Northeast,CT,0.10
    Northeast,MA,0.19
    Northeast,ME,0.04
    Northeast,NH,0.04
    Northeast,NJ,0.26
    Northeast,NY,0.26
    Northeast,PA,0.08
    Northeast,RI,0.03
    Northeast,VT,0.02

Time Resolution Changes
-----------------------

Map between different temporal resolutions:

.. code-block:: text

    # Annual to monthly (equal distribution)
    from_id,to_id,from_fraction
    2030,2030-01,0.0833
    2030,2030-02,0.0833
    2030,2030-03,0.0833
    ...

Sector Harmonization
--------------------

Map between different sector taxonomies:

.. code-block:: text

    # EIA to dsgrid sectors
    from_id,to_id
    Residential,residential
    Commercial,commercial
    Industrial,industrial
    Transportation,transportation
    Other,other

Best Practices
==============

**Document your mappings:**
   Include comments explaining the rationale for mapping decisions.

**Use appropriate weights:**
   For disaggregation, use relevant metrics (population, floor area, etc.).

**Validate before use:**
   Test mappings with sample data to verify expected behavior.

**Consider reversibility:**
   Think about whether mappings can be reversed if needed.

**Handle edge cases:**
   Explicitly map all records, including "other" or "unknown" categories.

Related Documentation
=====================

- :doc:`Dimension mappings concept </explanations/components/dimension_mappings>`
- :doc:`Map a dataset tutorial </tutorials/map_dataset>`
- :doc:`Getting started for mappers </getting-started/for-dataset-mappers>`
- :doc:`Dimensions </explanations/components/dimensions>`
