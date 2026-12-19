FROM debian:13-slim@sha256:353279db7fe205451ab3aaf24621c31ce51c344b72fc8a1e9e8003dc03833747
LABEL IMAGE_NAME="ci-builder"

RUN apt-get update && apt-get install -y --no-install-recommends \
    git ca-certificates curl openssh-client \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -u 1000 -s /bin/bash runner

ENV HOME=/home/runner
USER 1000

WORKDIR /home/runner
