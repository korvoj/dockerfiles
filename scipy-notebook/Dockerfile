FROM quay.io/jupyter/scipy-notebook:python-3.14.10@sha256:335e171343034e5fcd477e03dde03aad5a56d3b1c84f49d457332a605bce29c9
LABEL IMAGE_NAME="scipy-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
