# --- Etap 1: Pobranie i weryfikacja sumy SHA-256 ---
FROM debian:trixie-slim AS builder

ARG LLAMAFILE_URL
ARG LLAMAFILE_SHA256

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build

RUN curl -fsSL "${LLAMAFILE_URL}" -o /build/model.llamafile \
    && echo "${LLAMAFILE_SHA256}  /build/model.llamafile" | sha256sum -c - \
    && chmod 0755 /build/model.llamafile

# --- Etap 2: Obraz uruchomieniowy bez narzędzi budowania ---
FROM debian:trixie-slim AS runtime

ENV HOME=/app \
    APE_CACHE_PATH=/tmp/ape \
    PORT=8080 \
    MODEL_PATH=/app/model.llamafile \
    THREADS=4

RUN groupadd --gid 10001 appgroup \
    && useradd --uid 10001 --gid 10001 --home-dir /app --shell /usr/sbin/nologin appuser

WORKDIR /app

COPY --from=builder /build/model.llamafile /app/model.llamafile

RUN mkdir -p /tmp/ape \
    && chown -R appuser:appgroup /app /tmp/ape

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=5s --start-period=20s --retries=3 \
    CMD ["/bin/sh", "-c", "hex=$(printf '%04X' \"${PORT:-8080}\"); grep -qiE \":${hex} \" /proc/net/tcp /proc/net/tcp6 2>/dev/null || exit 1"]

CMD ["/bin/sh", "-c", "exec \"$MODEL_PATH\" --server  --host 0.0.0.0 --port \"$PORT\" --threads \"$THREADS\""]
