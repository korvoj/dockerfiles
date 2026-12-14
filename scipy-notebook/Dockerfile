FROM quay.io/jupyter/scipy-notebook:python-3.14.11@sha256:b3c10962478a8f68171b20580828397181f4a3f8fae945d5c94f9f1eb9ac1b01
LABEL IMAGE_NAME="scipy-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
