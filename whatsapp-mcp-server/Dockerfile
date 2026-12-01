FROM python:3.11-slim-bookworm

# Install uv package manager
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

WORKDIR /app

# Copy dependency definition files to lock layers
COPY pyproject.toml uv.lock* ./

# Synchronize the project dependencies (creates a virtual environment inside the container)
# Optional build secret "extra_ca": an extra root CA (e.g. a TLS-inspecting antivirus) to trust
# while downloading. Mounted only for this step, never stored in a layer; absent = old behaviour.
RUN --mount=type=secret,id=extra_ca \
    if [ -s /run/secrets/extra_ca ]; then cat /etc/ssl/certs/ca-certificates.crt /run/secrets/extra_ca > /tmp/ca.pem && export SSL_CERT_FILE=/tmp/ca.pem; fi; \
    uv sync --frozen --no-cache && rm -f /tmp/ca.pem

# Copy the rest of the Python server source code
COPY . .

# Keep the container running in the background awaiting stdio commands
CMD ["uv", "run", "main.py"]
