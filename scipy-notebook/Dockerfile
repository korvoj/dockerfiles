FROM quay.io/jupyter/scipy-notebook:python-3.14.10@sha256:f0e5673fea90aeef9e25b8740bca9966cc9e773eed171ff5c4bb27c4eb640f21
LABEL IMAGE_NAME="scipy-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
