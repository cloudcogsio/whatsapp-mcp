# Optional build secret "extra_ca": an extra root CA (e.g. a TLS-inspecting antivirus) that
# network steps should trust. It is only mounted while a step runs and never lands in a layer.
# Without the secret the build behaves exactly as before.

# --- Stage 1: Build the Go application ---
FROM golang:1.26-alpine AS builder

# Install build dependencies required for compiling sqlite3/WhatsMeow (CGO)
RUN --mount=type=secret,id=extra_ca \
    if [ -s /run/secrets/extra_ca ]; then cat /etc/ssl/certs/ca-certificates.crt /run/secrets/extra_ca > /tmp/ca.pem && export SSL_CERT_FILE=/tmp/ca.pem; fi; \
    apk add --no-cache gcc musl-dev sqlite-dev && rm -f /tmp/ca.pem

WORKDIR /app

# Copy dependency files first to utilize Docker layer caching
COPY go.mod go.sum ./
RUN --mount=type=secret,id=extra_ca \
    if [ -s /run/secrets/extra_ca ]; then cat /etc/ssl/certs/ca-certificates.crt /run/secrets/extra_ca > /tmp/ca.pem && export SSL_CERT_FILE=/tmp/ca.pem; fi; \
    go mod download && rm -f /tmp/ca.pem

# Copy the rest of the source code
COPY . .

# Build the binary statically with CGO enabled
RUN CGO_ENABLED=1 GOOS=linux go build -ldflags="-w -s" -o whatsapp-bridge .

# --- Stage 2: Create final lean runtime image ---
FROM alpine:3.19

# Install runtime dependencies (certificates for WhatsApp API and sqlite)
RUN --mount=type=secret,id=extra_ca \
    if [ -s /run/secrets/extra_ca ]; then cat /etc/ssl/certs/ca-certificates.crt /run/secrets/extra_ca > /tmp/ca.pem && export SSL_CERT_FILE=/tmp/ca.pem; fi; \
    apk add --no-cache ca-certificates sqlite-libs wget && rm -f /tmp/ca.pem

WORKDIR /app

# Copy the compiled executable from the builder stage
COPY --from=builder /app/whatsapp-bridge /app/whatsapp-bridge

# Expose the HTTP endpoint for retrieving the authentication QR code
EXPOSE 8080

CMD ["/app/whatsapp-bridge"]
