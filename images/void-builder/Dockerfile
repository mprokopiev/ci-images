# hadolint ignore=DL3007
FROM ghcr.io/void-linux/void-glibc-full:latest@sha256:3aee21e9c322cb916bff91ebfe6180a7c6ba462d9cf14afbc190f4d05c8bf047
RUN xbps-install -Syu xbps \
    && xbps-install -Syu \
    && xbps-install -y base-devel git nodejs sops age bash openssl tzdata file binutils curl zstd \
        xz make gcc tar
