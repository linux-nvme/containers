<!-- SPDX-License-Identifier: GPL-2.0-only -->
<!-- Copyright (C) 2026 Daniel Wagner -->
<!-- Author: Daniel Wagner <wagi@monom.org> -->
# containers

Containers and VM disks for the continuous integration of the Linux NVMe
projects, [nvme-cli](https://github.com/linux-nvme/nvme-cli) and
[nvmetcli](https://github.com/linux-nvme/nvmetcli). They have everything needed
to build and test these projects.

This repository has the configuration of the images, they are built with
[ci-containers](https://github.com/linux-nvme/ci-containers):

| | |
|---|---|
| [projects/](projects) | The images of each project and their packages |
| [bundles.yaml](bundles.yaml) | Packages for more than one project |
| [distros.yaml](distros.yaml) | The base images, e.g. the version of Fedora |
| [templates/](templates) | The Dockerfile of each distro |
| [containerdisks/](containerdisks) | How the packages get into the VM disks |

## Images

All images are at `ghcr.io/linux-nvme/containers/<name>`.

| Name | Distros | |
|---|---|---|
| `nvme-cli-<distro>` | `debian`, `fedora`, `tumbleweed`, `alpine` | Build and test nvme-cli |
| `nvme-cli-ubuntu-cross-<arch>` | Ubuntu, for `armhf`, `ppc64le`, `s390x`, `i386` | Cross build nvme-cli |
| `nvmetcli-<distro>` | `debian`, `fedora`, `tumbleweed` | Test nvmetcli |
| `nvmetcli-<distro>-containerdisk` | `debian`, `fedora`, `tumbleweed` | VM disks for KubeVirt, to test nvmetcli with its own kernel |

| Tag | |
|---|---|
| `latest` | The latest release |
| `v2.0`, ... | A release. These images are never deleted |
| `next` | The latest build of the main branch |

In a GitHub workflow:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/linux-nvme/containers/nvme-cli-debian:latest
```

## Where an image comes from

Release binaries of nvme-cli are built in these images, so it can be checked where
an image comes from. Each has a signed attestation with the commit and the
workflow it was built from:

```
gh attestation verify oci://ghcr.io/linux-nvme/containers/nvme-cli-debian:latest \
    --repo linux-nvme/containers \
    --signer-workflow linux-nvme/ci-containers/.github/workflows/images.yml
```

The containers, but not the VM disks, also have a signed list of their packages.
Add `--predicate-type https://spdx.dev/Document/v2.3` to check it.

## Changing an image

Change the files above, e.g. a package list, and open a pull request. It
builds all images without publishing them. After the merge they are published as
`next`, and with the next release as `latest`.

To look at the result before, with ci-containers checked out next to this
repository:

```
../ci-containers/generate list
../ci-containers/generate build --name nvme-cli-debian
```

The format is described in the
[guide of ci-containers](https://github.com/linux-nvme/ci-containers/blob/main/docs/configuration.md).

## Release

Start the workflow *Release* with a version, first as a dry run. It checks that
the `next` images are from the latest commit, and gives them the version and
`latest` as additional tags. Nothing is built again.

## License

GPL-2.0-only, see [LICENSE](LICENSE).
