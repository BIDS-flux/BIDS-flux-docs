BIDS-flux documentation
=======================

BIDS-flux manages neuroimaging data and automates processing with BIDS,
DataLad, GitLab, and MinIO. See :doc:`OVERVIEW` for the platform and its
hardware requirements.

Choose a deployment
-------------------

- :doc:`COMPOSE_DEPLOYMENT` runs the DICOM-to-BIDS workflow on one Docker host.
- :doc:`PUBLIC_HTTPS` adds publicly trusted certificates to the Compose stack on a domain you control.
- :doc:`PRIVATE_HTTPS` covers private HTTPS using your IT team’s certificates.
- :doc:`VAGRANT_DEPLOYMENT` reproduces the separate data and processing servers on a Linux virtualization host.

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Deployment

   COMPOSE_DEPLOYMENT
   PUBLIC_HTTPS
   PRIVATE_HTTPS
   VAGRANT_DEPLOYMENT
   INSTALLATION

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
