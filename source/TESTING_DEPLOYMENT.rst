Testing the deployment
======================

Use this guide after starting any single-host Compose deployment. Test with
synthetic or public tutorial data and use the same Compose files, environment
file, and project name you used at startup.

Check the service endpoints
---------------------------

Run ``docker compose ps -a`` with your startup arguments. Confirm that
bootstrap exited successfully, the runner is active, and the receiver logs
show DCMTK listening. In a browser, use the GitLab and MinIO Console URLs
listed in your deployment guide. Check the matching S3 API endpoint at
``/minio/health/live`` with ``curl --fail`` on Linux or macOS or
``curl.exe --fail`` on Windows. For local HTTPS or IT-issued certificates,
install the deployment's public root CA on the client before testing Git
and DataLad. Keep certificate verification enabled.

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

Clone and download data
-----------------------

Use a fresh working directory on the Docker host for the local modes, or an
authorized client on the relevant network for a networked mode. Install Git,
git-annex, and DataLad. Sign in with a GitLab account that can read all the
study's projects and use S3 credentials authorized to read the buckets.

Copy the HTTP or HTTPS clone URL from GitLab for the study dataset. Run the
following commands in a Linux or macOS shell or Windows PowerShell. Replace
the example URL with the one you copied.

.. code-block:: console

   datalad clone https://gitlab.example.org/BIDSFlux/TEST/TEST.git study-check
   cd study-check
   datalad get -n -r .
   git submodule status --recursive

This checks Git access and relative repository links. If the current study
branch has no converted data yet, clone the BIDS project separately and check
out the conversion branch shown in GitLab.

Enter the complete S3 credential when prompted. If you use the deployment
account for a test, copy the entire ``MINIO_PASSWORD`` value from the private
Compose environment file.

.. code-block:: bash
   :caption: Bash or zsh on Linux and macOS

   unset AWS_SESSION_TOKEN AWS_SECURITY_TOKEN
   printf 'MinIO access key ID: '
   read -r AWS_ACCESS_KEY_ID
   printf 'MinIO secret access key: '
   read -rs AWS_SECRET_ACCESS_KEY
   printf '\n'
   export AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY

.. code-block:: powershell
   :caption: Windows PowerShell

   Remove-Item Env:AWS_SESSION_TOKEN, Env:AWS_SECURITY_TOKEN -ErrorAction SilentlyContinue
   $env:AWS_ACCESS_KEY_ID = Read-Host 'MinIO access key ID'
   $secret = Read-Host 'MinIO secret access key' -AsSecureString
   $env:AWS_SECRET_ACCESS_KEY = [Net.NetworkCredential]::new('', $secret).Password
   Remove-Variable secret

Run ``git annex whereis`` for a file in each dataset to identify its storage
remote. From the BIDS dataset, retrieve an annexed converted file. From the
individual DICOM session dataset under ``sourcedata/dicoms_<SITE_UID>``, retrieve
an annexed ``.7z`` file. These commands work in both shells. Substitute the
actual tracked file paths.

.. code-block:: console

   git annex whereis sub-219/anat/sub-219_T1w.nii.gz
   datalad get -- sub-219/anat/sub-219_T1w.nii.gz
   git ls-files -- '*.7z'
   datalad get -- path/to/study.7z

If git-annex blocks the S3 endpoint's loopback or private address, allow only
that trusted IP in each affected clone. For local modes, run
``git config --local --add annex.security.allowed-ip-addresses 127.0.0.1``
from the dataset that contains the file. Use the exact private server IP
for IT-issued HTTPS when required.

If MinIO responds with ``SignatureDoesNotMatch``, verify the matching access
key and full secret. This response means the request reached MinIO. A DNS
or certificate error needs a hostname or trust check first. If the clone
still points to ``minio:9000``, inspect the annex metadata and the mode
under which the study was created. Check the same endpoints for a derivative
dataset when the QA job has produced one.

Check existing studies before switching modes
---------------------------------------------

Keep the project name, site identifier, and named volumes. Before changing
Compose modes, check the GitLab clone URL, the ``git-annex:remote.log``
entries in each DICOM, BIDS, and derivative dataset, and any study-level
GitLab CI/CD variables that override deployment defaults. Compare the
recorded endpoint with the next mode's URL. An existing annex remote keeps
its recorded host, port, and protocol after the switch. Test an existing
study before retiring its storage endpoint. Then index a fresh test study
to verify the new defaults.

If the proxy is recreated with a different Docker address, rerun bootstrap
with the same Compose arguments to refresh the runner's hostname mappings.
