FROM docker:29.10.1@sha256:ba3c464db263a529ec4d41fe7249631ec4aeaf420d5f44ae5035f9cb6cb5b25a
LABEL IMAGE_NAME="docker-git"

RUN apk update \
    && apk add --no-cache git \
    && rm -rf /var/cache/apk/*