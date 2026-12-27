FROM quay.io/jupyter/minimal-notebook:python-3.14.11@sha256:8ea867088f3ec42f9cbae8e6a0eadba319a2bebd9e58ec26bc87b4c6cccef7c1
LABEL IMAGE_NAME="minimal-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
