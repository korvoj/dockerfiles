FROM quay.io/jupyter/tensorflow-notebook:x86_64-cuda-python-3.14.7@sha256:b8574fab0b561689b9d005d1b1f89d55b09c45c6da0ba49abdd6b9ddca3c2b13
LABEL IMAGE_NAME="tensorflow-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"