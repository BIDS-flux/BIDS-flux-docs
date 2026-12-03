Glossary
========

.. glossary::
   :sorted:

   AE title
      The DICOM Application Entity title used to identify a sender or receiver.
      The called AE title for the Compose receiver defaults to ``BIDSFLUX``.

   BIDS
      Brain Imaging Data Structure, a standard for organizing and describing
      neuroimaging datasets.

   BIDS App
      A containerized tool designed to process BIDS datasets.

   BIDS-flux
      Infrastructure for ingesting, organizing, processing, and sharing
      neuroimaging data.

   C-PIP
      Canadian Paediatric Imaging Platform, the research project that uses
      the C-PIP site deployment described in :doc:`OVERVIEW`.

   C-STORE
      The DICOM network operation a sender uses to transfer images to a receiver.

   Compose override
      An additional Compose file combined with ``compose.yaml`` to configure
      a deployment mode, such as local HTTPS.

   DataLad
      A tool for tracking datasets and processing provenance with Git and
      git-annex.

   DataLad dataset
      A Git repository managed by DataLad. It can track files and link other
      datasets as subdatasets.

   DICOM
      Digital Imaging and Communications in Medicine, the standard used
      for the source image files and their transfer from the scanner.

   FAIR
      Findable, Accessible, Interoperable, and Reusable principles for
      research data management.

   GitLab
      The service that hosts Git repositories, merge requests, and CI pipelines.

   GitLab Runner
      The service that executes GitLab CI jobs.

   git-annex
      A tool that tracks file content in Git and manages where copies of that
      content are stored.

   merge request
      A proposal in GitLab to merge one branch into another after review.

   MinIO
      S3-compatible object storage used by BIDS-flux for annexed content.

   MRI
      Magnetic resonance imaging.

   NIfTI
      Neuroimaging Informatics Technology Initiative file format for
      neuroimaging data. Compressed NIfTI files commonly end in ``.nii.gz``.

   repository
      A Git project that tracks revision history. A BIDS-flux deployment
      has repositories for application code, pipeline templates, and datasets.

   S3
      Amazon Simple Storage Service. MinIO implements the S3 API used by the
      stack to store and retrieve data objects.

   S3 endpoint
      The address clients use to connect to an S3-compatible API.
      The endpoint includes a hostname, protocol, and port.

   special remote
      A git-annex storage target. For an S3 special remote, the dataset's
      annex metadata records the endpoint, bucket, and object key prefix.

   study dataset
      The DataLad dataset that links a study's BIDS dataset and published
      derivative datasets in GitLab.
