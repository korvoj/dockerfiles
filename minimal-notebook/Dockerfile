FROM quay.io/jupyter/minimal-notebook:python-3.14.11@sha256:3146adc11236d1f43d50bbe6d0a870b6ae9a237b7961121ff12bded1b476bdbd
LABEL IMAGE_NAME="minimal-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
