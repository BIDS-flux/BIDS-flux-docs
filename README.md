# BIDS-flux documentation

BIDS-flux manages neuroimaging data and automates processing with BIDS,
DataLad, GitLab, and MinIO. The published guides are available on
[Read the Docs](https://bids-flux-docs.readthedocs.io/en/latest/).

Start with [Startup requirements](source/STARTUP_REQUIREMENTS.rst) for software
installation and repository checkout.

## Choose a deployment

- [Single-host Docker Compose](source/COMPOSE_DEPLOYMENT.rst) runs the DICOM-to-BIDS workflow on one Docker host.
- [Public HTTPS with Let's Encrypt](source/PUBLIC_HTTPS.rst) adds certificates for GitLab and MinIO on a domain you control.
- [Let’s Encrypt for a public IPv4 address](source/PUBLIC_IP_HTTPS.rst) uses a public IP for GitLab and a DNS alias for MinIO.
- [HTTPS with certificates from your IT team](source/PRIVATE_HTTPS.rst) serves the stack over a private network or VPN.
- [Two-node Swarm demo with Vagrant and pyinfra](source/VAGRANT_DEPLOYMENT.rst) reproduces the Calgary data and processing servers on a Linux host.

The [legacy manual Swarm guide](source/INSTALLATION.rst) records the earlier
installation steps. The documentation was adapted from the
[Courtois NeuroMod documentation](https://docs.cneuromod.ca/en/latest/).

[Testing the deployment](source/TESTING_DEPLOYMENT.rst) covers test DICOM ingestion,
pipeline checks, and downloading annexed files from a fresh client clone.

## Build the documentation locally

Install Python 3.12. From the repository root, run the following in a
Linux or macOS shell or in Windows PowerShell. On systems where Python is
installed as `python3`, substitute that command for `python`.

```sh
python -m pip install -r requirements.txt
python -m sphinx -b html source build/html
```

Open `build/html/index.html` in your browser. Start with
[`source/index.rst`](source/index.rst) to update navigation and
[`source/OVERVIEW.rst`](source/OVERVIEW.rst) to edit the homepage.
