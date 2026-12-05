ARG BASE_TAG=latest
FROM ghcr.io/janrk/airlock-opencode-core:${BASE_TAG}

# T3 Code's preview-browser libraries, copied from T3 v0.1.13's DEBIAN_PACKAGES (where it gives two
# names, Trixie uses the first), plus fonts. Recheck the list whenever the T3 version moves:
#   grep -a -A20 'DEBIAN_PACKAGES = \[' t3
# No Chrome and no `t3 browser setup`: T3 downloads chrome-headless-shell itself on the first preview.
RUN set -eux; \
    apt-get update; \
    apt-get install --yes --no-install-recommends \
        libnss3 libglib2.0-0t64 libatk1.0-0t64 libatk-bridge2.0-0t64 libatspi2.0-0t64 libdbus-1-3 \
        libx11-6 libxcb1 libxcomposite1 libxdamage1 libxext6 libxfixes3 libxrandr2 libxkbcommon0 \
        libgbm1 libasound2t64 libexpat1 \
        fontconfig fonts-liberation; \
    rm -rf /var/lib/apt/lists/*

# T3CODE_TELEMETRY_ENABLED: no product telemetry, on top of the base's DO_NOT_TRACK.
ENV T3CODE_TELEMETRY_ENABLED=false

ARG T3_VERSION

# The release is a directory, not one binary: t3 finds client/, lib/, node_modules/ and
# resource-monitor/ beside its real path, which a symlink on PATH resolves to.
RUN set -eux; \
    [ -n "${T3_VERSION}" ] || { echo "ERROR: T3_VERSION build arg is required" >&2; exit 1; }; \
    t3_version="${T3_VERSION#v}"; \
    printf '%s\n' "${t3_version}" | grep -Eqx '[0-9]+\.[0-9]+\.[0-9]+' \
        || { echo "ERROR: T3 Code needs a stable X.Y.Z release, found ${t3_version}" >&2; exit 1; }; \
    dpkg --compare-versions "${t3_version}" ge 0.1.13 || { echo "ERROR: T3 Code 0.1.13 or later is required, found ${t3_version}" >&2; exit 1; }; \
    t3_dir="t3-${t3_version}-linux-x64"; \
    t3_archive="${t3_dir}.tar.gz"; \
    t3_url="https://github.com/pingdotgg/t3code/releases/download/v${t3_version}"; \
    curl -fsSL "${t3_url}/${t3_archive}" --output "/tmp/${t3_archive}"; \
    curl -fsSL "${t3_url}/SHA256SUMS" --output /tmp/t3-SHA256SUMS; \
    grep -E "^[[:xdigit:]]{64}[[:space:]]+(\./)?${t3_archive}$" /tmp/t3-SHA256SUMS > /tmp/t3.sha256 \
        || { echo "ERROR: SHA256SUMS of T3 Code v${t3_version} has no line for ${t3_archive}" >&2; exit 1; }; \
    (cd /tmp && sha256sum --check t3.sha256); \
    mkdir -p /opt/t3; \
    tar -xzf "/tmp/${t3_archive}" --no-same-owner --strip-components=1 -C /opt/t3 "${t3_dir}/"; \
    test -x /opt/t3/t3; \
    printf '%s\n' "${t3_version}" > /opt/t3/VERSION; \
    ln -s /opt/t3/t3 /usr/local/bin/t3; \
    rm -f "/tmp/${t3_archive}" /tmp/t3-SHA256SUMS /tmp/t3.sha256
