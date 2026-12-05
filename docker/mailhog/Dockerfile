# Stage 1: compile MailHog. The Go toolchain is only needed here and is
# discarded after the build.
FROM golang:bookworm AS build

# Static binary (no glibc dependency), so it runs on Alpine's musl libc
ENV CGO_ENABLED=0

# v1.0.1 is MailHog's final release
RUN go install github.com/mailhog/MailHog@v1.0.1

# Stage 2: runtime image with only the binary and its startup script
FROM alpine:3.25

# bash runs the compose command and setup_mailhog_auth.sh
RUN apk add --no-cache bash dos2unix

# /usr/local/bin is on PATH, so the setup script can call `MailHog bcrypt`
COPY --from=build /go/bin/MailHog /usr/local/bin/MailHog

# Copy the auth setup script into the container
COPY commands/setup_mailhog_auth.sh /commands/setup_mailhog_auth.sh

# Ensure Unix-style line endings and make the script executable
RUN dos2unix /commands/setup_mailhog_auth.sh && chmod +x /commands/setup_mailhog_auth.sh
