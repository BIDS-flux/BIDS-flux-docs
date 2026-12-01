.. _software-stack-deployment:

Legacy manual Swarm deployment
==============================

This page preserves the historical manual Swarm and centralized infrastructure instructions.
Some filenames and provisioning scripts refer to earlier stack branches. Check them
against the specific revision before using the examples.

For the current one-host workflow, follow :doc:`COMPOSE_DEPLOYMENT`.
For the pinned two-node Calgary deployment, follow :doc:`VAGRANT_DEPLOYMENT`.

Run the server commands below on Linux. From macOS Terminal or Windows
PowerShell with OpenSSH, connect to the Linux machine with
``ssh operator@linux-host`` and run the commands in the remote shell.

.. note:: 

    The centralized infrastructure is not required for the local infrastructure to work, but it is recommended for larger projects with multiple sites and a large amount of data.

Prerequisites
^^^^^^^^^^^^^

As explained in the :ref:`hardware requirements <hardware-requirements>` section, the BIDS-flux infrastructure recommends using two local servers and one centralized server to ensure secure and efficient functionality. One server should have ample storage and moderate compute power, while the other should have limited storage but high computational power. The centralized server should have robust storage and sufficient computational power to handle data from all sites.

The servers use `Docker <https://docs.docker.com/>`_ and `Docker Swarm mode <https://docs.docker.com/engine/swarm/swarm-mode/>`_ for the stack. Mercure uses `Docker Compose <https://docs.docker.com/compose/>`_. The commands below assume you can run Docker with ``sudo``. DataLad uses Git and Git-annex to manage and version data.

Install Docker on all servers/VMs by following the official Docker documentation for your specific Linux distribution: `install docker <https://docs.docker.com/engine/install/ubuntu/>`_ and `docker compose <https://docs.docker.com/compose/install/linux/>`_. You can verify the installation with the following command:

.. code-block:: bash

    sudo docker --version
    sudo docker run hello-world

Install DataLad on the servers by following the `DataLad installation guide <https://handbook.datalad.org/en/latest/intro/installation.html>`_. Verify that DataLad, Git, and Git-annex are available.

.. code-block:: bash

    datalad --version
    git --version
    git annex version

Local Infrastructure
^^^^^^^^^^^^^^^^^^^^

Each local server/VM will need to have docker engine running which we will use to initialize a docker swarm. The recommended breakdown is to use two servers and divide the services as follows:

   #. Data Server:

        a. GitLab  
        b. GitLab - Runner (Docker-in-Docker)  
        c. MinIO  
        d. Mercure / StoreSCP

   #. Processing Server:

        a. GitLab Runner

#. Initialize the Docker Swarm manager on the data server. Use its IP address on the network shared by both servers.

    .. code:: bash

        sudo docker swarm init --advertise-addr <data-server-ip>

    Docker prints the worker join command. Use its token for the next step.

    .. warning::
        
        Be aware of the issues with docker swarm in a `VMWare virtual machine <https://portal.portainer.io/knowledge/known-issues-with-vmware>`_.

    .. note:: 

        Make sure that your network is configured correctly and that the ``data`` and ``processing servers/VMs`` can communicate with each other on the required ports by docker https://docs.docker.com/engine/swarm/swarm-tutorial/#open-protocols-and-ports-between-the-hosts.


#. Join the processing server to the swarm using the command printed by the manager.

    .. code:: bash

        sudo docker swarm join --token <worker-join-token> <data-server-ip>:2377

#. Create the attachable overlay network on the Swarm manager so the services can communicate across both servers.

    .. code:: bash

        sudo docker network create --driver overlay --attachable BIDS-flux-net


#. Once you have Docker, Git installed, and the docker swarm configured, you can start deploying the services. You will need to clone the software stack git repository which contains the docker-compose yaml files to deploy the services into the manager node in this case this will be the ``data server``.

    .. code-block:: bash

        git clone https://gitlab.unf-montreal.ca/bids-flux/local-stack.git

    .. note:: 

        You can also clone the following repositories to keep your repositories up to date with following releases:

            .. code-block:: bash

                git clone https://gitlab.unf-montreal.ca/bids-flux/containers.git
                git clone https://gitlab.unf-montreal.ca/bids-flux/ci-pipelines.git


#. The deployment of the services will be mostly automatic, nevertheless, there will still be some manual configurations that will require careful attention to detail.

Configuration Stage 1
~~~~~~~~~~~~~~~~~~~~~

#. Change directory into the ``local-stack`` cloned repository and follow the next steps.

    .. code-block:: bash
        
        cd local-stack


#. The ``.env`` file will need to be set up with the proper `DOMAIN_NAME` of the Docker Swarm nodes where the individual services will be deployed. Once again, for BIDS-flux, the recommended breakdown is:

    Data Server: GitLab, GitLab - Runner (Docker-in-Docker), MinIO, Mercure / StoreSCP

    Processing Server: GitLab Runner

    This is an example of what the ``.env`` file should look like:

    .. code-block:: bash

        # This is an example of what you will want to configure
        DOMAIN_NAME=data-server.org
        DICOM_ENDPOINT_HOST=data-server.org
        GITLAB_HOST=data-server.org
        STORAGE_SERVER_HOST=data-server.org
        PROC_SERVER_HOST=proc-server.org

#. Set the host directories in ``.env`` to control where the services store their data.

    .. code-block:: bash

        GITLAB_HOME=/srv/gitlab
        MERCURE_BASE=/opt/mercure
        MINIO_HOME=/mnt/minio-disks

    .. warning:: 

        Create the bind-mount directories on the nodes where the corresponding services will run before deploying the stack.

#. If you are using the recommended Mercure, you will require to configure some fields of the ``config/mercure-conf/default_mercure.json`` to: 

    #. The `Modules` field in the json file to properly point to the dicom-indexer image.
    #. The `environment variables` to be used for this containers. 
    #. The `docker arguments` including the docker command to run. 
    #. Any necessary directory bindings for this container.

    .. note::

        You can update these settings in the Mercure interface after installation.
        
    .. note::

        Mercure has a separate Compose file. Deploy it during :ref:`local-stack-deployment-stage2`.

.. _local-stack-deployment-stage1:

Stack Deployment Stage 1
~~~~~~~~~~~~~~~~~~~~~~~~

#. From the ``local-stack`` checkout on the Swarm manager, create the secrets for the services.

    .. code-block:: bash
        
        bash deploy/generate_secrets.sh

    The script creates the storage secrets and a placeholder receiver token. For a new swarm, create the external ``gitlab_root_password`` secret separately from a private file containing the password you want to use.

    .. code-block:: bash

        sudo docker secret create gitlab_root_password /path/to/private-password-file

    .. important::

        The secrets will only be displayed once so make sure to store them in a safe place.

#. Export the settings from ``.env`` before deploying. ``docker stack deploy`` reads settings from its environment. Keep that environment available for the stage-two deployment.

    .. code-block:: bash
        
        set -a
        . ./.env
        set +a
        sudo -E docker stack deploy -c BIDSflux_stack.yml BIDSflux

    .. note::

        It takes some time to finish up downloading the images and deploying the services.

    You can confirm the docker stack initialization by checking the individual services.

    .. code-block:: bash

        sudo docker stack services BIDSflux

    This should return some information of the deployment status, for example, the gitlab service.

    .. code-block:: bash

        ID             NAME                      MODE         REPLICAS   IMAGE                                                                             PORTS
        jhyou70vh0zz   BIDSflux_gitlab               replicated   1/1        gitlab/gitlab-ee:17.7.1-ee.0                                                      *:80->80/tcp, *:222->22/tcp, *:443->443/tcp, *:5050->5050/tcp

    What we care about the most is the `REPLICAS` as it tells us how many of the asked deployments are successfully up and running. You can also run the following command to get the service logs.

    .. code-block:: bash

        sudo docker service logs BIDSflux_gitlab

    .. note::

        If you see ``REPLICAS`` as ``0/1`` this means that your deployment is ongoing or that there was an error with the deployment. If you encounter issues make sure that the Docker Swarm ports are open between the servers/VMs, and that the directories specified in the ``.env`` file exist. You can get more information using the following command.

        .. code-block:: bash

            sudo docker stack ps --no-trunc BIDSflux

#.  You now should have all BIDSflux services running with 1/1 replicas, so, it is time to move to the next configuration stage.

.. _local-configuration-stage2:

Configuration Stage 2
~~~~~~~~~~~~~~~~~~~~~

#. If you selected Mercure, run ``mercure-setup.sh`` to create its directories and set their ownership and permissions.

    .. code-block:: bash

        bash mercure-setup.sh

#. Sign in to GitLab as ``root`` and create a personal access token for the provisioning scripts. Open the GitLab URL configured for your deployment.

    .. code-block:: bash

        https://gitlab.<DOMAIN_NAME>


    You will need to log in using the following credentials:

    .. code-block:: bash

        username: root
        password: <gitlab_root_password> #as it was created using the deploy/generate_secrets.sh script

    Once you are logged in, go to the settings and create a new `personal access token <https://docs.gitlab.com/user/profile/personal_access_tokens/#create-a-personal-access-token>`_. Make sure to select the following scopes:

    .. code-block:: bash

        api
        create_runner
        read_user
        read_repository
        write_repository
        read_registry
        write_registry
        read_package
        write_package
        admin_mode


#. Run ``deploy/runner_registration.py`` and ``deploy/init_ni-dataops.py`` to register the runners, provision the users and tokens, set CI/CD variables, and import the BIDS-flux repositories.

    #. Export ``GITLAB_TOKEN`` with the root personal access token you just created. Set ``BOT_EMAIL_DOMAIN`` to the email domain for the bot accounts, and confirm that ``GITLAB_SERVER`` and ``GITLAB_REGISTRY`` point to your GitLab instance and registry.

    .. important::

        If you do not have python installed, you must install it using the appropriate packages for your linux distribution.

    #. Create a python environment to install the required python packages to complete the configuration using the ``deploy/python-env.txt`` file. You can do this using the following command:

    .. code-block:: bash

        python3 -m venv --system-site-packages /path/to/specific/directory/env
        source /path/to/specific/directory/env/bin/activate
        pip install -r deploy/python-env.txt

    #. Figure out what are the docker containers that are running the gitlab runners so we can use this information to register the correct runners in the correct servers. The `dind runner` will be running in the data server and the `proc runners` will be running in the processing server.

        .. code-block:: bash

            sudo docker ps | grep gitlab-runner

    #. Register the Docker-in-Docker image builder on the data server. Register the untagged, BIDS, and processing runners on the processing server. Replace each example container name with the name returned by ``docker ps`` on that server.

        .. code-block:: bash

            python deploy/runner_registration.py ~/.docker/config.json deploy/runner_configuration.json BIDSflux_gitlab-runner.x

            python deploy/runner_registration.py ~/.docker/config.json deploy/dind_runner_configuration.json BIDSflux_gitlab-runner-dind.x

        Verify runner registration in the GitLab Admin area.
        
        #. On the left sidebar, at the bottom, select **Admin**.
        #. Select **CI/CD** > **Runners**.

        You should see something like this:

        .. image:: img/runners.png
            :width: 600px

    #. After registering the runners, provision the local GitLab instance. The script prints ``DICOM_API_TOKEN`` for the receiver to push datasets and ``BIDS_API_TOKEN`` for the CI pipelines.

        .. code-block:: bash

            python deploy/init_ni-dataops.py --ci_config_path deploy/ci_variables.json

        .. important:: 

            Make sure that you safely store the ``BIDS_API_TOKEN`` and the ``DICOM_API_TOKEN`` as you will require them for the next steps.

#. If you selected the DCMTK receiver, configure these settings in ``.env``.

    .. code-block:: bash

        GITLAB_REGISTRY_PATH=registry.gitlab.${DOMAIN_NAME}/ni-dataops/containers
        S3_URL_PATTERN="s3://s3.${DOMAIN_NAME}/test.{ReferringPhysicianName}.{StudyDescriptionPath[1]}.dicoms"
        GITLAB_INDEXER_GROUP_TEMPLATE="{ReferringPhysicianName}/{StudyDescriptionPath[1]}"

    Use the same DICOM placeholders in the group template and the S3 bucket
    pattern. Set ``STORESCP_AET`` and ``STORESCP_PORT`` to match the sender.
    Verify that the ``dicom_indexer`` image is available in the configured
    registry, then follow :ref:`storescp` to enable the receiver service.

.. _local-stack-deployment-stage2:

Stack Deployment Stage 2
~~~~~~~~~~~~~~~~~~~~~~~~

#. As promised you can now deploy `Mercure` and you can do so with a simple command.

    .. code-block:: bash

        sudo docker compose -f docker-compose-mercure.yml up -d

    Open ``http://<DOMAIN_NAME>:8000`` to check the Mercure services and their logs.

    .. image:: img/mercure-gui.png
        :width: 600px

    You will need to login using the default credentials:

    .. code-block:: bash

        username: admin
        password: router

    You can always change the login credentials in the GUI settings.

    .. note:: 

        Alternatibly, you can check if the mercure services are running check the logs running:

        .. code-block:: bash

            sudo docker ps --filter name=mercure
            sudo docker logs mercure-receiver-1
            sudo docker logs mercure-dispatcher-1
            sudo docker logs mercure-cleaner-1
            sudo docker logs mercure-router-1

        .. note::

            Refer to the `Mercure documentation <https://mercure-imaging.org/docs/>`_ for more information on how to configure the mercure services and troubleshooting.


    In the GUI, you will be able to see the status of the services, logs, and configure the routing/processing of DICOMS. Which brings us to the next step. 
    
    Configure the DICOM receiver rules to properly route/process the received DICOMS.

    Navigate to the ``Settings`` tab and go to the ``Rules`` section. Here you will be able to configure the rules filtering based on the DICOM tags available. ``Mercure`` is very powerful and flexible. You can configure `actions` to re-route the received DICOMS to another DICOM service, to process the DICOMS, or to do both. The rules can be based on individual MRI series or based on the study (complete set of series in an MRI visit with the same StudyInstanceUID) completion, and how to define series/study completion is also flexible. You can define the study/series completion rules based on the time after the last DICOM transfer, or based on the received series in case of the study-wide actions.

    Let's go through the configuration rules of the pre-configured rule.
    
    .. image:: img/mercure-rules.png
        :width: 600px

    #. In the selection rule we will indicate what DICOMS will trigger this rule. In our case all dicoms which have the ``Modality`` tag set to ``MR``. This means that all the DICOMS that are received with these tags will trigger this rule.
    #. The trigger is set to ``Completed Study``. This means that when all the series of the study are received this will trigger the action.
    #. The action is set as ``Process Only``. This means that when the the completion criteria is met we will proceed to process the data.
    #. The ``Completion Criteria`` is set to ``Listed Series Received``. This means that when the expected series have been received the action will be triggered. In our case we have an example of two series which's SeriesDescription is `'MRSI' and 'STAGE_preproc'`
    #. You can also Force an action if the completion criteria is not met. This means that even if the expected series are not received, you can decide what action to perform with the data.

    The next configuration needed is the ``Mercure Modules`` which are docker images that will be used to process the data received. 

    .. image:: img/mercure-modules.png
        :width: 600px 

    .. note::

        The imaged built for the dicom-indexer module would have been created when we ran the ``deploy/init_ni-dataops.py`` script.

    You can edit this module to better suit the needs for your project.

    .. image:: img/mercure-modules2.png
        :width: 600px 

    #. Docker Tag: registry.DOMAIN_NAME_PLACEHOLDER/ni-dataops/containers/dicom_indexer:latest is the name of the docker image that was build in consecuence to the creation of the ``containers`` repository in Gitlab. Make sure to change the DOMAIN_NAME_PLACEHOLDER to the correct domain name.
    
    #. Environment Variables for the jobs to run whenever the module is triggered. These variables will be passed to the docker container when it is run. You can add any environment variable you want to pass to the container.
        
        .. code-block:: json

            {
                "CI_SERVER_HOST": "gitlab.DOMAIN_NAME_PLACEHOLDER",
                "GITLAB_BOT_USERNAME": "bids_bot",
                "GITLAB_BOT_EMAIL": "bids_bot@DOMAIN_NAME_PLACEHOLDER",
                "GITLAB_TOKEN": "GITLAB_TOKEN_PLACEHOLDER",
                "AWS_ACCESS_KEY_ID": "AWS_ACCESS_KEY_ID_PLACEHOLDER",
                "AWS_SECRET_ACCESS_KEY": "AWS_SECRET_ACCESS_KEY_PLACEHOLDER",
                "S3_URL_PATTERN": "s3://s3.DOMAIN_NAME_PLACEHOLDER/test.{ReferringPhysicianName}.{StudyDescription}.dicoms",
                "GITLAB_INDEXER_GROUP_TEMPLATE": "{ReferringPhysicianName}/{StudyDescription}",
                "GIT_SSH_PORT": 222,
                "DEBUG": false
            }

        #. CI_SERVER_HOST: The URL of the GitLab instance where the data will be pushed. Make sure to change the DOMAIN_NAME_PLACEHOLDER to the correct domain name.
        #. GITLAB_BOT_USERNAME: The username of the GitLab bot which should also be given access to the data being pushed. Make sure to change the DOMAIN_NAME_PLACEHOLDER to the correct domain name.
        #. GITLAB_BOT_EMAIL: The email of the GitLab bot which should also be given access to the data being pushed.
        #. GITLAB_TOKEN: The token of the GitLab bot which will be used to push the data ``dicom_bot``. This token was created when we ran the ``deploy/init_ni-dataops.py`` script. You were asked to safely store this token :ref:`local-configuration-stage2`.
        #. AWS_ACCESS_KEY_ID: The AWS access key ID for the S3 bucket where the data will be pushed. You were asked to safely store this token :ref:`local-stack-deployment-stage1` under ``s3_id``.
        #. AWS_SECRET_ACCESS_KEY: The AWS secret access key for the S3 bucket where the data will be pushed. You were asked to safely store this token :ref:`local-stack-deployment-stage1` under ``s3_secret``.
        #. S3_URL_PATTERN: The URL pattern for the S3 bucket where the data will be pushed to in ``MinIO``. Ideally the information used here should match the one used in the ``GITLAB_INDEXER_GROUP_TEMPLATE``.
        #. GITLAB_INDEXER_GROUP_TEMPLATE: The template for the GitLab group where the data will be pushed. This should be the same as the one used in the ``S3_URL_PATTERN``.
        #. GIT_SSH_PORT: The port used to connect to the GitLab instance. This should be the same as the one used in the ``.env`` file.
        #. DEBUG: Set to true if you want to see the logs of the module when it is run. This is useful for debugging purposes.

#. For ``storescp``, deploy the updated ``BIDSflux_stack.yml`` from the Swarm manager. Export the updated ``.env`` settings and sign in to the GitLab Registry using the same Docker account that runs the deployment command.

    .. code-block:: bash
        
        set -a
        . ./.env
        set +a
        sudo -E docker stack deploy --with-registry-auth -c BIDSflux_stack.yml BIDSflux


Centralized Infrastructure
^^^^^^^^^^^^^^^^^^^^^^^^^^
