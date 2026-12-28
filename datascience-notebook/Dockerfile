FROM quay.io/jupyter/datascience-notebook:python-3.14.11@sha256:16cb77f283421adbb57dde3f9b5ab9a19ebead62812c23500dba3699ac7fa167
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
