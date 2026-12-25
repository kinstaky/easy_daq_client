# Build the Debian package

Docker provides an Ubuntu 20.04 build environment. Install the resulting `.deb`
on the target desktop and run the application normally; Docker is only needed
on the build machine.

From the repository root, replace `X.Y.Z` with your working Flutter release:

```bash
docker build \
  --platform linux/amd64 \
  --file docker/Dockerfile \
  --target deb \
  --build-arg FLUTTER_VERSION=X.Y.Z \
  --output type=local,dest=dist-ubuntu20 \
  .
```

Packages are exported under `dist-ubuntu20/`, including any version subdirectory
created by Fastforge. The final `deb` stage exports artifacts only.

Optional build arguments:

- `APT_MIRROR=mirrors.ustc.edu.cn`: the current Dockerfile expects a hostname,
  without a scheme or `/ubuntu` suffix. Omit it to use Ubuntu's default servers.
- `FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn` and
  `PUB_HOSTED_URL=https://pub.flutter-io.cn`: select mirrors for the application
  build and packaging steps. Currently these arguments are declared after SDK
  setup, so they do not affect the initial Flutter bootstrap or precache.
- `HTTP_PROXY`, `HTTPS_PROXY`, `http_proxy`, and `https_proxy`: Docker's built-in
  proxy build arguments. On Linux, add `--network=host` if the proxy listens on
  the build host's loopback address.

Add `--progress=plain` to see detailed build output. Existing Docker build layers
are reused when their inputs have not changed.
