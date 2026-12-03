Single-host Docker Compose
==========================

Use this deployment to demonstrate DICOM ingestion, DataLad storage, BIDS
conversion, and quality control on one Docker host. It runs GitLab, GitLab
Runner, MinIO, and the DCMTK receiver with the original Python indexer. To
reproduce the separate data and processing servers, see :doc:`VAGRANT_DEPLOYMENT`.

Startup requirements
--------------------

Install Git for your operating system. Use a Docker installation that runs
Linux containers and permits privileged containers for the GitLab runner's job
engine. `Official Git installation guide <https://git-scm.com/install/>`_

- **Windows.** Install and start Docker Desktop in Linux container mode.
  `Docker Desktop for Windows <https://docs.docker.com/desktop/setup/install/windows-install/>`_
- **macOS.** Install and start Docker Desktop. Compose is included.
  `Docker Desktop for Mac <https://docs.docker.com/desktop/setup/install/mac-install/>`_
- **Linux.** Install Docker Engine and the Compose plugin for your distribution.
  `Docker Engine <https://docs.docker.com/engine/install/>`_ and
  `the Docker Compose plugin <https://docs.docker.com/compose/install/linux/>`_

Allow enough memory and disk space for GitLab, the image builds, and the
pipeline jobs. You need permission to clone the three GitLab repositories.
The initial build and pipeline jobs also need network access to their image
registries and data sources.

Confirm that Git and Compose are available and that the Docker engine reports
``linux``. These commands work in a Linux or macOS shell and in Windows
PowerShell.

.. code-block:: console

   git --version
   docker compose version
   docker info --format '{{.OSType}}'

Clone the deployment and its source repositories
------------------------------------------------

Create or open a workspace directory. Run the three clones from that same
directory in a Linux or macOS shell or Windows PowerShell. Each clone checks
out the repository's default branch, ``main``.

.. code-block:: console

   git clone https://gitlab.unf-montreal.ca/bids-flux/local-stack.git deployment
   git clone https://gitlab.unf-montreal.ca/bids-flux/containers.git
   git clone https://gitlab.unf-montreal.ca/bids-flux/ci-pipelines.git

Keep the checkouts as sibling directories so Compose can find the sources.

.. code-block:: text

   bidsflux-workspace/
       deployment/
       containers/
       ci-pipelines/

The ``containers`` checkout provides the DICOM receiver and the Dockerfiles
for the CI images. The ``ci-pipelines`` checkout provides the GitLab CI
templates. Bootstrap imports the source repositories from local ``main``.
The pipelines fetch the separate ``bids-containers`` dataset when they need it.

Start on local HTTP
-------------------

With ``COMPOSE_FILE`` unset, run the following from the workspace directory.
Use the same Compose project name and parent directory layout throughout.

For host-side DataLad downloads, add ``127.0.0.1 bidsflux`` to the hosts file.
Edit ``/etc/hosts`` on Linux and macOS or
``C:\Windows\System32\drivers\etc\hosts`` on Windows as an administrator.
New S3 remotes use this hostname on the configured ``MINIO_API_PORT``.

.. code-block:: console

   cd deployment
   docker compose up -d --build
   docker compose ps -a
   docker compose logs -f bootstrap

On first start, GitLab initializes and bootstrap provisions the shared
``ni-dataops`` group, bot users and tokens, CI/CD variables, and the runners.
Bootstrap seeds the container repository with the ``ci.skip`` push option and
builds the images directly. A skipped GitLab pipeline for this seed push is
expected. In the Container Registry for ``ni-dataops/containers``, check for
the ``main`` and ``latest`` tags on ``datalad``, ``datalad-apptainer``, and
``bids-validator``. The receiver starts after bootstrap exits successfully.
Check ``docker compose logs receiver`` for the listening message.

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

GitLab creates the initial ``root`` password. If the initial password file
has expired, use the second command to reset the password interactively.

.. code-block:: console

   docker compose exec gitlab cat /etc/gitlab/initial_root_password
   docker compose exec gitlab gitlab-rake "gitlab:password:reset[root]"

The default MinIO credentials are ``bidsflux`` and ``bidsflux-local-demo``.
Set ``MINIO_USER`` and ``MINIO_PASSWORD`` in a private Compose environment file
to choose different credentials.

Use local HTTPS
---------------

Use Compose v2.24.4 or later. Add ``127.0.0.1 bidsflux`` to your hosts file
with administrator privileges. On Linux and macOS, edit ``/etc/hosts``. On
Windows, open Notepad as administrator and edit
``C:\Windows\System32\drivers\etc\hosts``. Add the override to the base
Compose file. The explicit file arguments work in both shells.

.. code-block:: console

   docker compose -f compose.yaml -f compose.local-https.yaml up -d --build
   docker compose -f compose.yaml -f compose.local-https.yaml cp proxy:/data/caddy/pki/authorities/local/root.crt ./bidsflux-local-ca.crt

Open GitLab at ``https://bidsflux:8443``, the MinIO S3 API at
``https://bidsflux:9443``, and the MinIO Console at ``https://bidsflux:9444``.
Caddy issues a certificate from its local CA. Import only the exported
public CA into the browser or user trust store on clients that use this
stack. You can verify the certificate without importing it system-wide.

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

Run ``docker compose down`` with the same Compose files, private environment
file, and project name used for startup. This preserves named volumes.
Before changing modes on an existing install, stop it with those arguments,
then start the desired mode using the same project name. Reserve
``down --volumes`` for a deliberate reset of the GitLab, MinIO, and receiver
state.

When upgrading an existing installation, the deployed ``ci-pipelines/main``
must accept a fast-forward from the local source checkout.
