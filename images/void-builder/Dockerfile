# hadolint ignore=DL3007
FROM ghcr.io/void-linux/void-glibc-full:latest@sha256:7e81d4d41eb8c5e98faf52cc600f4ccebb51681562898809d8ced34ec572fd5d
RUN xbps-install -Syu xbps \
    && xbps-install -Syu \
    && xbps-install -y base-devel git nodejs sops age bash openssl tzdata file binutils curl zstd \
        xz make gcc tar
