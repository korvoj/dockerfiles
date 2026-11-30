FROM quay.io/jupyter/datascience-notebook:python-3.13.18@sha256:c49c991b88d67a3ca07ed7e905fa42f4f22fb03fecb90cce82444c9a28e23f37
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
