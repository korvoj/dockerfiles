FROM quay.io/jupyter/datascience-notebook:python-3.14.11@sha256:39bb6bb941c7de49ae0c7a2bb33c99a60590215efc1cb9b3d59114e057c56d67
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
