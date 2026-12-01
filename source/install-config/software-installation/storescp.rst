.. _storescp:

StoreSCP Installation and Setup
===============================

DCMTK ``storescp`` accepts DICOM images from a sender such as a scanner, PACS,
or DCMTK ``storescu``. For the single-host stack and its bundled DICOM test
study, follow :doc:`/COMPOSE_DEPLOYMENT`. For the pinned Calgary demo, follow
:doc:`/VAGRANT_DEPLOYMENT`. The manual examples below refer to earlier
site-specific stack revisions.

Local BIDS-flux Swarm
+++++++++++++++++++++

After configuring GitLab and building the ``dicom_indexer`` image, enable
``dicom_endpoint`` in ``BIDSflux_stack.yml`` on the Swarm manager. Set
``CI_SERVER_HOST`` to the GitLab hostname, ``GITLAB_REMOTE_NAME`` to ``origin``,
and ``GITLAB_BOT_USERNAME`` and ``GITLAB_BOT_EMAIL`` to the receiver account's
details. Mount the ``dicom_bot_token``, ``s3_id``, and ``s3_key`` secrets at the
paths shown in the stack file. For the first deployment, replace the unused
placeholder ``dicom_bot_token`` with the generated ``DICOM_API_TOKEN``.

Keep the image's entrypoint so it can load the secrets. Replace the sample
``entrypoint`` in the service with this ``command``. Compose expands the
settings exported from ``.env``. DCMTK substitutes the completed study directory
for ``#p`` and runs the Python indexer.

.. code-block:: yaml

   command:
     - /usr/bin/storescp
     - --aetitle
     - ${STORESCP_AET}
     - --promiscuous
     - --output-directory
     - /tmp
     - --sort-conc-studies
     - study
     - --eostudy-timeout
     - "60"
     - --exec-on-eostudy
     - >-
       python /indexer/index_dicom.py
       --gitlab-url '${GITLAB_SERVER}'
       --storage-remote '${S3_URL_PATTERN}'
       --gitlab-group-template '${GITLAB_INDEXER_GROUP_TEMPLATE}' "#p"
     - "${STORESCP_PORT}"

Deploy the updated service as described in :ref:`local-stack-deployment-stage2`.

Montréal receiver
+++++++++++++++++

#. Clone the UNF `stack repository <https://gitlab.unf-montreal.ca/ni-dataops/stack.git>`_, open the checkout, and switch to the ``montreal`` branch. If needed, clone the containers repository with ``git clone ssh://git@gitlab.unf-montreal.ca:222/ni-dataops/containers.git``.

#. Create a dicom data endpoint directory on the manager node (server-1):

    .. code-block:: bash

        mkdir -p /data/dicom_endpoint


Calgary receiver
++++++++++++++++

Calgary Swarm deployment
------------------------

#. Clone the unf `stack repository <https://gitlab.unf-montreal.ca/ni-dataops/stack.git>`_.

#. Move into the proper folder of the repository.

    .. code-block:: bash

        cd stack/storage_server

#. If you are using self signed certificates, switch into the selfsigned-certs branch and make sure that the storescp image was built including the selfsigned certificates.

#. Create the required secrets.

    .. code-block:: bash

        sudo docker secret create name-of-secret /path/to/private-secret-file

.. important:: 
   
   Make sure that the docker-compose file is pointing to those secrets for their use inside the container.

.. important::
   Constrain the service to the manager node using the Compose file.

      .. code-block:: yaml

         deploy:
           placement:
             constraints:
               - node.hostname == manager-node.ca



#. Run the docker command 

    .. code-block:: bash

        docker stack deploy --compose-file docker-compose.dicom-rcv.yml cpip

    .. important:: 

        Create each bind-mount source directory on the node that runs the service before deploying the stack.

#. If the service fails to start, inspect its tasks with ``docker stack ps --no-trunc cpip`` and then check the receiver service logs.

Calgary Compose deployment
--------------------------

In the Calgary C-PIP deployment, a StoreSCP container receives DICOM studies from the MRI scanner. The deployment configuration is in the Calgary GitLab repository.

#. First, make sure you have :ref:`docker and docker compose <dockerinstall>` installed.

#. Clone the `Calgary deployment repository <https://gitlab.com/cal_cpip/calgary-servers.git>`_. It contains the configuration, Dockerfiles, and Compose files.

   .. note:: 

      Some modifications have been made to this repository in order to function using ``self-signed certificates``.

#. In the sequoia folder of the repository you will find the docker compose file ``docker-compose_storescp_dev.yml``.

#. Check the following configuration files inside the ``calgary-servers/sequoia/storescp/`` folder:

   * storescp/exect_on_study_received.py
   * storescp/start.sh
   * storescp/unf_**.py
   * storescp/_vars.env

#. Finally, all you need to do is run the following command to spin up this container.

.. code-block:: bash

   sudo docker compose -f calgary-servers/sequoia/docker-compose_storescp_dev.yml up

