BIDS-flux documentation
=======================

BIDS-flux manages neuroimaging data and automates processing with BIDS,
DataLad, GitLab, and MinIO. See :doc:`OVERVIEW` for the platform and its
hardware requirements.

Follow :doc:`STARTUP_REQUIREMENTS` to prepare your host and clone the
deployment sources.

Choose a deployment
-------------------

- :doc:`COMPOSE_DEPLOYMENT` runs the DICOM-to-BIDS workflow on one Docker host.
- :doc:`PUBLIC_HTTPS` adds publicly trusted certificates to the Compose stack on a domain you control.
- :doc:`PUBLIC_IP_HTTPS` covers public HTTPS using an IPv4 address.
- :doc:`PRIVATE_HTTPS` covers private HTTPS using your IT team’s certificates.
- :doc:`VAGRANT_DEPLOYMENT` reproduces the separate data and processing servers on a Linux virtualization host.

After startup, see :doc:`TESTING_DEPLOYMENT` to verify the DICOM-to-BIDS workflow.

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Deployment

   STARTUP_REQUIREMENTS
   COMPOSE_DEPLOYMENT
   PUBLIC_HTTPS
   PUBLIC_IP_HTTPS
   PRIVATE_HTTPS
   TESTING_DEPLOYMENT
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
