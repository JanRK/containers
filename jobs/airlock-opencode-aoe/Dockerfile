ARG BASE_TAG=latest
FROM ghcr.io/janrk/airlock-opencode-core:${BASE_TAG}

ARG AOE_VERSION

RUN set -eux; \
    [ -n "${AOE_VERSION}" ] || { echo "ERROR: AOE_VERSION build arg is required" >&2; exit 1; }; \
    aoe_version="${AOE_VERSION#v}"; \
    dpkg --compare-versions "${aoe_version}" ge 1.22.0 || { echo "ERROR: Agent of Empires 1.22.0 or later is required, found ${aoe_version}" >&2; exit 1; }; \
    aoe_url="https://github.com/agent-of-empires/agent-of-empires/releases/download/v${aoe_version}"; \
    curl -fsSL "${aoe_url}/aoe-linux-amd64.tar.gz" --output /tmp/aoe-linux-amd64.tar.gz; \
    curl -fsSL "${aoe_url}/aoe-linux-amd64.tar.gz.sha256" --output /tmp/aoe-linux-amd64.tar.gz.sha256; \
    (cd /tmp && sha256sum --check aoe-linux-amd64.tar.gz.sha256); \
    tar -xzf /tmp/aoe-linux-amd64.tar.gz -C /tmp aoe-linux-amd64; \
    install -m 0755 /tmp/aoe-linux-amd64 /usr/local/bin/aoe; \
    rm -rf /tmp/aoe-linux-amd64 /tmp/aoe-linux-amd64.tar.gz /tmp/aoe-linux-amd64.tar.gz.sha256

CMD ["aoe", "serve"]
