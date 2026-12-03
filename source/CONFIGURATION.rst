Configuration reference
=======================

After completing :doc:`STARTUP_REQUIREMENTS`, use the environment and
Compose options in your deployment guide. This reference describes settings
for the single-host stack. The :doc:`VAGRANT_DEPLOYMENT` guide describes the
separate configuration for the pinned Swarm demo.

Receiver and site settings
--------------------------

Configure the scanner's DICOM destination with the Docker host's reachable
address, the published port, and the receiver's called AE title. Consult
the scanner vendor or field engineer for the scanner-specific configuration
and use a test study to verify delivery.
`DCMTK storescp reference <https://support.dcmtk.org/docs/storescp.html>`_

.. list-table::
   :header-rows: 1

   * - Setting
     - Compose default
     - Purpose
   * - ``DICOM_BIND``
     - ``127.0.0.1``
     - Host interface for DICOM. Use the host's LAN address for a trusted remote sender.
   * - ``DICOM_PORT``
     - ``2110``
     - Published DICOM port. Containers on the Compose network use ``receiver:2100``.
   * - ``DICOM_AET``
     - ``BIDSFLUX``
     - Called AE title to configure on the sender.
   * - ``DICOM_IDLE_SECONDS``
     - ``15``
     - Time without DICOM traffic for a study before the receiver queues it.
   * - ``DICOM_FALLBACK_REFERRER``
     - ``unassigned-referrer``
     - GitLab group name when the referring physician field is empty.
   * - ``SITE_UID``
     - ``local``
     - Site identifier. The indexer sets the study's ``SITE_ID`` and registers ``sourcedata/dicoms_<SITE_UID>`` in the BIDS dataset.
   * - ``ONLY_ARCHIVES``
     - ``true``
     - Archive-only indexing. Set to ``false`` to index individual DICOM files as well.

Set these options in the private Compose environment file or the invoking
shell before starting the receiver. Keep the existing site identifier when
upgrading or switching endpoint modes. Use :doc:`TESTING_DEPLOYMENT` to verify
delivery before using scanner data.

GitLab and object storage endpoints
-----------------------------------

Use the configured GitLab HTTP or HTTPS clone URL and the S3 API endpoint
from your deployment guide. The registry used to pull CI images is internal
to the Compose stack.

Bootstrap initializes shared CI variables for the runner's endpoint. In local
HTTP mode, jobs use ``http://gitlab``. In the HTTPS modes, jobs use the
configured GitLab HTTPS address.

- ``GITLAB_URL`` is the full URL used by jobs, including any nondefault port.
- ``GITLAB_HOST`` is the hostname used for GLab hostname selection.
- ``GITLAB_API_HOST`` includes the port when the API uses a nondefault port.
- ``GITLAB_REGISTRY`` is ``gitlab:5050``. ``GITLAB_REGISTRY_PATH`` points to
  the shared container project in that registry.

For local HTTP, the host uses ``http://localhost:8180`` for GitLab and
``http://bidsflux:9100`` for the :term:`S3 endpoint` by default.
:doc:`COMPOSE_DEPLOYMENT` explains how to resolve ``bidsflux`` and includes
the local HTTPS option. See :doc:`PUBLIC_HTTPS`, :doc:`PUBLIC_IP_HTTPS`, or
:doc:`PRIVATE_HTTPS` for the names, ports, and certificate trust requirements
in those modes.

The receiver uses the configured S3 endpoint for new DICOM archives and
sets ``S3_SERVER``, ``S3_PORT``, and ``S3_PROTOCOL`` when provisioning a new
Compose study. Existing git-annex special remotes keep their recorded
endpoints. Before changing modes or credentials, follow
:ref:`compose-migration-checklist`.

Use ``MINIO_USER`` and ``MINIO_PASSWORD`` to set the deployment's storage
credentials. Bootstrap supplies them to the jobs through protected storage
variables. Keep the environment file private and use appropriately scoped
credentials for clients that download data.

Network and account access
--------------------------

The local Compose defaults bind the published ports to loopback. For a
networked deployment, follow the ports, firewall rules, and certificate
requirements in its guide. Limit DICOM access to trusted sending devices.

The Compose stack uses GitLab's built-in authentication and disables public
signup. Administrators create user accounts and grant group or project
membership. GitLab permissions govern repository access. MinIO credentials
and policies govern annexed file access.
`GitLab roles and permissions <https://docs.gitlab.com/user/permissions/>`_

Sites with an existing identity provider can configure GitLab authentication
for their deployment. Some C-PIP sites have used OpenID Connect.
`GitLab authentication documentation <https://docs.gitlab.com/administration/auth/>`_
