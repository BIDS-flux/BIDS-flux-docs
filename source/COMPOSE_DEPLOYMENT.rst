Single-host Docker Compose
==========================

Use this deployment to demonstrate DICOM ingestion, DataLad storage, BIDS
conversion, and quality control on one Docker host. It runs GitLab, GitLab
Runner, MinIO, and the DCMTK receiver with the original Python indexer. To
reproduce the separate data and processing servers, see :doc:`VAGRANT_DEPLOYMENT`.

Complete :doc:`STARTUP_REQUIREMENTS` to install Docker and Git and clone the
source repositories.

Start on local HTTP
-------------------

Run the following from the workspace directory with ``COMPOSE_FILE`` unset.

For host-side DataLad downloads, add ``127.0.0.1 bidsflux`` to the hosts file.
Edit ``/etc/hosts`` on Linux and macOS or
``C:\Windows\System32\drivers\etc\hosts`` on Windows as an administrator.
New S3 remotes use this hostname on the configured ``MINIO_API_PORT``.

.. code-block:: console

   cd deployment
   docker compose -f compose.yaml up -d --build
   docker compose ps -a
   docker compose logs -f bootstrap

Once a fresh GitLab instance has initialized, retrieve its initial
``root`` password from the deployment checkout. If you selected a project
with ``-p`` or supplied an ``--env-file`` at startup, pass the same options
to the password command.

.. code-block:: console

   docker compose exec gitlab cat /etc/gitlab/initial_root_password

If you have lost the password and the initial password file has been removed,
reset the password interactively. Use the same Compose files and options as
you used to start GitLab.

.. code-block:: console

   docker compose exec gitlab gitlab-rake "gitlab:password:reset[root]"

On first start, GitLab initializes and bootstrap provisions the shared
``ni-dataops`` group, bot users and tokens, CI/CD variables, and the runners.
Bootstrap seeds the container repository with the ``ci.skip`` push option and
builds the images directly. A skipped GitLab pipeline for this seed push is
expected. In the Container Registry for ``ni-dataops/containers``, check for
the ``main`` and ``latest`` tags on ``datalad``, ``datalad-apptainer``, and
``bids-validator``. The receiver starts after bootstrap exits successfully.
Check ``docker compose logs receiver`` for the listening message.

The default TCP ports bind to IPv4 loopback on the Docker host.

.. list-table::
   :header-rows: 1

   * - Service
     - Default address
   * - GitLab
     - http://localhost:8180
   * - GitLab SSH
     - ``localhost:2221``
   * - MinIO S3 API
     - http://bidsflux:9100
   * - MinIO Console
     - http://localhost:9101
   * - DICOM receiver
     - ``127.0.0.1:2110``, called AE ``BIDSFLUX``

Across the single-host Compose modes, a DICOM sender on the deployment's
Docker network uses ``receiver:2100``. The GitLab container registry is
available to CI jobs on that network at ``gitlab:5050``. See
:doc:`CONFIGURATION` for receiver settings.

The default MinIO credentials are ``bidsflux`` and ``bidsflux-local-demo``.
Set ``MINIO_USER`` and ``MINIO_PASSWORD`` in a private Compose environment file
to choose different credentials.

Use local HTTPS
---------------

From the ``deployment`` directory, use the local HTTPS override. Add
``127.0.0.1 bidsflux`` to your hosts file
with administrator privileges. On Linux and macOS, edit ``/etc/hosts``. On
Windows, open Notepad as administrator and edit
``C:\Windows\System32\drivers\etc\hosts``. Add the override to the base
Compose file. The explicit file arguments work in both shells.

.. code-block:: console

   docker compose -f compose.yaml -f compose.local-https.yaml up -d --build
   docker compose -f compose.yaml -f compose.local-https.yaml cp proxy:/data/caddy/pki/authorities/local/root.crt ./bidsflux-local-ca.crt

Once a fresh GitLab instance has initialized, retrieve its initial
``root`` password. When switching an existing instance to HTTPS, sign in
with its current password.

.. code-block:: console

   docker compose -f compose.yaml -f compose.local-https.yaml exec gitlab cat /etc/gitlab/initial_root_password

The default TCP ports bind to IPv4 loopback on the Docker host.

.. list-table::
   :header-rows: 1

   * - Service
     - Default address
   * - GitLab
     - ``https://bidsflux:8443``
   * - GitLab SSH
     - ``127.0.0.1:2221``
   * - MinIO S3 API
     - ``https://bidsflux:9443``
   * - MinIO Console
     - ``https://bidsflux:9444``
   * - DICOM receiver
     - ``127.0.0.1:2110``, called AE ``BIDSFLUX``

Caddy issues a certificate from its local CA. Import only the exported
public CA into the trust store used by your browser, Git, and git-annex.
Keep the ``local-https-data`` volume so clients can keep using the same CA.
The following checks can use the exported CA file directly.

.. code-block:: bash
   :caption: Linux and macOS

   curl --fail --cacert ./bidsflux-local-ca.crt https://bidsflux:9443/minio/health/live

.. code-block:: powershell
   :caption: Windows PowerShell

   curl.exe --fail --ssl-revoke-best-effort --cacert ./bidsflux-local-ca.crt https://bidsflux:9443/minio/health/live

The Windows command still verifies the certificate and hostname.
The local CA may have no revocation endpoint for Schannel to query.
The receiver, runner, and jobs use the same GitLab HTTPS URL as clients.
Bootstrap shares a CA bundle with the containers for Git and S3 verification.

For a DNS name you control and a publicly trusted certificate, see
:doc:`PUBLIC_HTTPS`.

See :doc:`TESTING_DEPLOYMENT` to send a study and check that a native clone
can retrieve its annexed files.

Stop or switch modes
--------------------

To stop the stack, run ``docker compose down`` with the same Compose files,
private environment file, and project name used for startup. Named volumes
are preserved.

For a change of mode or an upgrade, follow :ref:`compose-migration-checklist`
before retiring the previous endpoints.
