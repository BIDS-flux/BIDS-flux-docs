Single-host Docker Compose
==========================

Use this deployment to demonstrate DICOM ingestion, DataLad storage, BIDS
conversion, and quality control on one Docker host. It runs GitLab, GitLab
Runner, MinIO, and the DCMTK receiver with the original Python indexer. To
reproduce the separate data and processing servers, see :doc:`VAGRANT_DEPLOYMENT`.

Get the deployment and source repositories
------------------------------------------

Install Git and Docker Compose v2 with a Linux container engine that supports
privileged containers. On macOS and Windows, use Docker Desktop in Linux
container mode. A first start builds images and downloads their dependencies.
Give Docker enough memory and disk space for GitLab and the pipeline jobs.

From a workspace directory, run these commands in a Linux or macOS shell or
Windows PowerShell. You need access to the GitLab repositories.

.. code-block:: console

   git clone --branch dev https://gitlab.unf-montreal.ca/bids-flux/local-stack.git deployment
   git clone --branch main https://gitlab.unf-montreal.ca/bids-flux/containers.git
   git clone --branch main https://gitlab.unf-montreal.ca/bids-flux/ci-pipelines.git
   cd deployment

The Compose stack uses the two neighboring repositories. Bootstrap imports
their committed local ``main`` branches into GitLab. Commit changes to those
branches before starting the stack. Updates to an existing GitLab
``ci-pipelines/main`` must be a fast-forward.

Start on local HTTP
-------------------

With ``COMPOSE_FILE`` unset, run the following from the deployment checkout.
Use the same Compose project name and parent directory layout throughout.

.. code-block:: console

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
     - http://localhost:9100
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

For a DNS name you control and a publicly trusted certificate, see
:doc:`PUBLIC_HTTPS`.

Send a DICOM test study
-----------------------

From the deployment checkout, build the standalone sender. It downloads one
MRI series from the HeuDiConv tutorial dataset and sets the referring physician
to ``BIDSFlux`` and the study description to ``TEST``. After the receiver
starts, send the complete series. These commands work in both shells.

.. code-block:: console

   docker build -t dicom-sender ./test/dicom-sender
   docker run --rm --network bidsflux_default dicom-sender -aet BIDSFlux -aec BIDSFLUX receiver 2100

Use ``<project-name>_default`` if you started the stack with a different
Compose project name. Use your configured ``DICOM_AET`` for ``-aec`` if
you changed it.

To send your own test folder, mount it read-only and scan its subdirectories.

.. code-block:: bash
   :caption: Linux and macOS

   dicoms="$(cd '/path/to/dicoms' && pwd)"
   docker compose run --rm --no-deps --volume "${dicoms}:/dicoms:ro" --entrypoint storescu receiver --call BIDSFLUX --scan-directories --recurse receiver 2100 /dicoms

.. code-block:: powershell
   :caption: Windows PowerShell

   $dicoms = (Resolve-Path -LiteralPath 'C:\path\to\dicoms').Path
   docker compose run --rm --no-deps --volume "${dicoms}:/dicoms:ro" --entrypoint storescu receiver --call BIDSFLUX --scan-directories --recurse receiver 2100 /dicoms

Add the same Compose file arguments used to start the stack before
``run`` when using an HTTPS override.

To send the bundled series from another machine on a trusted network, set
``DICOM_BIND`` to the deployment server's LAN IP in the Compose environment
file and run ``docker compose up -d receiver`` on the deployment server
with the same Compose file arguments used at startup. Allow its published
DICOM port from the sending machine. Build the sender on that machine and
use the server's LAN IP or reachable hostname, published port, and called AE.

.. code-block:: console

   docker run --rm dicom-sender -aet BIDSFlux -aec BIDSFLUX 192.168.1.50 2110

Check the study and pipelines
-----------------------------

By default, the receiver queues a study after 15 seconds of inactivity.
Follow ``docker compose logs -f receiver`` and look for the study hierarchy
in GitLab. The indexer uses the referring physician and study description
for the group and subgroup, and the Study Instance UID to identify the
session. The BIDS dataset registers source data at
``sourcedata/dicoms_<SITE_UID>``. The site defaults to ``local`` and the
receiver archives the DICOMs by default.

Check the BIDS project's conversion pipeline and merge request. The
merge-request pipeline runs Skullduggery in the anonymization stage and
triggers the study's ``qc/mriqc`` pipeline in the QA stage when the study is
configured for it. Use a complete MRI series to test MRIQC. Follow the
artifact links in GitLab to inspect each report.

Stop or switch modes
--------------------

Run ``docker compose down`` with the same Compose files, private environment
file, and project name used for startup. This preserves named volumes.
Before changing modes on an existing install, stop it with those arguments,
then start the desired mode using the same project name. Reserve
``down --volumes`` for a deliberate reset of the GitLab, MinIO, and receiver
state.
