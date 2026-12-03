FROM quay.io/jupyter/minimal-notebook:python-3.14.10@sha256:b152de085934a9216ae4577573c0f8f1e1e9524cf3a7b8791e516174e118d3e5
LABEL IMAGE_NAME="minimal-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
