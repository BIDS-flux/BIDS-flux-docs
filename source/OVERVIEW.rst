BIDS-flux platform overview
===========================

.. image:: img/Overview.png

BIDS-flux supports neuroimaging data acquisition, storage, and processing.
It uses DataLad to version datasets, GitLab to orchestrate workflows, and
MinIO for annexed file content.

Deployment guides
-----------------

Start with :doc:`STARTUP_REQUIREMENTS` to prepare a host and choose a
deployment. Follow :doc:`COMPOSE_DEPLOYMENT` for one Docker host or
:doc:`VAGRANT_DEPLOYMENT` to reproduce the separate Calgary data and
processing servers. After startup, use :doc:`TESTING_DEPLOYMENT` to verify
the workflow and :doc:`CONFIGURATION` for the Compose settings.

About
-----

In the age of data-driven research, managing large-scale, high-quality datasets is essential but remains complex and resource-intensive. Scientific data collection, curation, and sharing often follow sequential phases, limiting real-time observability and operational improvements. Adhering to FAIR principles (Findability, Accessibility, Interoperability, and Reusability) is crucial, alongside ethical and security considerations, especially for human research data.

The single-host Compose stack accepts DICOM studies, converts them to BIDS
with HeuDiConv, and runs configured validation and quality-control jobs.
Site deployments can also integrate sources such as REDCap and Biopac,
run additional BIDS Apps, or participate in federated data sharing.

Leveraging Git decentralization and federated dataset management, our platform allows multiple sites to contribute data independently while ensuring robust version control and long-term archival (e.g., DataVerse). Given the vulnerabilities of centralized digital infrastructures, this distributed approach enhances research resilience.

Beyond automation, our goal is to make data access and analysis intuitive for researchers. We plan to integrate BinderHub-powered environments to support interactive exploration and executable, reproducible preprints (e.g., NeuroLibre), ensuring full provenance tracking from data collection to publication.

While initially designed for neuroimaging, this modular infrastructure can be adapted to other scientific domains, provided compatible data standards and reproducible tools.

Principles
----------

The **BIDS-flux** infrastructure is built around **FAIR principles** to ensure that research data is well-organized, shareable, and reproducible.

Findable
^^^^^^^^

- Converted datasets use the **BIDS standard** for consistent metadata and organization.
- Dataset identifiers and published DOIs help readers reference the relevant data and versions.
- Comprehensive metadata indexing enables efficient search and retrieval within repositories.

Accessible
^^^^^^^^^^

- GitLab hosts DataLad repository history and links between datasets.
- MinIO stores annexed content such as DICOM archives and NIfTI files.
- Researchers use the appropriate GitLab and S3 permissions to retrieve datasets and their content.

Interoperable
^^^^^^^^^^^^^

- Data follows the **BIDS standard**, ensuring compatibility with a wide range of neuroimaging and scientific tools.
- Standardized formats (e.g., **NIfTI for MRI, JSON for metadata**) enable seamless integration with automated workflows.
- **DataLad and git-annex** support datasets across different storage systems and computing environments.

Reusable
^^^^^^^^

- **DataLad** records dataset revisions and provenance for tracked processing runs.
- Containerized processing workflows (**BIDS Apps**) support reproducibility across computing environments.

Resulting Standardized Data Structure
-------------------------------------

A study links archived DICOM source data, converted BIDS data, and configured
derivative datasets in GitLab. The :doc:`USAGE` reference describes the
single-host study layout and conversion workflow. The
`NKI-RS dataset <https://gitlab.unf-montreal.ca/Milham/NKI-RS>`_ is an example
of a site dataset.

.. image:: img/bids_structure_example.png

Sites collecting data for the same project can use this structure and integrate their DataLad datasets into a central repository. The `federated NKI-RS dataset <https://git.cpipstudy.org/NKI-RS>`_ shows how sites can support discovery, analysis, and collaboration while retaining control over data access.

.. image:: img/federated_bids_structure_example.png

.. _hardware-requirements:

Hardware Requirements
---------------------

The single-host deployment runs GitLab, MinIO, DICOM reception, and pipeline
jobs on one Docker host. Allocate memory and storage for GitLab, image builds,
and the planned workloads. See :doc:`STARTUP_REQUIREMENTS`.

Larger installations can split ingestion and storage from processing across
two servers or VMs. The :doc:`VAGRANT_DEPLOYMENT` guide lists the allocations
for its two-VM demo. Multi-site projects can add a centralized repository
for controlled sharing of eligible data and derivatives.

Example deployment for C-PIP
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The `Canadian Paediatric Imaging Platform (C-PIP) <https://cpip.org/>`_ is a three-year longitudinal study involving approximately 750 participants. Each participant undergoes annual MRI scans and neuropsychological assessments. The team manages the data and derivatives according to the Brain Imaging Data Structure (BIDS) standard.

The following hardware figures describe the C-PIP site example.

**Compute resources per local server**:
 - CPUs: Intel® Xeon® Gold processors, totaling 32 cores per server (approximately 128 vCPUs available for virtualization).
 - RAM: 12 × 16 GB RAM modules, totaling 192 GB per server (384 GB across both servers).

**Storage resources per local server**:
 - 12 × 16TB NL-SAS HDDs (primary data storage).
 - 2 × 480 GB M.2 SSDs in RAID 1 (OS and VM boot).

**Centralized data repository**:
 - Provides centralized data pooling from all sites, BIDS-standard data storage, derivative management, comprehensive backup, and archival capabilities. The following resources were estimated for the duration of the project.

.. image:: img/green-server-resources.png
   :width: 600px

This modular approach allows flexibility and scalability to efficiently handle large-scale imaging and associated data management tasks.

Software Stack
--------------

The single-host stack runs Linux containers on Docker. See
:doc:`STARTUP_REQUIREMENTS` for the host installation options.

Local software
^^^^^^^^^^^^^^

Each site runs its own local services.

- **Docker** - Containerization and reproducibility https://docs.docker.com/
- **Git** - Version control for code and data https://git-scm.com/doc
- **DCMTK storescp** and the Python indexer - DICOM ingestion in the Compose stack
- **Mercure** - DICOM routing and curation in legacy site deployments
- **DataLad** and **git-annex** - Dataset history, links, and file management
- **GitLab** and **GitLab Runner** - Repository hosting and CI jobs
- **MinIO** - S3-compatible storage for annexed content
- **Caddy** - HTTPS and reverse proxying in the Compose stack
- **HeuDiConv** - DICOM-to-BIDS conversion
- **BIDS Validator**, **Skullduggery**, and **MRIQC** - Validation, defacing, and quality control
- **NiPreps** - Neuroimaging preprocessing tools https://www.nipreps.org/
- **BIDS Apps** - Containerized processing workflows

Centralized services
^^^^^^^^^^^^^^^^^^^^

Multi-site deployments can use additional services for federation, controlled
sharing, analysis, or archival. The C-PIP design includes the following tools.

- **Docker** - Containerization and reproducibility https://docs.docker.com/
- **Git** - Version control for code and data https://git-scm.com/doc
- **Gitea** - Workflow orchestration and version control https://docs.gitea.com/
- **MinIO** - Object storage for raw and processed data https://min.io/docs/minio/linux/index.html
- **DataCat** - Data pooling, sharing and querying platform https://datacat.readthedocs.io/en/latest/
- **DataVerse** - Long-term archival and publication
- **BinderHub** - Interactive exploration and analysis https://binderhub.readthedocs.io/en/latest/
- **JupyterHub** - Multi-user Jupyter notebook server https://jupyterhub.readthedocs.io/en/stable/
- **Keycloak** - Authentication and authorization https://www.keycloak.org/docs/latest/server_admin/index.html
- **Traefik** - Reverse proxy and load balancer https://doc.traefik.io/traefik/

For assistance, open an issue in the `BIDS-flux documentation repository <https://github.com/BIDS-flux/BIDS-flux-docs/issues>`_.

.. image:: img/logo_chusj.jpeg
  :width: 200px
.. image:: img/logo_uoc.jpeg
  :width: 200px
.. image:: img/logo_sickkids.jpeg
  :width: 200px
