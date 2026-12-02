HTTPS with certificates from your IT team
==========================================

Use this option for a host reachable over a private network or VPN. Caddy serves a certificate your IT team has issued for the private DNS name. The deployment checkout must contain the ``compose.private-https.yaml``
override from the ``private-net`` branch.

Prepare the host
----------------

Ask IT for a server certificate whose DNS SAN contains the hostname clients
will enter, plus its PEM private key, intermediate certificates, and the
root CA for client trust. Put the leaf certificate followed by any
intermediates in ``fullchain.pem`` and the key in ``privkey.pem``.
Keep them in a restricted directory outside the checkout. On Windows,
use an absolute path such as ``C:/bidsflux/tls``.

Have IT point private DNS at the address assigned to the Docker host.
Allow TCP 443, 9443, and 9444 from authorized private networks or the VPN.
The proxy binds to the selected private address. Use internal firewall
rules to control client access.

Configure and migrate
---------------------

Save the following settings in a private ``../bidsflux-private.env`` file outside the
deployment checkout and replace the placeholders.

.. code-block:: text

   BIDSFLUX_PRIVATE_HOST=bidsflux.internal.example.org
   BIDSFLUX_PRIVATE_BIND=192.168.1.50
   BIDSFLUX_PRIVATE_CERT_DIR=/absolute/path/to/tls
   MINIO_USER=replace-with-your-user
   MINIO_PASSWORD=replace-with-your-password

Keep the old Docker context, project name, and existing site settings.
Carry forward existing MinIO credentials or rotate them while the stack is local and verify existing studies can still access storage.
For a migration, stop the previous mode using its original Compose files
and environment arguments with ``down`` to preserve named volumes.
Then run these commands from the deployment checkout in Linux/macOS or
Windows PowerShell.

.. code-block:: console

   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml config --quiet
   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml up -d --build
   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml logs -f proxy

Verify the endpoints
--------------------

GitLab uses ``https://bidsflux.internal.example.org``, the S3 API uses
``https://bidsflux.internal.example.org:9443``, and the MinIO Console uses
``https://bidsflux.internal.example.org:9444``. Substitute your address in these checks.
Use a client on the private network. Install the IT root CA in its trust store or provide it with curl’s --cacert option.

.. code-block:: bash
   :caption: Linux and macOS

   curl --fail https://bidsflux.internal.example.org:9443/minio/health/live

.. code-block:: powershell
   :caption: Windows PowerShell

   curl.exe --fail https://bidsflux.internal.example.org:9443/minio/health/live

Sign in to both UIs, clone a GitLab project over HTTPS, and test an
authenticated request to the MinIO S3 API. The internal runner and
receiver continue to use their existing endpoints.

Rotate the IT certificate
-------------------------

Replace both PEM files in the mounted directory with the renewed pair.
Validate and reload the running proxy using the same Compose arguments.

.. code-block:: console

   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml exec proxy caddy validate --config /etc/caddy/Caddyfile
   docker compose --env-file ../bidsflux-private.env -f compose.yaml -f compose.private-https.yaml exec proxy caddy reload --force --config /etc/caddy/Caddyfile

Check the new expiration date and certificate chain from a private
client. If validation fails, restore the previous pair before reloading.
Use the same procedure when IT rotates the issuing CA, and distribute
the new trust anchor to clients first.

For loopback HTTPS and the other deployment options, see
:doc:`COMPOSE_DEPLOYMENT`.
