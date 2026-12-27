FROM quay.io/jupyter/tensorflow-notebook:x86_64-cuda-python-3.14.7@sha256:783065bb2e872a957c6cb3184fc50b2690074bbb4296b1bb2562b099d6386a52
LABEL IMAGE_NAME="tensorflow-notebook"

# renovate: datasource=pypi depName=nbgitpuller versioning=pep440
ARG NBGITPULLER_VERSION=1.3.0
RUN pip install --no-cache-dir "nbgitpuller==${NBGITPULLER_VERSION}"

RUN jupyter server extension list 2>&1 | grep -q nbgitpuller \
    && echo "nbgitpuller extension registered"