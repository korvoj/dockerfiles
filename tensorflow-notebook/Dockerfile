FROM quay.io/jupyter/tensorflow-notebook:x86_64-cuda-python-3.14.7@sha256:b121d365a380761835cda0898a1feb138e785f71ba9e2fb078ccd8de8f1833b1
LABEL IMAGE_NAME="tensorflow-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"