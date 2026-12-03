HTTPS with certificates from your IT team
==========================================

Use this option for a host reachable over a private network or VPN. Caddy
serves a certificate your IT team issued for the private DNS name.
Use the ``compose.private-https.yaml`` override.

Complete :doc:`STARTUP_REQUIREMENTS` before configuring private HTTPS.

Prepare the private host
------------------------

Ask IT for a server certificate whose DNS SAN contains the hostname clients
will enter, plus its PEM private key, intermediate certificates, and the
root CA for client trust. Put the leaf certificate followed by any
intermediates in ``fullchain.pem`` and the key in ``privkey.pem``. Put the
public CA certificate in ``root-ca.pem`` so bootstrap can build a trust
bundle for the receiver and runner jobs.
Keep them in a restricted directory outside the checkout. On Windows,
use an absolute path such as ``C:/bidsflux/tls``.

Have IT point private DNS at the address assigned to the Docker host.
Allow TCP 443, 9443, and 9444 from authorized private networks or the VPN.
The proxy binds to the selected private address. Use internal firewall
rules to control client access.

Start or migrate the private stack
----------------------------------

Save the following settings in a private ``../bidsflux-private.env`` file outside the
deployment checkout and replace the placeholders.

.. code-block:: text

   BIDSFLUX_PRIVATE_HOST=bidsflux.internal.example.org
   BIDSFLUX_PRIVATE_BIND=192.168.1.50
   BIDSFLUX_PRIVATE_CERT_DIR=/absolute/path/to/tls
   MINIO_USER=replace-with-your-user
   MINIO_PASSWORD=replace-with-your-password

For an existing stack, follow :ref:`compose-migration-checklist` first.
Run these commands from the deployment checkout on Linux, macOS, or
Windows PowerShell.

.. code-block:: console

   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml config --quiet
   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml up -d --build
   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml logs -f proxy bootstrap

Verify private HTTPS
--------------------

GitLab uses ``https://bidsflux.internal.example.org``, the S3 API uses
``https://bidsflux.internal.example.org:9443``, and the MinIO Console uses
``https://bidsflux.internal.example.org:9444``. Substitute your address in these checks.
Use a client on the private network. Copy the public ``root-ca.pem`` to this
client and use it for the checks below. Install the CA in the trust store used
by your browser, Git, and git-annex before testing the full workflow.

.. code-block:: bash
   :caption: Linux and macOS

   curl --fail --cacert ./root-ca.pem https://bidsflux.internal.example.org:9443/minio/health/live

.. code-block:: powershell
   :caption: Windows PowerShell

   curl.exe --fail --ssl-revoke-best-effort --cacert ./root-ca.pem https://bidsflux.internal.example.org:9443/minio/health/live

The receiver and runner use the private GitLab HTTPS URL. New DICOM, BIDS,
and derivative remotes use the private S3 URL on port 9443. See
:doc:`TESTING_DEPLOYMENT` to verify a fresh study from an authorized client.

Rotate the IT certificate
-------------------------

Replace both PEM files in the mounted directory with the renewed pair.
Validate and reload the running proxy using the same Compose arguments.

.. code-block:: console

   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml exec proxy caddy validate --config /etc/caddy/Caddyfile
   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml exec proxy caddy reload --force --config /etc/caddy/Caddyfile

Check the new expiration date and certificate chain from a private
client. If validation fails, restore the previous pair before reloading.
When IT rotates the issuing CA, distribute the new trust anchor to clients
first and update ``root-ca.pem`` on the Docker host. After reloading the proxy,
recreate bootstrap to regenerate the bundle used by the runner and receiver.
Wait for bootstrap to exit successfully before restarting those services.

.. code-block:: console

   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml up -d --no-deps --force-recreate bootstrap
   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml wait bootstrap
   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml restart runner receiver

For loopback HTTPS and the other deployment options, see
:doc:`COMPOSE_DEPLOYMENT`.
