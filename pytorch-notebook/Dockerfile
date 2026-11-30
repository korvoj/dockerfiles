FROM quay.io/jupyter/pytorch-notebook:x86_64-cuda12-python-3.13.18@sha256:3c092b22a9b70398d44130f5211bca17c9d77d4b8ff5cf541dac3d74494ecab9
LABEL IMAGE_NAME="pytorch-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
