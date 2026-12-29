FROM quay.io/jupyter/pytorch-notebook:x86_64-cuda12-python-3.14.11@sha256:2a7472b27937edb6b49edaad021d389c689fe3dd3168f35b2476c3c02b519af6
LABEL IMAGE_NAME="pytorch-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
