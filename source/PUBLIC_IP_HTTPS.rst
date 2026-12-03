Let’s Encrypt for a public IPv4 address
========================================

Use this option when you have one stable public IPv4 address and no DNS name. Caddy requests a short-lived Let’s Encrypt certificate for the IP and renews it automatically. The deployment checkout must contain the ``compose.letsencrypt-ip.yaml``
override from the ``letsencrypt-ip-certs`` branch.

Prepare the host
----------------

Check the WAN IPv4 shown by your router against the public IPv4 reported
by your ISP or an external address check. A private or shared WAN address,
including an address in 100.64.0.0/10, can indicate carrier-grade NAT.
If your ISP blocks inbound connections or uses shared IPv4, arrange a
reachable public IPv4 before proceeding. Reserve the Docker host’s LAN
address and forward TCP 80 and 443 to it for validation and web access.
For external MinIO clients, forward TCP 9443 for the S3 API and TCP 9444
if they need the Console. Allow the corresponding ports through the Docker
host firewall. Check reachability from outside the LAN. The address below
is reserved for documentation.

Configure and migrate
---------------------

Save the following settings in a private ``../bidsflux-ip.env`` file outside the
deployment checkout and replace the placeholders.

.. code-block:: text

   BIDSFLUX_PUBLIC_IP=198.51.100.10
   BIDSFLUX_ACME_EMAIL=admin@example.org
   MINIO_USER=replace-with-your-user
   MINIO_PASSWORD=replace-with-your-password

Keep the old Docker context, project name, and existing site settings.
Rotate demo credentials while the stack is still local and check that existing studies can access storage.
For a migration, stop the previous mode using its original Compose files
and environment arguments with ``down`` to preserve named volumes.
Then run these commands from the deployment checkout in Linux/macOS or
Windows PowerShell.

.. code-block:: console

   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml config --quiet
   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml up -d --build
   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml logs -f proxy

Verify the endpoints
--------------------

GitLab uses ``https://198.51.100.10``, the S3 API uses
``https://198.51.100.10:9443``, and the MinIO Console uses
``https://198.51.100.10:9444``. Substitute your address in these checks.
Run them from a client outside the deployment network after production issuance.

.. code-block:: bash
   :caption: Linux and macOS

   curl --fail https://198.51.100.10:9443/minio/health/live

.. code-block:: powershell
   :caption: Windows PowerShell

   curl.exe --fail https://198.51.100.10:9443/minio/health/live

Sign in to both UIs, clone a GitLab project over HTTPS, and test an
authenticated request to the MinIO S3 API. A successful Git clone and
S3 health response verify different parts of the workflow. To verify
dataset content access, run ``datalad get`` on an annexed file from a client
with the appropriate storage credentials.

DICOM archive and BIDS storage
------------------------------

Caddy serves the public S3 endpoint on HTTPS port 9443. Inside Compose,
the receiver defaults to HTTP on ``minio:9000`` and saves DICOM archives
in the ``dicom-annex`` bucket.

Leave ``DICOMS_STORAGE_URL`` and ``S3_PROTOCOL`` unset in
``../bidsflux-ip.env`` for this deployment. A metadata-only S3 check
reached the published port 9443, but the deployed Git-annex client rejected
the Let's Encrypt IP certificate with ``NoCommonName``.

If you have an endpoint whose certificate is trusted by Git-annex on both
the receiver and client machines, you can configure new DICOM archives by
setting both variables in the same environment file. This example uses an
HTTPS S3 endpoint on port 9443.

.. code-block:: text

   DICOMS_STORAGE_URL=s3://s3.example.org:9443/dicom-annex
   S3_PROTOCOL=https

The indexer records the host and explicit port from ``DICOMS_STORAGE_URL``
and the transport from ``S3_PROTOCOL``. When the URL omits a port, the
indexer uses 80 for HTTP or 443 for HTTPS.

Use a DNS name for the public S3 API
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To support Git-annex clients that reject IP-only certificates, set
``BIDSFLUX_MINIO_API_HOST`` in ``../bidsflux-ip.env`` to a DNS name that
resolves to the same public IPv4 address. For a demo without a purchased
domain, a `nip.io hostname <https://nip.io/>`_ can resolve an IP embedded
in the name. Replace the example IP octets with your own.

.. code-block:: text

   BIDSFLUX_MINIO_API_HOST=s3.198-51-100-10.nip.io

Caddy obtains a certificate for that name and serves the MinIO API at
``https://s3.198-51-100-10.nip.io:9443``. GitLab and the MinIO Console keep
their IP addresses. Keep the ACME validation ports reachable so both
certificates can renew. Apply the Compose changes before indexing a new
study. Verify an annex upload and download using the same Git-annex builds
that CI jobs and external clients use.

The receiver sets the study's ``SITE_ID`` from ``SITE_UID`` (default
``local``). On newly indexed studies, the pipeline uses that ID for
``<SITE_ID>.bids-store`` and ``<SITE_ID>.bids-store.sensitive``.
When initializing a BIDS project, the receiver sets the study's S3 variables
from the published API endpoint. The BIDS and derivative special remotes
record the configured S3 hostname or public IPv4 address, HTTPS, and
port 9443.

The incoming DICOM archive operation uses the receiver's separate ingest
endpoint. Existing datasets retain the host, port, and name stored in their
Git-annex metadata. A clone whose metadata still points to ``minio:9000``
needs a reachable storage endpoint and an update to that remote record
before external ``datalad get`` can work.

Check issuance and renewal
--------------------------

For a staging test, add the following to the private environment file.

.. code-block:: text

   BIDSFLUX_ACME_CA=https://acme-staging-v02.api.letsencrypt.org/directory

Check the proxy logs for issuance. Staging certificates are for testing.
After testing, remove this setting and recreate the proxy to use the
production issuer. Keep the ``letsencrypt-ip-data`` volume and keep
validation ports reachable so Caddy can renew the certificate. Check the
certificate in your browser on all three ports. Confirm the IP address
appears in the SAN, check the issuer, serial number, and expiration, and
check them again after a scheduled renewal. Let’s Encrypt IP certificates
last just over six days.

See the `Let’s Encrypt IP certificate announcement <https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability>`_.

For loopback HTTPS and the other deployment options, see
:doc:`COMPOSE_DEPLOYMENT`.
