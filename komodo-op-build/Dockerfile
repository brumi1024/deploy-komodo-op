# Upstream's Dockerfile pins both stages to linux/amd64 and hardcodes GOARCH=amd64, so its arm64 manifest entry holds amd64 binaries.
# This builds the same source for the build host's architecture.
# It avoids BuildKit-only syntax because the Docker hosts build with the legacy builder, which leaves TARGETARCH empty, and Go then targets the host.
ARG KOMODO_OP_COMMIT=532e23c4103a1372f08d8eba4129b12c75ea2e63
ARG KOMODO_OP_VERSION=v0.1.2-45-g532e23c

FROM golang:1.26-alpine AS builder
ARG KOMODO_OP_COMMIT
ARG KOMODO_OP_VERSION
ARG TARGETOS
ARG TARGETARCH
RUN apk add --no-cache git
WORKDIR /src
RUN git init -q . \
    && git fetch -q --depth 1 https://github.com/0dragosh/komodo-op.git "${KOMODO_OP_COMMIT}" \
    && git checkout -q FETCH_HEAD \
    && test "$(git rev-parse HEAD)" = "${KOMODO_OP_COMMIT}"
RUN CGO_ENABLED=0 GOOS="${TARGETOS}" GOARCH="${TARGETARCH}" \
    go build -trimpath -ldflags "-s -w -X main.Version=${KOMODO_OP_VERSION}" -o /out/komodo-op ./cmd/komodo-op

FROM alpine:3
ARG KOMODO_OP_COMMIT
ARG KOMODO_OP_VERSION
RUN addgroup -g 1001 -S appgroup && adduser -u 1001 -S appuser -G appgroup
COPY --from=builder --chown=appuser:appgroup /out/komodo-op /app/komodo-op
ENV LOG_LEVEL="INFO" \
    SYNC_INTERVAL="1h"
USER appuser
ENTRYPOINT ["/app/komodo-op", "-daemon"]
LABEL org.opencontainers.image.source="https://github.com/0dragosh/komodo-op" \
      org.opencontainers.image.revision="${KOMODO_OP_COMMIT}" \
      org.opencontainers.image.version="${KOMODO_OP_VERSION}"
