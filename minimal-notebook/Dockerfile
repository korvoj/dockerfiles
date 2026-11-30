FROM quay.io/jupyter/minimal-notebook:python-3.13.18@sha256:b8a3e021c8ee93821c85a0701a0c761bb12221dea9d88a4f7c4cefb2c40ef292
LABEL IMAGE_NAME="minimal-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
