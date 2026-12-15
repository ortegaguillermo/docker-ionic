# Ionic Docker image

This fork pins the Ionic CLI to **4.10.4** on top of the `beevelop/cordova`
image. It is intended for reproducing the older CLI, not for installing the
latest Ionic release.

## Build and check this fork

Run from the repository root:

```sh
docker build -t docker-ionic:local .
docker run --rm docker-ionic:local ionic --version
```

The version check should print `4.10.4`. It runs the CLI inside the image
you just built, not an Ionic installation on your host. To explore that image
interactively:

```sh
docker run --rm -it docker-ionic:local bash
```

Pulling `beevelop/ionic:latest` instead downloads the upstream image, not
this fork. The CLI version here is pinned, but the Cordova base image is not.

Upstream: [beevelop/docker-ionic](https://github.com/beevelop/docker-ionic).
