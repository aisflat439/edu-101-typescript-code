FROM temporalio/gitpod-edu:1.4 AS course
FROM course AS cli

# The course image bundles an older Web UI that Chrome 158+ blocks.
ARG TEMPORAL_VERSION=1.11.0
ARG TARGETARCH
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64) sha=aa4f18975ef08c367052549568e06f94038a6c3755c4581fa1556f5eb62fa24f ;; \
        arm64) sha=5d95ec183531597b140f330c6b0ad8be711936fec8e83cc0b4334f4a454f7bd3 ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    archive=$(mktemp); \
    curl -fsSL "https://github.com/temporalio/cli/releases/download/v${TEMPORAL_VERSION}/temporal_cli_${TEMPORAL_VERSION}_linux_${TARGETARCH}.tar.gz" -o "$archive"; \
    echo "$sha  $archive" | sha256sum -c -; \
    tar -xzf "$archive" -C /tmp temporal; \
    rm "$archive"
RUN /tmp/temporal --version | grep -F "temporal version ${TEMPORAL_VERSION} "

FROM course
COPY --from=cli /tmp/temporal /opt/temporal/bin/temporal
ENV PATH="/opt/temporal/bin:${PATH}"
