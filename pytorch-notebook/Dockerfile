FROM quay.io/jupyter/pytorch-notebook:x86_64-cuda12-python-3.14.11@sha256:9dfb6efdfc80ba093f604447cd68d589ae79314631004e09252328cd900f8063
LABEL IMAGE_NAME="pytorch-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
