# syntax=docker/dockerfile:1.7
#
# TeamDynamics backend image.
#
# Build context is the repository root:
#   docker build -f backend/Dockerfile -t teamdynamics-api .
#
# Hardening notes:
#   * Multi-stage build: compilers and libpq headers never reach the runtime image.
#   * Runs as an unprivileged user (UID/GID 10001); no shell-less surface change
#     to application code.
#   * Healthcheck hits /healthz, which never discloses internals.

# ── Stage 1: build the virtualenv ──────────────────────────────────────
FROM python:3.11-slim AS builder

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_ROOT_USER_ACTION=ignore

WORKDIR /build

RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY backend/requirements.txt ./

RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --upgrade pip setuptools wheel \
    && /opt/venv/bin/pip install -r requirements.txt

# ── Stage 2: runtime ───────────────────────────────────────────────────
FROM python:3.11-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH" \
    PORT=8000

RUN apt-get update \
    && apt-get install -y --no-install-recommends libpq5 curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --gid 10001 app \
    && useradd --uid 10001 --gid app --no-create-home --home-dir /app --shell /usr/sbin/nologin app

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv

# Application source only. Tests, caches and secrets are excluded by
# .dockerignore and are not needed at runtime.
COPY --chown=app:app backend/ /app/

# Belt and braces: a Windows checkout with CRLF would otherwise make sh fail
# on the first line of the entrypoint with "set: Illegal option -".
RUN sed -i 's/\r$//' /app/docker-entrypoint.sh

USER 10001:10001

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=25s --retries=3 \
    CMD curl -fsS "http://127.0.0.1:${PORT}/healthz" || exit 1

# One worker by default: the simulation engine keeps process-local state and
# the scheduler must not run twice unless Redis is configured.
# FORWARDED_ALLOW_IPS keeps rate limiting keyed on the real client address
# when running behind Nginx. The command itself lives in docker-entrypoint.sh.
CMD ["sh", "docker-entrypoint.sh"]
