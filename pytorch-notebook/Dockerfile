FROM quay.io/jupyter/pytorch-notebook:x86_64-cuda12-python-3.14.10@sha256:6bcb209f19618f2d113279bc115f0d0b518529101f99440312ccb9b7838ac37b
LABEL IMAGE_NAME="pytorch-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
