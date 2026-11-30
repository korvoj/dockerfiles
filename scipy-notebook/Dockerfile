FROM quay.io/jupyter/scipy-notebook:python-3.13.18@sha256:930631cbbdacb3e7e1dea72a28f20f694e641475534ebdf4a16964b62fcd562c
LABEL IMAGE_NAME="scipy-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
