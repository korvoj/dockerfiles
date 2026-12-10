FROM netboxcommunity/netbox:v4.7.7@sha256:2a402dc8cbe692b89eb778cfaf183cea349e222e5a96c3fbe809c2ef75e9aca7
LABEL IMAGE_NAME="netbox"
# renovate: datasource=github-releases depName=FlxPeters/netbox-plugin-prometheus-sd
ENV PROMETHEUS_NETBOX_PLUGIN_VERSION=v2.2.0
# renovate: datasource=github-releases depName=netboxlabs/netbox-custom-objects
ENV NETBOX_CUSTOM_OBJECTS_VERSION=v0.7.2

RUN /usr/local/bin/uv pip install --no-cache-dir \
  netbox-plugin-prometheus-sd==${PROMETHEUS_NETBOX_PLUGIN_VERSION} \
  netboxlabs-netbox-custom-objects==${NETBOX_CUSTOM_OBJECTS_VERSION}
