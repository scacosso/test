# Build the pinned official sources: public MinIO registries reject anonymous pulls.
FROM golang:1.24-alpine AS builder
RUN apk add --no-cache git ca-certificates
ENV CGO_ENABLED=0 GOTOOLCHAIN=local GOMAXPROCS=2

FROM builder AS mc-build
WORKDIR /src/mc
RUN git clone --depth 1 --branch RELEASE.2025-08-13T08-35-41Z https://github.com/minio/mc.git . \
    && test "$(git rev-parse HEAD)" = "7394ce0dd2a80935aded936b09fa12cbb3cb8096" \
    && go build -mod=readonly -p 2 -trimpath -ldflags="$(go run buildscripts/gen-ldflags.go)" -o /out/mc .

FROM builder AS minio-build
WORKDIR /src/minio
RUN git clone --depth 1 --branch RELEASE.2025-09-07T16-13-09Z https://github.com/minio/minio.git . \
    && test "$(git rev-parse HEAD)" = "07c3a429bfed433e49018cb0f78a52145d4bedeb" \
    && go build -mod=readonly -p 2 -trimpath -ldflags="$(go run buildscripts/gen-ldflags.go)" -o /out/minio .

FROM alpine:3.22 AS runtime
RUN apk add --no-cache ca-certificates

FROM runtime AS mc
LABEL org.opencontainers.image.source="https://github.com/minio/mc" \
      org.opencontainers.image.revision="7394ce0dd2a80935aded936b09fa12cbb3cb8096" \
      org.opencontainers.image.licenses="AGPL-3.0-only"
COPY --from=mc-build /out/mc /usr/local/bin/mc
COPY --from=mc-build /src/mc/LICENSE /licenses/mc-LICENSE
RUN mc --version
ENTRYPOINT ["mc"]

FROM runtime AS minio
LABEL org.opencontainers.image.source="https://github.com/minio/minio" \
      org.opencontainers.image.revision="07c3a429bfed433e49018cb0f78a52145d4bedeb" \
      org.opencontainers.image.licenses="AGPL-3.0-only"
COPY --from=minio-build /out/minio /usr/local/bin/minio
COPY --from=minio-build /src/minio/LICENSE /licenses/minio-LICENSE
COPY --from=mc-build /out/mc /usr/local/bin/mc
COPY --from=mc-build /src/mc/LICENSE /licenses/mc-LICENSE
RUN minio --version && mc --version
EXPOSE 9000 9001
ENTRYPOINT ["minio"]
