ARG BETTERLEAKS_VERSION=v1.10.1@sha256:f345c1ac502abc51ec334c3d815ad18a79fb1509555fc4496b2cb88e760681b3
ARG JUST_VERSION=1.59.0@sha256:014cbe6e6de678864004e2fd8b0405f77ce43b20b225e816feb330f2fb575c01
ARG FLYCTL_VERSION=v0.5.34@sha256:d3e234b369c9216ce3475d6b732517f732e0cc89855b4a3b6ae1bbe3cd3bd6c9
ARG STEP_CLI_VERSION=0.31.0@sha256:107e8497646c0e7c06cc5b6fd6fa13b5d2001909df6d7da3706b8541ed42bddf
# hadolint ignore=DL3064 # not an issue - just product name
ARG SECRETSPEC_VERSION=0.22.0@sha256:f0f1ab2249c07644cbeb433bfa4e2dd633301088f8b08139188503bec2bde52c
FROM ghcr.io/betterleaks/betterleaks:${BETTERLEAKS_VERSION} AS betterleaks
FROM ghcr.io/casey/just:${JUST_VERSION} AS just
FROM ghcr.io/superfly/flyctl:${FLYCTL_VERSION} AS flyctl
FROM smallstep/step-cli:${STEP_CLI_VERSION} AS step-cli
FROM ghcr.io/cachix/secretspec:${SECRETSPEC_VERSION} AS secretspec
FROM docker.io/alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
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
