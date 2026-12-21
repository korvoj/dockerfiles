FROM debian:13-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
LABEL IMAGE_NAME="infisical-client"

RUN apt-get update && apt-get install -y curl coreutils

RUN curl -1sLf 'https://artifacts-cli.infisical.com/setup.deb.sh' | bash

RUN apt-get update && apt-get install -y infisical && apt-get clean && rm -rf /var/lib/apt/lists/* && useradd -m infisical-client

USER infisical-client

CMD ["tail", "-f", "/dev/null"]

