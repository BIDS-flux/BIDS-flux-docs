Two-node Swarm demo with Vagrant and pyinfra
============================================

Use this demo to reproduce the split between the Calgary data and
processing servers on one Linux host. For the application workflow on
one Docker engine, see :doc:`COMPOSE_DEPLOYMENT`. The Vagrant demo uses
the Calgary stack pinned by this repository's submodules.

Prepare the virtualization host
-------------------------------

Install Vagrant 2.2 or later, libvirt with QEMU/KVM, GNU Make, Git, curl,
OpenSSH, Python 3.10 or later, and pipx. Enable hardware virtualization
and set up your account to manage libvirt. `Vagrant installation guide
<https://developer.hashicorp.com/vagrant/install>`_

Install the libvirt plugin and pyinfra from a Linux shell.

.. code-block:: bash

   vagrant plugin install vagrant-libvirt
   pipx install pyinfra

The default Ubuntu 22.04 VMs use these allocations. Allow additional
capacity for the host and Docker images.

.. list-table::
   :header-rows: 1

   * - VM
     - Role
     - Defaults
   * - ``data``
     - Swarm manager, GitLab, MinIO, Docker-in-Docker runner, DICOM services
     - 6 vCPUs, 12 GiB RAM, 80 GB virtual disk
   * - ``proc``
     - Swarm worker and processing runner
     - 4 vCPUs, 8 GiB RAM, 40 GB virtual disk

The pinned stack uses Calgary hostnames in its Swarm placement
constraints. Keep the Vagrantfile's hostnames and private network on
the Linux host. See the repository's ``vagrant-demo/README.md`` for
resource overrides and ``vagrant-demo/TODO.md`` for open tasks.

Start the virtual machines
--------------------------

Clone this documentation repository on the Linux host. Access to the four
upstream GitLab repositories in ``.gitmodules`` is required for ``make init``.

.. code-block:: bash

   git clone https://github.com/BIDS-flux/BIDS-flux-docs.git
   cd BIDS-flux-docs/vagrant-demo
   make init
   make up
   make deploy
   make status

``make init`` checks out the pinned stack and source repositories under
``vagrant-demo/sourcedata``. ``make up`` boots both VMs.
``make deploy`` installs prerequisites over SSH, initializes Swarm on
``data``, joins ``proc``, and deploys the stack. Review and confirm the
pyinfra prompts. GitLab can take several minutes to start.

Access GitLab and finish provisioning
-------------------------------------

Vagrant forwards the following TCP ports from IPv4 loopback on the Linux
host to the ``data`` VM. Open GitLab on the Linux host or use the SSH tunnel
below.

.. list-table::
   :header-rows: 1

   * - Service
     - Default address on the Linux host
     - Data VM TCP port
   * - GitLab HTTPS
     - ``https://127.0.0.1:8443``
     - ``443``
   * - GitLab HTTP
     - ``http://127.0.0.1:8080``
     - ``80``
   * - GitLab SSH
     - ``127.0.0.1:2223``
     - ``222``
   * - GitLab container registry
     - ``127.0.0.1:5050``
     - ``5050``
   * - MinIO S3 API
     - ``http://127.0.0.1:9000``
     - ``9000``
   * - MinIO Console
     - ``http://127.0.0.1:9090``
     - ``9090``
   * - Data VM SSH
     - ``127.0.0.1:2222``
     - ``22``

The demo uses a self-signed GitLab certificate. Verify it against the
certificate in the data VM before trusting it on your client.

After GitLab starts, sign in as ``root`` with the password from the
first-deploy output. The demo provisions the password through a Swarm
secret and saves the secret-generation output on the ``data`` VM at
``/opt/bidsflux/stack/.secrets-output``.
Create a short-lived root personal access token for the post-install
step. Use the ``api`` scope for the provisioning scripts. If the instance
enforces Admin Mode for administrative API calls, include ``admin_mode``.
Supply the token in an interactive Bash session on the Linux host.

.. code-block:: bash

   read -rsp 'GitLab root token: ' GITLAB_TOKEN
   printf '\n'
   export GITLAB_TOKEN
   make deploy-step4-stack
   unset GITLAB_TOKEN

Follow the runner registration prompts and check the post-install output
before revoking the temporary token.

Connect from macOS or Windows
-----------------------------

Run the Vagrant and pyinfra commands on the Linux host. From macOS
Terminal or Windows PowerShell with OpenSSH installed, open a tunnel
to that host and leave the session open. Replace ``operator@linux-host``
with your SSH login.

.. code-block:: console

   ssh -N -L 8443:127.0.0.1:8443 -L 9000:127.0.0.1:9000 -L 9090:127.0.0.1:9090 operator@linux-host

Use the same loopback URLs on your client while the tunnel is open.

.. _check-vagrant-deployment:

Check services and stop the demo
--------------------------------

Run these commands from ``vagrant-demo`` on the Linux host.

.. code-block:: bash

   make smoke
   vagrant ssh data -c "sudo docker stack ps cpip --no-trunc"

Inspect the GitLab and MinIO responses and Swarm task states. The smoke
target prints diagnostics and can exit successfully even if an endpoint
fails. The demo's backlog identifies two image gaps. The processing
worker needs a local copy of the Calgary runner image and the DICOM
endpoint needs the indexer image in GitLab's registry. Wait for those
tasks to be ready before attempting an ingest test. The bundled Compose
sender commands in :doc:`TESTING_DEPLOYMENT` use the single-host Compose
network. Use the endpoints and services of the pinned Swarm stack when
testing this demo.

Run ``make halt`` on the Linux host to stop the VMs and keep their data.
Use ``make destroy`` only when you intend to remove both VMs and their disks.
