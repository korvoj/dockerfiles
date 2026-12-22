FROM quay.io/jupyter/pytorch-notebook:x86_64-cuda12-python-3.14.11@sha256:7d204b3340ea4ce596056067bc7da1d0ee4e23859d4a74926b432062e859b70b
LABEL IMAGE_NAME="pytorch-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
