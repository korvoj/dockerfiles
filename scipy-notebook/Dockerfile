FROM quay.io/jupyter/scipy-notebook:python-3.14.11@sha256:59a657e906c9ea8133c2f8cfd86d12978109ab0b2c964235deb3c7eff9a57d5f
LABEL IMAGE_NAME="scipy-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
