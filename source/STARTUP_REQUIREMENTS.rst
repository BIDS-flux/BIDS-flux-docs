Startup requirements
====================

Install Git for your operating system before cloning the deployment sources.
`Official Git installation guide <https://git-scm.com/install/>`_

Install Docker for Compose deployments
--------------------------------------

Use a Docker installation that runs Linux containers and permits privileged
containers for the GitLab runner's job engine.

- **Windows.** Install and start Docker Desktop in Linux container mode.
  `Docker Desktop for Windows <https://docs.docker.com/desktop/setup/install/windows-install/>`_
- **macOS.** Install and start Docker Desktop. Compose is included.
  `Docker Desktop for Mac <https://docs.docker.com/desktop/setup/install/mac-install/>`_
- **Linux.** Install Docker Engine and the Compose plugin for your distribution.
  `Docker Engine <https://docs.docker.com/engine/install/>`_ and
  `the Docker Compose plugin <https://docs.docker.com/compose/install/linux/>`_

Allow enough memory and disk space for GitLab, the image builds, and the
pipeline jobs. The initial build and pipeline jobs need network access to
their image registries and data sources.

Confirm that Git and Compose are available and that the Docker engine reports
``linux``. These commands work in a Linux or macOS shell and in Windows
PowerShell.

.. code-block:: console

   git --version
   docker compose version
   docker info --format '{{.OSType}}'

Clone the deployment and its source repositories
------------------------------------------------

You need permission to clone the three GitLab repositories. Create or open
a workspace directory and run all three commands from that same directory.
Each clone checks out the repository's default branch, ``main``.

.. code-block:: console

   git clone https://gitlab.unf-montreal.ca/bids-flux/local-stack.git deployment
   git clone https://gitlab.unf-montreal.ca/bids-flux/containers.git
   git clone https://gitlab.unf-montreal.ca/bids-flux/ci-pipelines.git

Keep the checkouts as sibling directories so Compose can find the sources.

.. code-block:: text

   bidsflux-workspace/
       deployment/
       containers/
       ci-pipelines/

The ``containers`` checkout provides the DICOM receiver and the Dockerfiles
for the CI images. The ``ci-pipelines`` checkout provides the GitLab CI
templates. Bootstrap imports the source repositories from local ``main``.
The pipelines fetch the separate ``bids-containers`` dataset when they need it.

Continue with your deployment guide.

- :doc:`COMPOSE_DEPLOYMENT`
- :doc:`PUBLIC_HTTPS`
- :doc:`PUBLIC_IP_HTTPS`
- :doc:`PRIVATE_HTTPS`

Prepare for the Vagrant demo
----------------------------

The Vagrant and pyinfra demo provisions its Docker servers inside two Linux
VMs. Follow :doc:`VAGRANT_DEPLOYMENT` for the virtualization host requirements
and the commands to check out the demo's pinned source repositories.
