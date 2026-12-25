# syntax=docker/dockerfile:1
FROM ubuntu:20.04 AS base

ENV DEBIAN_FRONTEND=noninteractive

# optional mirror URL
ARG APT_MIRROR=""
RUN if [ -n "$APT_MIRROR" ]; then \
	mirror="${APT_MIRROR%/}"; \
	sed -i \
		-e "s|http://archive.ubuntu.com/ubuntu|http://${mirror}/ubuntu|g" \
		-e "s|http://security.ubuntu.com/ubuntu|http://${mirror}/ubuntu|g" \
		/etc/apt/sources.list; \
	fi


FROM base AS builder
RUN apt-get update && apt-get install -y --no-install-recommends \
	ca-certificates curl git unzip xz-utils zip \
	clang cmake ninja-build pkg-config build-essential \
	libgtk-3-dev liblzma-dev dpkg-dev file binutils \
	&& rm -rf /var/lib/apt/lists/*

ARG FLUTTER_VERSION
RUN test -n "$FLUTTER_VERSION" \
	&& git clone --depth 1 --branch "$FLUTTER_VERSION" \
		https://github.com/flutter/flutter.git /opt/flutter
ENV PATH="/opt/flutter/bin:/root/.pub-cache/bin:${PATH}"
RUN flutter config --no-analytics --enable-linux-desktop \
	&& flutter precache --linux

WORKDIR /app
COPY . .

ARG FLUTTER_STORAGE_BASE_URL=https://storage.googleapis.com
ARG PUB_HOSTED_URL=https://pub.dev
RUN flutter clean \
	&& flutter pub get \
	&& flutter build linux --release


FROM builder AS package
RUN dart pub global activate fastforge \
	&& fastforge package --platform linux --targets deb

FROM scratch AS deb
COPY --from=package /app/dist/ /
