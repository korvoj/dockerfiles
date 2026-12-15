FROM quay.io/jupyter/tensorflow-notebook:x86_64-cuda-python-3.14.7@sha256:a1da8862b9576f31734eb53c04e5ef52dc4a5604f8b5a7525e32a270df4fdb69
LABEL IMAGE_NAME="tensorflow-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"