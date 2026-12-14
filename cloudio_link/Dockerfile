# https://developers.home-assistant.io/docs/add-ons/configuration#add-on-dockerfile
ARG BUILD_FROM=ghcr.io/home-assistant/base:3.23
FROM ${BUILD_FROM}

ARG TARGETARCH
ARG BUILD_ARCH
ARG FRP_VERSION=0.72.0

# frpc (tunnel client), busybox httpd (ingress page), qrencode (QR code), jq
RUN \
    apk add --no-cache busybox-extras jq libqrencode-tools \
    && arch="${TARGETARCH:-${BUILD_ARCH:-$(uname -m)}}" \
    && case "${arch}" in \
        amd64|x86_64) frp_arch="amd64"; frp_sha="daf719b32ca2778770bb92955e231a07414d754378b9af328aa2642862479804" ;; \
        arm64|aarch64) frp_arch="arm64"; frp_sha="02180b857480302fd934e9ddbd50fe2f73229f99062f88756abc6de9df5e95cf" ;; \
        *) echo "Unsupported architecture: ${arch}" && exit 1 ;; \
    esac \
    && curl -sSLf -o /tmp/frp.tar.gz \
        "https://github.com/fatedier/frp/releases/download/v${FRP_VERSION}/frp_${FRP_VERSION}_linux_${frp_arch}.tar.gz" \
    && echo "${frp_sha}  /tmp/frp.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/frp.tar.gz -C /tmp \
    && install -m 0755 "/tmp/frp_${FRP_VERSION}_linux_${frp_arch}/frpc" /usr/bin/frpc \
    && rm -rf /tmp/frp*

COPY rootfs /

LABEL \
    org.opencontainers.image.title="Home Assistant Add-on: OnOfre CloudIO Link" \
    org.opencontainers.image.description="Acesso remoto ao Home Assistant pela CloudIO" \
    org.opencontainers.image.source="https://github.com/brunohorta82/onofre-ha-addons" \
    org.opencontainers.image.licenses="MIT"
