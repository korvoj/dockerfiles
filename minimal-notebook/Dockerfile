FROM quay.io/jupyter/minimal-notebook:python-3.14.11@sha256:cea7aab92bb590ac91ada5ac69cac01dd8b34b1ab1c31b9efe54277ee4b1f735
LABEL IMAGE_NAME="minimal-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
