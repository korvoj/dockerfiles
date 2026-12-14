FROM quay.io/jupyter/minimal-notebook:python-3.14.11@sha256:d6348a178fc908d85aa7566fe73e799c5fffffa08b421c1e0afa234ead79ac08
LABEL IMAGE_NAME="minimal-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"
