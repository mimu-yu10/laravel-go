# Development image: Go, Node and the Laravel CLI in one place, so every command runs in the same environment.
FROM node:22-trixie-slim AS node

FROM golang:1.27-trixie

COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

# Pinned to the same CLI version as the host; UNMANAGED_INSTALL skips shell rc edits and the self-updater.
ARG LARAVEL_CLI_VERSION=0.5.0
RUN apt-get update && apt-get install -y --no-install-recommends xz-utils && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL "https://github.com/laravel/cli-releases/releases/download/v${LARAVEL_CLI_VERSION}/laravel-cli-installer.sh" \
    | LARAVEL_CLI_UNMANAGED_INSTALL=/usr/local/bin sh

WORKDIR /app
