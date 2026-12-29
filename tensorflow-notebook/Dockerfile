FROM quay.io/jupyter/tensorflow-notebook:x86_64-cuda-python-3.14.7@sha256:1d77e367a6f3ee32fd7dab5016c8518269c9bd794a0f64051bf77b937250f56a
LABEL IMAGE_NAME="tensorflow-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"