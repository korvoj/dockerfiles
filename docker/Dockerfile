FROM docker:29.10.2@sha256:ff6bd2b68a433ad63bb88db1db2087d0e6d1a5a913b3ca42dfe3cb3bd6475881
LABEL IMAGE_NAME="docker-git"

RUN apk update \
    && apk add --no-cache git \
    && rm -rf /var/cache/apk/*