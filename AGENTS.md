# AGENTS.md

Komodo stack for `0dragosh/komodo-op`, which copies a 1Password vault into Komodo global variables.
`docker-compose.yaml` is upstream unchanged; local changes belong in `compose.override.yaml`, `stack.toml` and `komodo-op-build/`.

- The bootstrap variables in `README.md` are created during `make bootstrap` in `brumi1024/homelab-infra`; this stack only consumes them.
- The sync that deploys this repo is defined in `brumi1024/komodo-resource-syncs`.
- The stack runs on `homelab-vps` beside Core and dials Core's container as `komodo-core` on the shared `vps-ingress` network. It moves with Core, or variable sync silently stops while every dashboard stays green.
- `komodo-op-build/` builds komodo-op on the host from a pinned upstream commit, because upstream's arm64 image holds amd64 binaries. Update it by bumping `KOMODO_OP_COMMIT` and `KOMODO_OP_VERSION` there.
- The Docker hosts build with the legacy builder, not BuildKit, so that Dockerfile must not use BuildKit-only syntax such as `RUN --mount` or `ADD` of a git URL.
- Consumers reference synced values as `[[OP__KOMODO__<STACK>__<NAME>]]`, see `brumi1024/komodo-app-stacks`.
- Use `$komodo-stack-lifecycle` when adding or removing a stack also changes projected 1Password fields or Komodo variables.
