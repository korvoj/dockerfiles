FROM quay.io/jupyter/datascience-notebook:python-3.14.11@sha256:b564e18e9e96b9c85b73f0a7161437ecffb9bd093c77a013ec0fe917e5447704
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
