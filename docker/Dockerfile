FROM docker:29.10.2@sha256:13e787938caa6db4659ffe840640dddf1c406e2cff139d315df75c3407345ca5
LABEL IMAGE_NAME="docker-git"

RUN apk update \
    && apk add --no-cache git \
    && rm -rf /var/cache/apk/*