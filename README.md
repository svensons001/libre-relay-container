# Libre Relay v30.2 — Docker container

Docker build and Compose deployment for the Libre Relay v30.2 node with IPC and ZMQ enabled.

## Source and licensing

This repository is based on Peter Todd's public Bitcoin source tree, repository [petertodd/bitcoin](https://github.com/petertodd/bitcoin), branch libre-relay-v30.2, commit cc683a8ab82590b6fa0bab82bc5c349aeb786464 (verified branch head). The upstream source and its third-party notices remain in this repository; retain the notices in COPYING and other license files.

The container recipe, Compose configuration, and original deployment documentation are Copyright (c) 2026 Sven Hotzkow and MIT-licensed under LICENSE. The built image carries the upstream COPYING notice next to its installed binaries. The custom MIT license does not replace upstream or third-party licenses.

## Build and start

Requires Docker Engine with Compose and an existing Docker network shared with any peer services. The sample publishes no RPC, IPC, or ZMQ ports on the host. Keep RPC/IPC private and limit RPC access to trusted peers on the configured Docker network.

    cp .env.example .env
    # Adapt LIBRE_RELAY_DATA, BITCOIN_DOCKER_NETWORK, and RPC_ALLOW_CIDR.
    docker compose -f compose.yml up -d --build

Defaults use /var/lib/libre-relay/data and an external Docker network named bitcoin. Create or select the intended network before starting. Generated chain data and .env are excluded from Git.
