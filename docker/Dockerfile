# imaptest from this branch, built on the yarilo base: alpine, by digest.
# The Dockerfile at the repository root is upstream's; it downloads the
# nightly release binary and is not used here.
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc AS build
# hadolint ignore=DL3018
RUN apk add --no-cache build-base autoconf automake libtool gettext-dev bison flex \
      git wget python3 openssl-dev zlib-dev pcre2-dev
# The Dovecot libraries imaptest links, at the commit upstream's nightly
# build of 18439bdc used.
ARG DOVECOT_CORE_COMMIT=09f9316767096959221343ef081c8460b3f0c1d3
RUN git init -q /core && cd /core && \
    git fetch -q --depth 1 https://github.com/dovecot/core.git "$DOVECOT_CORE_COMMIT" && \
    git checkout -q FETCH_HEAD && \
    autoreconf -if >/dev/null && \
    ./configure --enable-experimental-mail-utf8 --enable-experimental-imap4rev2 >/dev/null && \
    make -j"$(nproc)" >/dev/null
COPY . /imaptest
RUN cd /imaptest && autoreconf -if >/dev/null && \
    ./configure --with-dovecot=../core >/dev/null && \
    make -j"$(nproc)" >/dev/null && \
    strip src/imaptest

FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc AS runtime
# hadolint ignore=DL3018
RUN apk upgrade --no-cache && apk add --no-cache libssl3 libcrypto3 zlib libpcre2-32 && \
    adduser -D -H -u 10001 imaptest
COPY --from=build /imaptest/src/imaptest /usr/local/bin/imaptest
COPY --from=build /core/src/lib-dovecot/.libs/libdovecot.so* /usr/local/lib/
USER imaptest
ENTRYPOINT ["/usr/local/bin/imaptest"]
