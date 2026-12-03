Public HTTPS with Let's Encrypt
===============================

Use this option on a Docker host intended to expose GitLab and MinIO. You
need Docker Compose v2.24.4 or later and a deployment checkout containing
``compose.letsencrypt.yaml`` and ``Caddyfile.letsencrypt``. Use DNS names on a
domain you control. If you have a public IP and no domain, see :doc:`PUBLIC_IP_HTTPS`.
For loopback access, see :doc:`COMPOSE_DEPLOYMENT`.
Complete :doc:`STARTUP_REQUIREMENTS` before configuring public HTTPS.

Set up DNS and network access
-----------------------------

Use your domain provider's DNS dashboard to add three records. If you own
``example.org``, use ``gitlab.example.org`` for GitLab,
``s3.example.org`` for the MinIO API, and ``minio.example.org`` for the MinIO
Console. All three use HTTPS on port 443. Keep any existing website or
mail records that serve other applications.

Create A records pointing to the host's public IPv4 address. Add AAAA
records only if the host serves the same sites over public IPv6. You can
reuse an existing hostname for one service and add two more names.
CNAME records can point those names to an existing hostname with the
correct addresses. If you use CAA records, allow ``letsencrypt.org``.

Check each name from outside the server's LAN after DNS propagation.

.. code-block:: bash
   :caption: Linux and macOS with dig

   dig +short A gitlab.example.org
   dig +short AAAA gitlab.example.org

.. code-block:: powershell
   :caption: Windows PowerShell

   Resolve-DnsName gitlab.example.org -Type A
   Resolve-DnsName gitlab.example.org -Type AAAA

Allow inbound TCP 80 and 443 in the host or cloud firewall. If the host is
behind a router, forward those ports to its LAN IP and reserve that IP in
the router. If another service already owns the ports, follow the
existing-proxy procedure below. If the ISP uses carrier-grade NAT or
blocks inbound connections, use a reachable server or arrange DNS validation.

Start or move an existing stack
-------------------------------

Create a private file named ``bidsflux-public.env`` in the parent workspace,
outside the deployment checkout. Replace the values below. Restrict
access to the file to the deployment operator, using owner-only file
permissions on Linux or macOS or the file's Security tab on Windows.

.. code-block:: text

   BIDSFLUX_GITLAB_HOST=gitlab.example.org
   BIDSFLUX_MINIO_API_HOST=s3.example.org
   BIDSFLUX_MINIO_CONSOLE_HOST=minio.example.org
   BIDSFLUX_ACME_EMAIL=admin@example.org
   MINIO_USER=replace-with-your-user
   MINIO_PASSWORD=replace-with-your-password

Keep the existing Docker context, Compose project name, and any site
settings such as ``SITE_UID``. Copy relevant settings into the private file
and check for shell variables that override it. If the existing stack uses
the demo MinIO credentials, replace them while the stack is still local.
Restart with the new credentials and update any study-level S3 variables
that override the shared values. Check that an existing study can still read
storage before enabling public access.

Stop the existing stack with the files, environment, and project name
used for startup. Use ``down`` without ``--volumes`` to preserve data. From
the deployment checkout, run the same commands on Linux, macOS, or
Windows PowerShell.

.. code-block:: console

   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml config --quiet
   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml up -d --build
   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml logs -f proxy

Keep the ``letsencrypt-data`` volume so Caddy can reuse and renew its
certificates. The receiver and runner use the configured GitLab HTTPS URL.
New DICOM, BIDS, and derivative annex remotes use the configured S3 hostname
on port 443. Keep DICOM and GitLab SSH on loopback unless the deployment
requires receiver access from a trusted network.

Verify the deployment
---------------------

From a client outside the Docker host, check the HTTP redirect, GitLab
sign-in page, S3 health endpoint, and MinIO Console. These commands use
the system trust store.

.. code-block:: bash
   :caption: Linux and macOS

   curl -sSI http://gitlab.example.org
   curl -fsSL -o /dev/null https://gitlab.example.org/users/sign_in
   curl -fsS https://s3.example.org/minio/health/live
   curl -fsSL -o /dev/null https://minio.example.org/

.. code-block:: powershell
   :caption: Windows PowerShell

   curl.exe -sSI http://gitlab.example.org
   curl.exe -fsSL -o NUL https://gitlab.example.org/users/sign_in
   curl.exe -fsS https://s3.example.org/minio/health/live
   curl.exe -fsSL -o NUL https://minio.example.org/

Sign in to both web interfaces, test cloning a GitLab project over HTTPS,
and perform an authenticated read against the S3 hostname with your S3
client. Follow :doc:`TESTING_DEPLOYMENT` for a full ingest and download test.

For a first run on a test host, add the following value to the private file
to test issuance against the staging CA. Check the Caddy logs for
successful issuance. This checks certificate issuance. The default bootstrap
trust store requires the production chain for GitLab and S3, so remove the
staging setting before testing ingestion.

.. code-block:: text

   BIDSFLUX_ACME_CA=https://acme-staging-v02.api.letsencrypt.org/directory

If issuance fails, check DNS and firewall rules for each hostname and
check that TCP 80 and 443 reach Caddy without another service intercepting
the challenge. Read the proxy logs before retrying.

Use an existing reverse proxy
-----------------------------

If a host proxy already owns TCP 80 and 443, let it obtain and renew
certificates. Keep the base Compose loopback ports and use an
operator-managed override with the public URLs. For example, save this
as ``compose.edge.yaml`` next to ``compose.yaml``.

.. code-block:: yaml

   services:
     gitlab:
       environment:
         GITLAB_PUBLIC_URL: https://gitlab.example.org
     minio:
       environment:
         MINIO_BROWSER_REDIRECT_URL: https://minio.example.org
     bootstrap:
       environment:
         GITLAB_URL: https://gitlab.example.org
         S3_PUBLIC_ENDPOINT: https://s3.example.org
     receiver:
       environment:
         GITLAB_SERVER: https://gitlab.example.org
         S3_PUBLIC_ENDPOINT: https://s3.example.org

Start Compose with that override using your private environment file.

.. code-block:: console

   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.edge.yaml up -d --build

For a Caddy instance running directly on the Docker host, add these
sites using your actual DNS names. Other reverse proxies need the same
upstreams, the original Host header, and the forwarded HTTPS scheme.

.. code-block:: text

   gitlab.example.org {
       reverse_proxy 127.0.0.1:8180 {
           header_up X-Forwarded-Ssl on
           header_up X-Forwarded-Port 443
       }
   }
   s3.example.org {
       reverse_proxy 127.0.0.1:9100
   }
   minio.example.org {
       reverse_proxy 127.0.0.1:9101
   }

If the proxy runs in Docker, attach it to the deployment network and
use ``gitlab:80``, ``minio:9000``, and ``minio:9001`` as upstreams.
Adjust the host ports above if you customized the base Compose ports.
Ensure both URLs resolve and validate from Docker containers before starting
bootstrap. For a host-based proxy, account for host firewall or router loopback
rules when testing connectivity from Docker.

For a private host, use a proxy or certificate manager that supports
Let's Encrypt DNS-01 for your DNS provider. Give it a credential that
can update the challenge TXT records. Use the same hostname routes
and restrict client access to your private network. The bundled public
override uses inbound challenges.

See the `Caddy automatic HTTPS guide <https://caddyserver.com/docs/automatic-https>`_
and `Let's Encrypt challenge types <https://letsencrypt.org/docs/challenge-types/>`_.
