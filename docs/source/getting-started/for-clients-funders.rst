.. _getting-started-clients-funders:

########################################
Getting Started: Clients & Funders
########################################

Welcome! This page provides an overview of dsgrid's capabilities, quality
assurance processes, and how to access the data and expertise your team needs.

What is dsgrid?
===============

dsgrid (demand-side grid) is a toolkit that compiles high-resolution, validated
datasets describing future electricity demand. These datasets integrate multiple
data sources---including building stock models, transportation models, and historical
data---into a coherent picture of electricity load across scenarios, geographies,
and time periods.

**Key capabilities:**

- **Multi-source integration**: Combines ResStock, ComStock, transportation, and
  other datasets into unified load profiles

- **High resolution**: Hourly timeseries across thousands of geographic units

- **Scenario coverage**: Explores multiple technology adoption and policy scenarios

- **Rigorous validation**: Ensures data quality, consistency, and traceability

- **Flexible access**: Data available in multiple formats for different use cases

Why Use dsgrid?
===============

**For capacity expansion modeling:**
   dsgrid provides the detailed load profiles needed to properly value distributed
   energy resources and assess grid needs under high electrification scenarios.

**For production cost modeling:**
   Hourly load profiles with proper temporal and spatial resolution enable accurate
   modeling of grid operations and renewable integration.

**For policy analysis:**
   Scenario coverage allows exploration of different technology adoption pathways,
   policy interventions, and their impacts on electricity demand.

**For planning studies:**
   Integration across sectors (buildings, transportation, industry) provides
   comprehensive view of future electricity needs.

Quality Assurance
=================

dsgrid ensures data quality through:

**Validation Framework**
   - Automated checks for data completeness and consistency
   - Dimension mapping verification
   - Unit consistency validation
   - Temporal coverage checks

**Transparent Provenance**
   - Clear documentation of data sources
   - Versioned datasets with change tracking
   - Explicit mapping between data sources and project dimensions

**Peer Review**
   - Project coordinators review all dataset submissions
   - Multi-stage validation before publication
   - Documented quality assurance processes

**Open Methodology**
   - Open-source toolkit enables independent verification
   - Published methodologies for all major datasets
   - Community review and feedback

Published Datasets
==================

Browse available datasets:

:doc:`Published Datasets Catalog </data/published-datasets>`

Access Methods
==============

**For your technical team:**

1. **Direct download**: Pre-computed datasets in common formats (Parquet, CSV)

2. **Query interface**: Custom queries through Python API or CLI

3. **NREL support**: Technical support from dsgrid coordination team

**Getting started:**

- :doc:`Browse datasets </data/published-datasets>` - See what's available
- :doc:`Data user guide </getting-started/for-data-users>` - Technical team starting point
- :doc:`Contact us </contact>` - Connect with coordination team

Current Projects
================

See active and completed dsgrid projects:

:doc:`Current Projects </projects/current-projects>`

Publications & Impact
=====================

dsgrid-derived datasets support:

- Academic research (peer-reviewed publications)
- DOE and utility planning studies
- National and state energy policy analysis
- Technology adoption modeling

:doc:`View publications </publications>`

Technical Resources
===================

Point your technical team to:

**Quick Start:**
   :doc:`Data Users Guide </getting-started/for-data-users>` - Fastest path to data

**Installation:**
   :doc:`Installation Guide </how_tos/installation>` - Set up dsgrid toolkit

**Documentation:**
   - :doc:`Data formats </reference/dataset_formats>`
   - :doc:`Query interface </data/querying-data>`
   - :doc:`API reference </reference/dsgrid_api/index>`

**Support:**
   - :doc:`Contact page </contact>`
   - `GitHub repository <https://github.com/dsgrid/dsgrid>`_

Collaboration Opportunities
============================

**Dataset contribution:**
   If your organization has relevant datasets (building models, load research data,
   transportation models), consider contributing to dsgrid.

   :doc:`Dataset submission guide </getting-started/for-dataset-submitters>`

**Custom projects:**
   The dsgrid team can support custom projects tailored to your specific needs.

   :doc:`Contact us </contact>` to discuss

Frequently Asked Questions
==========================

**What makes dsgrid different from other load databases?**

dsgrid uniquely:

- Integrates multiple building and transportation models
- Provides hourly resolution across all end uses and geographies
- Offers flexible querying and mapping capabilities
- Maintains rigorous data provenance and validation
- Supports custom scenario development

**How often are datasets updated?**

Major datasets (like Standard Scenarios) are updated annually. Regional studies
and custom projects have their own schedules.

**What's the cost?**

dsgrid datasets funded by DOE are freely available. Custom project support may
involve cost recovery.

**How do we cite dsgrid data?**

See :doc:`Citation Guide </citation-attribution>` for specific requirements.

Next Steps
==========

**For project leadership:**

1. Review :doc:`published datasets </data/published-datasets>`
2. Explore :doc:`current projects </projects/current-projects>`
3. :doc:`Contact the team </contact>` to discuss your needs

**For your technical team:**

1. Start with :doc:`Data Users Guide </getting-started/for-data-users>`
2. Install the toolkit: :doc:`Installation </how_tos/installation>`
3. Try a tutorial: :doc:`Query a project </tutorials/query_project>`

**For more information:**

- `NREL dsgrid website <https://www.nrel.gov/analysis/dsgrid.html>`_
- :doc:`Publications </publications>`
- :doc:`Contact us </contact>`
