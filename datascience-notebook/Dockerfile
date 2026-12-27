FROM quay.io/jupyter/datascience-notebook:python-3.14.11@sha256:5216a397ecb1854ec7c585f80a605224d1783ee974c0eca4c8f11ed8f5c049f4
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
