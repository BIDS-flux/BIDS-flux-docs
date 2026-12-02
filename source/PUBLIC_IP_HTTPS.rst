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
address and forward TCP 80 and 443 to it. Allow inbound TCP 9443 and 9444
from MinIO clients. Check reachability from outside the LAN. The address
below is reserved for documentation.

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
authenticated request to the MinIO S3 API. The internal runner and
receiver continue to use their existing endpoints.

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
