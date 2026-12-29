FROM quay.io/jupyter/scipy-notebook:python-3.14.11@sha256:c5cdf01d7c38c4b9aa4dc3e54055eaba348eacecbfb24115b3cdf981e45364ef
LABEL IMAGE_NAME="scipy-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
