FROM quay.io/jupyter/datascience-notebook:python-3.14.10@sha256:6d96950fea138c48cf72ab09612ef401ada3a042fe27498f560f66615ff6a3b1
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
