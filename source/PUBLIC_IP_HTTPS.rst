Let’s Encrypt for a public IPv4 address
========================================

Use this option when you have a stable public IPv4 address and no purchased
domain. The ``compose.letsencrypt-ip.yaml`` override serves GitLab on the
public IP. MinIO needs a DNS alias that resolves to the same IP, such as
a `nip.io name <https://nip.io/>`_. Caddy obtains and renews certificates
for both endpoints.

Complete :doc:`STARTUP_REQUIREMENTS` before configuring public-IP HTTPS.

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

The receiver and runner also connect to GitLab on the public IP. Confirm
that the Docker host can reach its public address on port 443. A router
that uses port forwarding may need NAT loopback for these connections.

Configure and migrate
---------------------

Save the following settings in a private ``../bidsflux-ip.env`` file outside the
deployment checkout and replace the placeholders.

.. code-block:: text

   BIDSFLUX_PUBLIC_IP=198.51.100.10
   BIDSFLUX_MINIO_API_HOST=s3.198-51-100-10.nip.io
   BIDSFLUX_ACME_EMAIL=admin@example.org
   MINIO_USER=replace-with-your-user
   MINIO_PASSWORD=replace-with-your-password

For an existing stack, follow :ref:`compose-migration-checklist` first.
Replace the demo MinIO credentials before exposing the stack. Run these
commands from the deployment checkout on Linux, macOS, or Windows PowerShell.

.. code-block:: console

   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml config --quiet
   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml up -d --build
   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml logs -f proxy bootstrap

Once a fresh GitLab instance has initialized, retrieve its initial
``root`` password. When migrating, sign in with the existing password.

.. code-block:: console

   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml exec gitlab cat /etc/gitlab/initial_root_password

Compose publishes Caddy's TCP ports 80, 443, 9443, and 9444 on all host
interfaces by default. GitLab SSH and DICOM default to IPv4 loopback on the
Docker host.

.. list-table::
   :header-rows: 1

   * - Service
     - Example address
     - Host TCP port
   * - GitLab
     - ``https://198.51.100.10``
     - ``443``
   * - MinIO S3 API
     - ``https://s3.198-51-100-10.nip.io:9443``
     - ``9443``
   * - MinIO Console
     - ``https://198.51.100.10:9444``
     - ``9444``
   * - HTTP redirect and ACME HTTP validation
     - ``http://198.51.100.10``
     - ``80``
   * - GitLab SSH
     - ``127.0.0.1:2221``
     - ``2221``
   * - DICOM receiver
     - ``127.0.0.1:2110``, called AE ``BIDSFLUX``
     - ``2110``

Verify the endpoints
--------------------

Substitute your configured S3 hostname in these checks.
Run them from a client outside the deployment network after production issuance.

.. code-block:: bash
   :caption: Linux and macOS

   curl --fail https://s3.198-51-100-10.nip.io:9443/minio/health/live

.. code-block:: powershell
   :caption: Windows PowerShell

   curl.exe --fail https://s3.198-51-100-10.nip.io:9443/minio/health/live

New DICOM, BIDS, and derivative annex remotes use the alias on HTTPS port
9443. The alias is required because some git-annex clients reject IP-only
certificates with ``NoCommonName``. Use :doc:`TESTING_DEPLOYMENT` to send a study,
verify conversion, and download annexed files from an external machine.

Check issuance and renewal
--------------------------

On a test host with the validation ports available, add the following to the
private environment file.

.. code-block:: text

   BIDSFLUX_ACME_CA=https://acme-staging-v02.api.letsencrypt.org/directory

Run the staging proxy by itself and check issuance for the public IP and
the S3 DNS alias.

.. code-block:: console

   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml up -d --no-deps proxy
   docker compose --env-file ../bidsflux-ip.env -f compose.yaml -f compose.letsencrypt-ip.yaml logs -f proxy

Remove the staging setting and run the full startup command to use the
production issuer. Keep the ``letsencrypt-ip-data`` volume and leave the
validation ports reachable for renewal. For GitLab and the Console, check
that the IP address appears in the certificate's subject alternative names.
For S3, check for the DNS alias. Compare the issuer, serial number, and
expiration after a scheduled renewal. Let’s Encrypt IP certificates last
just over six days.

See the `Let’s Encrypt IP certificate announcement <https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability>`_.

For loopback HTTPS and the other deployment options, see
:doc:`COMPOSE_DEPLOYMENT`.
