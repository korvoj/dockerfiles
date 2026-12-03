FROM quay.io/jupyter/datascience-notebook:python-3.14.10@sha256:9b63d7815b46b74a90ace224a25eec74007d9eb1710b934bc01b490c1b156c5e
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
