FROM quay.io/jupyter/tensorflow-notebook:x86_64-cuda-python-3.13.18@sha256:f88e337807c1a380dcef26bb176890643f7f8e9fd5707b91e0b7d23e3bc7e597
LABEL IMAGE_NAME="tensorflow-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"