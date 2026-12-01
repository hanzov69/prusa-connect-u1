# Prusa Connect with the Snapmaker U1 driver

Container images of [Prusa Connect](https://github.com/prusa3d/prusa-connect),
the self-hosted server by Prusa Research, with the community
[Snapmaker U1 driver](https://github.com/hanzov69/pcl-u1-driver) compiled in.

```
ghcr.io/hanzov69/prusa-connect-u1
```

Prusa Connect compiles its printer drivers in, so the official image cannot
load one afterwards. These images are the official image with one file
replaced: the server binary, rebuilt from the same release with the driver
added. The web app, the Prusa printer support, the user, the volumes and the
settings are the official ones.

> [!NOTE]
> These are not official Prusa images, and Prusa Research does not support
> them. Prusa Connect is in public beta.

## Use it

Full instructions, including the printer side, are in the driver's
documentation: **[Run Prusa Connect with the U1 driver](https://github.com/hanzov69/pcl-u1-driver/blob/main/docs/server.md)**.

In short:

```bash
mkdir prusa-connect && cd prusa-connect
curl -fLO https://github.com/prusa3d/prusa-connect/releases/download/v0.1.0-beta.2/config.yaml
curl -fLO https://raw.githubusercontent.com/hanzov69/prusa-connect-u1/main/compose.yaml
```

Add the block in [`connectors.yaml`](connectors.yaml) under the `core:` line
of `config.yaml`, then:

```bash
docker compose up -d
```

Already running the official image? Change the image name, add the same block
to your `config.yaml`, and restart. Your data stays as it is.

## Tags

| tag | what it is |
|---|---|
| `<release>-u1-<driver>` | One Prusa Connect release with one driver version, for example `0.1.0-beta.2-u1-0.1.8`. It never moves |
| `<release>-u1` | That Prusa Connect release with the newest driver, for example `0.1.0-beta.2-u1` |
| `latest` | The newest Prusa Connect release with the newest driver |

Images are built for `linux/amd64` and `linux/arm64`. A 64-bit Raspberry Pi is
`arm64`.

Name a release, as Prusa recommends for its own image, so the server changes
only when you change the tag. Back up before you upgrade.

## How the images are built

One workflow, [`build.yml`](.github/workflows/build.yml), runs every six hours
and on demand:

1. It asks GitHub for Prusa Connect's newest release and the driver's newest
   version tag.
2. If that release has no image for that driver version, it checks out both
   at those exact versions.
3. It runs the driver's tests against that release, which include the
   conformance suite Prusa publishes for drivers.
4. It builds the server with the driver using Prusa's own `compose-build`
   tool, places the binary on the official image of that release, checks the
   result starts and reports the expected version, and publishes it.

So a new Prusa Connect release gets its image within about six hours, and so
does a new driver version. GitHub cannot notify one repository of a release
in another, which is why this is a schedule and not a trigger.

**When no image appears for a release:** the tests in step 3 failed, almost
always because that release changed the driver SDK, which Prusa says can still
happen during the beta. The failed run is listed under
[Actions](../../actions). The image follows once the driver is updated; until
then, stay on the previous release.

To build at once, or to build a particular pair of versions, run the workflow
by hand from the Actions tab. Only the newest release is built automatically:
the driver follows the current SDK, and an older release may not build with
it.

## Licence

Prusa Connect is created by Prusa Research a.s. and licensed under **OCL v1.1
+ Micro v1 + NoSaaS v1 + SWAtt v1**. The driver is released under the same
terms, and so are these images: see [`LICENSE`](LICENSE). In short,
non-commercial use, copying and changes are free; a business may run it for
its own internal use within the licence's limits; nobody may offer it to
others as a hosted service. The licence text is what counts.

Prusa and Prusa Connect are Prusa Research's names. Snapmaker and U1 are
Snapmaker's.
