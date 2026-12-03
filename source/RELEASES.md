# Releases

## Deployment revisions

The deployment, container definitions, CI templates, and documentation have
separate Git histories. Before deploying from clean checkouts, record the
deployment commit, the `containers` checkout used to build the receiver, and
the `main` revisions that bootstrap uses for container images and CI templates.
Run these commands from the workspace used to deploy.

```text
git -C deployment rev-parse HEAD
git -C containers rev-parse HEAD
git -C containers rev-parse main
git -C ci-pipelines rev-parse main
```

For the Vagrant demo, record the documentation checkout and its pinned
submodule commits. Run `git rev-parse HEAD` and `git submodule status --recursive`
from the documentation checkout.

## Dataset releases

Study releases are recorded in the study's GitLab projects. Use the release
tag and the corresponding dataset notes for the exact revision, participants,
and sessions included. See [the dataset release workflow](USAGE.rst#dataset-release-workflow).

The historical `2025-alpha` notes mention an anatomical (`anat`) subdataset.
