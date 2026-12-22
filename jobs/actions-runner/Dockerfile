# syntax=docker/dockerfile:1
#
# actions-runner — execution image for the Forgejo "sync-and-check" workflow.
#
# FROM pwsh-slim, which already carries curl, wget, ca-certificates, PowerShell and the
# Pester, PSScriptAnalyzer and powershell-yaml modules the check and gate need. This
# layer adds only the remaining tooling, so the 6-hourly run never apt-installs or hits
# PSGallery at runtime (decision 6).

ARG BASE_TAG=latest
FROM ghcr.io/janrk/pwsh-slim:${BASE_TAG}

# OS tooling from Debian (git, openssh-client, skopeo, jq, rsync, bats) plus gh from
# GitHub's OFFICIAL apt repo. The community Debian `gh` package is deliberately NOT used:
# as of Nov 2025 it ships a broken 2.45.x/2.46.x built against deprecated GitHub APIs.
# openssh-client is required: the workflow authenticates the GitHub mirror push with an
# SSH deploy key (ssh-keyscan + `git clone git@github.com:...`). bats is the shell-script
# test runner for stage 4 of check/Invoke-Gate.ps1.
# libatomic1 is a runtime dependency of the nodejs.org Node.js binaries.
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        bats \
        git \
        jq \
        libatomic1 \
        openssh-client \
        rsync \
        skopeo; \
    install -d -m 0755 /etc/apt/keyrings; \
    wget -nv -O /etc/apt/keyrings/githubcli-archive-keyring.gpg \
        https://cli.github.com/packages/githubcli-archive-keyring.gpg; \
    chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg; \
    install -d -m 0755 /etc/apt/sources.list.d; \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
        > /etc/apt/sources.list.d/github-cli.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends gh; \
    apt-get purge -y --auto-remove; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*; \
    git --version; skopeo --version; gh --version; jq --version; rsync --version | head -n1; ssh -V; bats --version

# Node.js LTS from nodejs.org, not Debian's `nodejs`, which lags behind LTS. Renovate
# and the workflows' JavaScript actions run on it.
ARG NODE_VERSION
RUN set -eux; \
    [ -n "${NODE_VERSION}" ] || { echo "ERROR: NODE_VERSION build arg is required" >&2; exit 1; }; \
    node_version="v${NODE_VERSION#v}"; \
    arch="$(dpkg --print-architecture)"; \
    case "${arch}" in amd64) node_arch=x64 ;; arm64) node_arch=arm64 ;; *) echo "ERROR: unsupported Debian architecture: ${arch}" >&2; exit 1 ;; esac; \
    node_archive="node-${node_version}-linux-${node_arch}.tar.gz"; \
    node_url="https://nodejs.org/dist/${node_version}"; \
    curl -fsSL "${node_url}/${node_archive}" --output "/tmp/${node_archive}"; \
    curl -fsSL "${node_url}/SHASUMS256.txt" --output /tmp/node-SHASUMS256.txt; \
    grep -E "^[[:xdigit:]]{64}[[:space:]]+(\./)?${node_archive}$" /tmp/node-SHASUMS256.txt > /tmp/node.sha256; \
    test -s /tmp/node.sha256; \
    (cd /tmp && sha256sum --check node.sha256); \
    tar -xzf "/tmp/${node_archive}" --strip-components=1 --no-same-owner -C /usr/local; \
    rm -f /usr/local/CHANGELOG.md /usr/local/LICENSE /usr/local/README.md \
        "/tmp/${node_archive}" /tmp/node-SHASUMS256.txt /tmp/node.sha256; \
    [ "$(node --version)" = "${node_version}" ] || { echo "ERROR: expected Node.js ${node_version}, found $(node --version)" >&2; exit 1; }; \
    npm --version

# mikefarah's yq, for the gate: github/scripts/detect-jobs.sh shells out to `yq`, so its
# bats suite cannot run without it. Debian's `yq` package is the unrelated Python one,
# hence the release binary, verified against the release's own checksums.
ARG YQ_VERSION
RUN set -eux; \
    [ -n "${YQ_VERSION}" ] || { echo "ERROR: YQ_VERSION build arg is required" >&2; exit 1; }; \
    arch="$(dpkg --print-architecture)"; \
    yq_url="https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION#v}"; \
    curl -fsSL "${yq_url}/yq_linux_${arch}" --output "/tmp/yq_linux_${arch}"; \
    curl -fsSL "${yq_url}/checksums-bsd" --output /tmp/yq-checksums-bsd; \
    grep -E "^SHA256 \(yq_linux_${arch}\) = [[:xdigit:]]{64}$" /tmp/yq-checksums-bsd > /tmp/yq.sha256; \
    test -s /tmp/yq.sha256; \
    (cd /tmp && sha256sum --check yq.sha256); \
    install -m 0755 "/tmp/yq_linux_${arch}" /usr/local/bin/yq; \
    rm -f "/tmp/yq_linux_${arch}" /tmp/yq-checksums-bsd /tmp/yq.sha256; \
    yq --version

# Helm from get.helm.sh (its release binaries), checksum-verified. Helm is in the image
# tag, so a helm release rebuilds the image and keeps CI on the owner's local minor.
ARG HELM_VERSION
RUN set -eux; \
    [ -n "${HELM_VERSION}" ] || { echo "ERROR: HELM_VERSION build arg is required" >&2; exit 1; }; \
    helm_version="v${HELM_VERSION#v}"; \
    arch="$(dpkg --print-architecture)"; \
    case "${arch}" in amd64|arm64) helm_arch="${arch}" ;; *) echo "ERROR: unsupported Debian architecture: ${arch}" >&2; exit 1 ;; esac; \
    helm_archive="helm-${helm_version}-linux-${helm_arch}.tar.gz"; \
    curl -fsSL "https://get.helm.sh/${helm_archive}" --output "/tmp/${helm_archive}"; \
    curl -fsSL "https://get.helm.sh/${helm_archive}.sha256sum" --output /tmp/helm.sha256; \
    (cd /tmp && sha256sum --check helm.sha256); \
    mkdir -p /tmp/helm; \
    tar -xzf "/tmp/${helm_archive}" --strip-components=1 --no-same-owner -C /tmp/helm; \
    install -m 0755 /tmp/helm/helm /usr/local/bin/helm; \
    rm -rf /tmp/helm "/tmp/${helm_archive}" /tmp/helm.sha256; \
    helm version

# kubeconform validates rendered manifests offline against the baked schemas below.
ARG KUBECONFORM_VERSION
RUN set -eux; \
    [ -n "${KUBECONFORM_VERSION}" ] || { echo "ERROR: KUBECONFORM_VERSION build arg is required" >&2; exit 1; }; \
    arch="$(dpkg --print-architecture)"; \
    case "${arch}" in amd64|arm64) kc_arch="${arch}" ;; *) echo "ERROR: unsupported Debian architecture: ${arch}" >&2; exit 1 ;; esac; \
    kc_asset="kubeconform-linux-${kc_arch}.tar.gz"; \
    kc_url="https://github.com/yannh/kubeconform/releases/download/v${KUBECONFORM_VERSION#v}"; \
    curl -fsSL "${kc_url}/${kc_asset}" --output "/tmp/${kc_asset}"; \
    curl -fsSL "${kc_url}/CHECKSUMS" --output /tmp/kubeconform-CHECKSUMS; \
    grep -E "^[[:xdigit:]]{64}[[:space:]]+${kc_asset}$" /tmp/kubeconform-CHECKSUMS > /tmp/kubeconform.sha256; \
    test -s /tmp/kubeconform.sha256; \
    (cd /tmp && sha256sum --check kubeconform.sha256); \
    mkdir -p /tmp/kubeconform; \
    tar -xzf "/tmp/${kc_asset}" --no-same-owner -C /tmp/kubeconform; \
    install -m 0755 /tmp/kubeconform/kubeconform /usr/local/bin/kubeconform; \
    rm -rf /tmp/kubeconform "/tmp/${kc_asset}" /tmp/kubeconform-CHECKSUMS /tmp/kubeconform.sha256; \
    kubeconform -v

# Baked kubeconform schemas: only the Kubernetes version's -standalone-strict folder from
# yannh/kubernetes-json-schema, and a snapshot of datreeio's CRDs-catalog. Sparse clones
# keep the download small. The ENV locations are templates for `-schema-location`.
ARG K8S_VERSION
RUN set -eux; \
    [ -n "${K8S_VERSION}" ] || { echo "ERROR: K8S_VERSION build arg is required" >&2; exit 1; }; \
    k8s_version="v${K8S_VERSION#v}"; \
    schema_dir=/usr/local/share/kubeconform/schemas; \
    mkdir -p "${schema_dir}/kubernetes-json-schema"; \
    git clone --depth 1 --filter=blob:none --sparse \
        https://github.com/yannh/kubernetes-json-schema.git "${schema_dir}/kubernetes-json-schema"; \
    cd "${schema_dir}/kubernetes-json-schema"; \
    git sparse-checkout set --no-cone "/${k8s_version}-standalone-strict/*"; \
    test -d "${k8s_version}-standalone-strict"; \
    rm -rf .git; \
    find . -mindepth 1 -maxdepth 1 ! -name "${k8s_version}-standalone-strict" -exec rm -rf {} +; \
    git clone --depth 1 --filter=blob:none --sparse \
        https://github.com/datreeio/CRDs-catalog.git "${schema_dir}/crds-catalog"; \
    cd "${schema_dir}/crds-catalog"; \
    git sparse-checkout set --no-cone '/*'; \
    rm -rf .git; \
    find . -mindepth 1 -maxdepth 1 -type f -delete; \
    cd /; \
    test -f "${schema_dir}/kubernetes-json-schema/${k8s_version}-standalone-strict/deployment-apps-v1.json"; \
    test -f "${schema_dir}/crds-catalog/cert-manager.io/certificate_v1.json"; \
    du -sh "${schema_dir}"/*

ENV npm_config_update_notifier=false \
    KUBECONFORM_SCHEMA_DIR=/usr/local/share/kubeconform/schemas \
    KUBECONFORM_KUBERNETES_VERSION=${K8S_VERSION} \
    KUBECONFORM_K8S_SCHEMA_LOCATION=/usr/local/share/kubeconform/schemas/kubernetes-json-schema/v${K8S_VERSION}-standalone-strict/{{.ResourceKind}}{{.KindSuffix}}.json \
    KUBECONFORM_CRD_SCHEMA_LOCATION=/usr/local/share/kubeconform/schemas/crds-catalog/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json

# Renovate is installed at the newest release on each build (untagged source: no
# Renovate version in the tag, so it updates when something else rebuilds the image).
RUN set -eux; \
    npm install --global --no-audit --no-fund renovate; \
    npm cache clean --force; \
    rm -rf /root/.npm /root/.cache; \
    renovate --version
