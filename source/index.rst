BIDS-flux documentation
=======================

BIDS-flux manages neuroimaging data and automates processing with BIDS,
DataLad, GitLab, and MinIO. See :doc:`OVERVIEW` for the platform and its
hardware requirements.

Reference
---------

- :doc:`OVERVIEW` describes the platform and deployment layouts.
- :doc:`CONFIGURATION` explains receiver settings, CI endpoints, and access.
- :doc:`USAGE` describes ingestion, conversion, review, and dataset releases.
- :doc:`GLOSSARY` defines the terms used in the guides.
- :doc:`RELEASES` explains how to identify deployment revisions and study releases.
- :doc:`AUTHORS` and :doc:`ACKNOWLEDGMENT` record the team and documentation credit.

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Reference

   OVERVIEW
   CONFIGURATION
   USAGE
   GLOSSARY
   RELEASES
   AUTHORS
   ACKNOWLEDGMENT

Deployment
----------

- :doc:`STARTUP_REQUIREMENTS` covers software installation and repository checkout.
- :doc:`COMPOSE_DEPLOYMENT` runs the DICOM-to-BIDS workflow on one Docker host.
- :doc:`PUBLIC_HTTPS` adds publicly trusted certificates to the Compose stack on a domain you control.
- :doc:`PUBLIC_IP_HTTPS` covers public HTTPS using an IPv4 address.
- :doc:`PRIVATE_HTTPS` covers private HTTPS using your IT team’s certificates.
- :doc:`VAGRANT_DEPLOYMENT` reproduces the separate data and processing servers on a Linux virtualization host.
- :doc:`INSTALLATION` records the legacy manual Swarm deployment.
- :doc:`TESTING_DEPLOYMENT` verifies DICOM ingestion, pipelines, and downloads after startup.

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Deployment

   STARTUP_REQUIREMENTS
   COMPOSE_DEPLOYMENT
   PUBLIC_HTTPS
   PUBLIC_IP_HTTPS
   PRIVATE_HTTPS
   VAGRANT_DEPLOYMENT
   INSTALLATION
   TESTING_DEPLOYMENT
