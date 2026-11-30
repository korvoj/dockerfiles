FROM quay.io/jupyter/datascience-notebook:python-3.13.18@sha256:ede07633ab8fb6f0d4948085a5bb96f1436cba5bc8aa78b1ff27b2739e31e379
LABEL IMAGE_NAME="datascience-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
