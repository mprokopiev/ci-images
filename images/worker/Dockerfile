ARG BETTERLEAKS_VERSION=v1.10.1@sha256:f345c1ac502abc51ec334c3d815ad18a79fb1509555fc4496b2cb88e760681b3
ARG JUST_VERSION=1.60.0@sha256:050d4dbf4a7a33a07abe2abc217adb569d74f940590c9291fe11de50dd0a030e
ARG FLYCTL_VERSION=v0.5.40@sha256:af9b04f15ef8ee1ab130d4684bd759788d8a79a7af78aa70dc5316fffc01edeb
ARG STEP_CLI_VERSION=0.31.1@sha256:e79867a9ea9053d70db0bd96bea9d652b2f02131b36ff08b4d14ec670ed8075a
# hadolint ignore=DL3064 # not an issue - just product name
ARG SECRETSPEC_VERSION=0.22.0@sha256:f0f1ab2249c07644cbeb433bfa4e2dd633301088f8b08139188503bec2bde52c
FROM ghcr.io/betterleaks/betterleaks:${BETTERLEAKS_VERSION} AS betterleaks
FROM ghcr.io/casey/just:${JUST_VERSION} AS just
FROM ghcr.io/superfly/flyctl:${FLYCTL_VERSION} AS flyctl
FROM smallstep/step-cli:${STEP_CLI_VERSION} AS step-cli
FROM ghcr.io/cachix/secretspec:${SECRETSPEC_VERSION} AS secretspec
FROM docker.io/alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
RUN apk upgrade --no-cache \
    && apk add --no-cache \
    curl bash make nodejs npm python3 age sops yamllint \
    docker-cli docker-cli-buildx docker-cli-compose jq yq-go \
    git openssh-client-default ca-certificates \
    tar xz zstd unzip \
    coreutils findutils grep sed procps-ng tzdata
ARG BETTERLEAKS_BINARY="/usr/bin/betterleaks"
COPY --from=betterleaks ${BETTERLEAKS_BINARY} ${BETTERLEAKS_BINARY}
ARG JUST_BINARY="/just"
COPY --from=just ${JUST_BINARY} /usr/local/bin/
ARG FLYCTL_BINARY="/flyctl"
COPY --from=flyctl ${FLYCTL_BINARY} /usr/local/bin/
ARG STEP_CLI_BINARY=/usr/local/bin/step
COPY --from=step-cli ${STEP_CLI_BINARY} /usr/local/bin
# https://github.com/cachix/secretspec/blob/main/docker/Dockerfile#L5C15-L5C25
# hadolint ignore=DL3064 # not an issue - just product name
ARG SECRETSPEC_BINARY=/secretspec
COPY --from=secretspec ${SECRETSPEC_BINARY} /usr/local/bin/secretspec
