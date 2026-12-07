FROM quay.io/jupyter/pytorch-notebook:x86_64-cuda12-python-3.14.10@sha256:e17eb939847a8a06b371c8f7390ac6a71f84d10adb16cde04ddb32b2ec8d3824
LABEL IMAGE_NAME="pytorch-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
