FROM quay.io/jupyter/datascience-notebook:python-3.14.11@sha256:19ec96212f99be984a6c97ef06a657bc198ce9d06f7fbf66876684b968952689
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
