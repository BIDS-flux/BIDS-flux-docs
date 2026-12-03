Testing the deployment
======================

Use this guide after starting any single-host Compose deployment. Test with
synthetic or public tutorial data and use the same Compose files, environment
file, and project name you used at startup.
For the two-node Vagrant demo, use :ref:`check-vagrant-deployment`.

Check the service endpoints
---------------------------

Run these commands from the deployment checkout. Insert any options you
used at startup, such as ``--env-file``, ``-f``, or ``-p``, between
``docker compose`` and the subcommand.

.. code-block:: console

   docker compose ps -a
   docker compose logs --tail 50 bootstrap runner receiver

Confirm that bootstrap exited with code 0, the runner is active, and the
receiver shows DCMTK listening. Sign in to GitLab and the MinIO Console at the
URLs in your deployment guide. Check ``/minio/health/live`` on the S3 API
endpoint in the same guide. For local HTTPS or IT-issued certificates,
install the public root CA on the client before testing Git and DataLad.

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

Use the same startup options before ``run`` when using an HTTPS override,
environment file, or custom project name.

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
session. Look under ``BIDSFlux/TEST`` for the bundled study. The BIDS dataset
registers source data at ``sourcedata/dicoms_<SITE_UID>``. The site defaults
to ``local`` and the receiver archives the DICOMs by default.

In the BIDS project, find the HeuDiConv job triggered by the registered
session. Open the conversion merge request and check BIDS validation and
Skullduggery. When MRIQC is configured for the study, follow the downstream
``qc/mriqc`` job and open its report from the merge request.

Clone and download data
-----------------------

Use a fresh working directory on the Docker host for the local modes, or an
authorized client on the relevant network for a networked mode. Install Git,
git-annex, and DataLad. Sign in with a GitLab account that can read all the
study's projects and use S3 credentials authorized to read the buckets.
`DataLad installation guide <https://handbook.datalad.org/en/latest/intro/installation.html>`_
and `git-annex installation guide <https://git-annex.branchable.com/install/>`_

Copy the HTTP or HTTPS clone URL from GitLab for the study dataset. Run the
following commands in a Linux or macOS shell or Windows PowerShell. Replace
the example URL with the one you copied.

.. code-block:: console

   datalad clone https://gitlab.example.org/BIDSFlux/TEST/TEST.git study-check
   cd study-check
   datalad get -n -r .
   git submodule status --recursive

This checks Git access and relative repository links. To test a conversion
before it is merged into the study, clone the BIDS project separately and
check out its conversion branch. This example uses the bundled study.

.. code-block:: console

   datalad clone https://gitlab.example.org/BIDSFlux/TEST/bids.git bids-check
   cd bids-check
   git switch --track origin/convert/219

Use your actual GitLab URL and the branch shown in the merge request.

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

Start in the BIDS checkout. Identify the storage remote for a converted file,
retrieve it, then install the DICOM session dataset. The example uses the
default site ID ``local`` and the bundled session ``219``.

.. code-block:: console

   git annex whereis sub-219/anat/sub-219_T1w.nii.gz
   datalad get -- sub-219/anat/sub-219_T1w.nii.gz
   datalad get -n -- sourcedata/dicoms_local/219
   cd sourcedata/dicoms_local/219
   git ls-files -- '*.7z'
   datalad get -- path/to/study.7z

Replace the last path with the archive path printed by ``git ls-files``.
Use the corresponding site and session paths for your own data.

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

.. _compose-migration-checklist:

Check existing studies before switching modes
---------------------------------------------

#. Keep the Docker context, Compose project name, ``SITE_UID``, and named
   volumes. Carry forward the existing storage credentials. If you rotate
   them, update any study-level GitLab CI/CD credentials and test storage access.
#. Record the GitLab clone URL and inspect ``git show git-annex:remote.log``
   in each existing DICOM, BIDS, and derivative dataset. Check for study-level
   endpoint overrides in GitLab. Existing annex records keep their host, port,
   and protocol when the deployment mode changes. Verify a download from an
   existing study and plan how its recorded endpoints will remain reachable
   before stopping the previous mode.
#. From the deployment checkout, run ``docker compose down`` with the previous
   mode's options, then start the new mode with the same project name and
   its own options. Reserve ``down --volumes`` for a deliberate data reset.
   During upgrades, the deployed ``ci-pipelines/main`` must accept a
   fast-forward from the local source checkout.
#. After startup, confirm existing studies can still reach the endpoints
   you kept available. Index a fresh test study and verify that its archived
   DICOMs, converted BIDS files, and derivative outputs use the new endpoints.
