Using BIDS-flux
===============

After deploying BIDS-flux, follow :doc:`TESTING_DEPLOYMENT` to verify that
the receiver, runner, and storage work together. This page describes how
operators and dataset maintainers work with an indexed study.

Data flow
---------

The scanner or test sender transfers images to the DICOM receiver. In the
single-host stack, DCMTK ``storescp`` listens for images and the Python
indexer processes a study after the configured idle interval. The indexer
archives the images, publishes the DataLad datasets to GitLab, and stores
the annexed content in S3-compatible storage.

.. _diagram:

.. mermaid::

   sequenceDiagram
     participant Sender as Scanner or test sender
     participant Receiver as DICOM receiver
     participant GitLab as GitLab study projects
     participant S3 as MinIO
     participant CI as GitLab CI jobs
     actor Maintainer as Dataset maintainer
     Sender->>Receiver: Send DICOM series
     Receiver->>S3: Upload the archive
     Receiver->>GitLab: Publish the session and register it in the DICOM study
     GitLab->>CI: Trigger HeuDiConv
     CI->>S3: Retrieve the archive and publish converted content
     CI->>GitLab: Open the conversion merge request
     CI->>GitLab: Add validation and quality reports
     Maintainer->>GitLab: Review and merge

Legacy deployments can route acquisition through Mercure. Use
:doc:`CONFIGURATION` for the Compose receiver settings or
:doc:`VAGRANT_DEPLOYMENT` for the pinned Swarm demo.

Study projects and DICOM metadata
---------------------------------

The default indexer uses ``ReferringPhysicianName`` and
``StudyDescription`` to form the study group path. It uses
``StudyInstanceUID`` to identify the individual session repository. By
default the session is registered under a name derived from ``PatientName``
in the DICOM study dataset. Participant and session IDs in converted BIDS
data are determined by the selected HeuDiConv heuristics.

For the bundled test series, the GitLab group is ``BIDSFlux/TEST``. It contains
these projects and subgroups.

.. code-block:: text

   BIDSFlux/TEST/
       TEST
       bids
       sourcedata/dicoms/study
       sourcedata/dicoms/<StudyInstanceUID>
       qc/mriqc
       derivatives/<configured workflow>

The study dataset ``TEST`` links the BIDS dataset and published derivative
datasets. The BIDS project links to the DICOM study at
``sourcedata/dicoms_<SITE_UID>``, for example
``sourcedata/dicoms_local``. The DICOM study in turn links to the
individual session projects.

Conversion and review
---------------------

When a new session is registered, the DICOM study pipeline triggers
HeuDiConv in the BIDS project. The conversion job starts from the BIDS
``base`` branch and publishes a ``convert/<session>`` branch. Review the
merge request to see which branch it targets.

The CI variable ``HEURISTICS_FILE`` selects a script from
``src/pipelines/mri/`` in the shared CI repository. The default is
``heuristics_cpip.py``. The heuristics extract sequence metadata, derive
participant and session IDs, and map series to BIDS paths.

The merge request can contain BIDS Validator results, Skullduggery defacing
reports, and MRIQC reports. Review validation feedback and inspect the
quality reports for the affected images before merging. MRIQC runs in the
study's ``qc/mriqc`` project when the configured rules match. Its report
artifacts are linked from the conversion merge request.

Pilot workflow
~~~~~~~~~~~~~~

The conversion job targets ``pilot`` when the **indexed session name**
contains ``pilot`` or ``dev``. Use that branch to review pilot data and
iterate on the acquisition protocol. Where configured, pilot jobs generate
protocol checks and preprocessing configuration. Review the resulting
configuration merge request before merging changes from ``config`` into
``base``.

Production workflow
~~~~~~~~~~~~~~~~~~~

Regular sessions target ``dev``. Review the conversion and quality checks
in the merge request and merge when the data is ready. Configured
preprocessing pipelines can run as reviewed data is added. The study's
``.derivatives`` file lists the configured downstream projects.

Dataset release workflow
~~~~~~~~~~~~~~~~~~~~~~~~

A dataset maintainer can create a release branch from ``dev``, review
dataset metadata and release contents, then merge the release into the
BIDS project's ``main`` and tag the selected revision. Coordinate sharing
through the project's access and release procedures. Deployments with
federation configured can publish eligible data to their configured
destination.

Maintain datasets and troubleshoot jobs
---------------------------------------

Use GitLab job traces to identify the stage that failed before retrying it.
Confirm that the upstream DICOM session, CI templates, credentials, and S3
endpoint are reachable. Fix the underlying issue, then retry the failed job
or its upstream trigger as appropriate. Check the conversion branch and
merge request for commits and files that the first attempt already
published.

For manual corrections, work on a review branch in a DataLad checkout.
Save the changes with a descriptive message, publish repository metadata
to GitLab, and use the study's configured storage remotes for new annexed
content. Review the resulting diff and rerun the applicable BIDS checks
before merging.

Access datasets
---------------

Use an account that can read the relevant GitLab projects and an S3
credential with permission to read the corresponding annexed files.
GitLab stores repository history and the dataset links. MinIO stores
annexed objects such as DICOM archives and NIfTI files. GitLab project
membership and S3 permissions are managed separately.
`GitLab roles and permissions <https://docs.gitlab.com/user/permissions/>`_

Copy the clone URL from the applicable GitLab project. Use the deployment's
configured S3 endpoint and client certificate trust when downloading
content. Follow :doc:`TESTING_DEPLOYMENT` for a fresh DataLad clone, recursive
source links, and example downloads from a DICOM session and BIDS dataset.
