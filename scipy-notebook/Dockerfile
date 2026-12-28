FROM quay.io/jupyter/scipy-notebook:python-3.14.11@sha256:f280915fd3df699940065b80f30a474f8cf56c66baba9e3c48a0c98f090dec80
LABEL IMAGE_NAME="scipy-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
