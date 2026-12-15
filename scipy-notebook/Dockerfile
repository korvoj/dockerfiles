FROM quay.io/jupyter/scipy-notebook:python-3.14.11@sha256:d443003a44969426baa8f7cd04e5fd3d653889dd594fbb4fdb7b45d5d13871f2
LABEL IMAGE_NAME="scipy-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
