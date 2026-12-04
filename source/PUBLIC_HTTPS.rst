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

For an existing stack, follow :ref:`compose-migration-checklist` first.
Replace the demo MinIO credentials before exposing the stack. Run the same
commands from the deployment checkout on Linux, macOS, or Windows PowerShell.

.. code-block:: console

   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml config --quiet
   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml up -d --build
   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml logs -f proxy bootstrap

Once a fresh GitLab instance has initialized, retrieve its initial
``root`` password. When migrating, sign in with the existing password.

.. code-block:: console

   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml exec gitlab cat /etc/gitlab/initial_root_password

Compose publishes Caddy's TCP ports 80 and 443 on all host interfaces by
default. GitLab SSH and DICOM default to IPv4 loopback on the Docker host.

.. list-table::
   :header-rows: 1

   * - Service
     - Example address
     - Host TCP port
   * - GitLab
     - ``https://gitlab.example.org``
     - ``443``
   * - MinIO S3 API
     - ``https://s3.example.org``
     - ``443``
   * - MinIO Console
     - ``https://minio.example.org``
     - ``443``
   * - HTTP redirects and ACME HTTP validation
     - ``http://gitlab.example.org``, ``http://s3.example.org``, ``http://minio.example.org``
     - ``80``
   * - GitLab SSH
     - ``127.0.0.1:2221``
     - ``2221``
   * - DICOM receiver
     - ``127.0.0.1:2110``, called AE ``BIDSFLUX``
     - ``2110``

Keep the ``letsencrypt-data`` volume so Caddy can reuse and renew its
certificates. The receiver and runner use the configured GitLab HTTPS URL.
New DICOM, BIDS, and derivative annex remotes use the configured S3 hostname
on port 443.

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

Test certificate issuance
-------------------------

On a test host with ports 80 and 443 available, add this value to the
private environment file for a staging issuance test.

.. code-block:: text

   BIDSFLUX_ACME_CA=https://acme-staging-v02.api.letsencrypt.org/directory

Run the proxy by itself so the test can finish before bootstrap checks the
GitLab and S3 certificates.

.. code-block:: console

   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml up -d --no-deps proxy
   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.letsencrypt.yaml logs -f proxy

Confirm issuance for all three names. Remove the staging setting and run
the full startup command to use the production issuer. Recheck the
certificates from a client before sending a study.
`Let's Encrypt staging environment <https://letsencrypt.org/docs/staging-environment/>`_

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

For a fresh GitLab instance, retrieve the initial ``root`` password after
GitLab initializes.

.. code-block:: console

   docker compose --env-file ../bidsflux-public.env -f compose.yaml -f compose.edge.yaml exec gitlab cat /etc/gitlab/initial_root_password

The example host-based proxy serves the HTTPS addresses on TCP port 443
and connects to the following Compose ports on the Docker host.

.. list-table::
   :header-rows: 1

   * - Service
     - Example client address
     - Compose address on the Docker host
   * - GitLab
     - ``https://gitlab.example.org``
     - ``127.0.0.1:8180``
   * - MinIO S3 API
     - ``https://s3.example.org``
     - ``127.0.0.1:9100``
   * - MinIO Console
     - ``https://minio.example.org``
     - ``127.0.0.1:9101``
   * - GitLab SSH
     - ``127.0.0.1:2221`` on the Docker host
     - ``127.0.0.1:2221``
   * - DICOM receiver
     - ``127.0.0.1:2110`` on the Docker host, called AE ``BIDSFLUX``
     - ``127.0.0.1:2110``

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
