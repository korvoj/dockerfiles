FROM quay.io/jupyter/minimal-notebook:python-3.14.11@sha256:58dcd752c50a80e07ba8cb40776062dd78d83ed18f35199203e3db17e5f09f67
LABEL IMAGE_NAME="minimal-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
