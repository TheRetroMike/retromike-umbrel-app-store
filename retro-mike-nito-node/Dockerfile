# Verify both archive digests against the signed v4.2.0 SHA256SUMS when updating.
FROM ubuntu:22.04@sha256:f8094bc50f643efc04935a4bc01e4050c7e117cfaefc6653c8215aa876f7762f AS base

FROM base AS release-amd64
ADD --checksum=sha256:39f4a67bdcb5b7f222a42f6ec21ff09cf6eb53fc8e65bd5dfc81b9280cb5da3a \
    https://github.com/NitoNetwork/Nito-core/releases/download/v4.2.0/nito-4.2.0-x86_64-linux-gnu.tar.gz /tmp/nito.tar.gz

FROM base AS release-arm64
ADD --checksum=sha256:7092017f67411169913398f4183b6e7a9576730f61ab40ca2de9f4fdd30097f4 \
    https://github.com/NitoNetwork/Nito-core/releases/download/v4.2.0/nito-4.2.0-aarch64-linux-gnu.tar.gz /tmp/nito.tar.gz

FROM release-${TARGETARCH} AS unpack
WORKDIR /tmp/nito
RUN tar -xzf /tmp/nito.tar.gz bin/nitod bin/nito-cli bin/nito-wallet bin/nito-tx bin/nito-util \
        bin/LICENSE.txt bin/THIRD_PARTY_LICENSES.txt \
    && mkdir licenses && mv bin/*.txt licenses/

FROM base
WORKDIR /opt
COPY --from=unpack /tmp/nito/bin/ /usr/bin/
COPY --from=unpack /tmp/nito/licenses/ /usr/share/doc/nito/
CMD ["/usr/bin/nitod", "-printtoconsole"]
