# Undercloud OpenStack Ironic Image Build

Tools for building OpenStack Ironic images

## Ironic tenant image build

The tenant images build process is in github actions: `.github/workflows/build-ironic-images.yaml`

| Ubuntu release | Base definition | Base image | AMD GPU definition | AMD GPU image |
| --- | --- | --- | --- | --- |
| 24.04 LTS | `rax-base-ubuntu-24.yaml` | `rax-base-ubuntu-noble.qcow2` | `rax-amd-ubuntu-24.yaml` | `rax-amd-ubuntu-noble.qcow2` |
| 26.04 LTS | `rax-base-ubuntu-26.yaml` | `rax-base-ubuntu-resolute.qcow2` | `rax-amd-ubuntu-26.yaml` | `rax-amd-ubuntu-resolute.qcow2` |

The Ubuntu build definitions can select these custom elements independently.

| Element | Configuration |
| --- | --- |
| `undercloud-rax-repositories` | The four `rax-*` definitions add the Rackspace Ubuntu mirror and Holland OBS repository after package installation. The element installs bundled signing keys without contacting either mirror. |
| `undercloud-amdgpu` | The two `rax-amd-*` definitions add the release-specific AMD repositories and install AMDGPU 31.60 and ROCm 10.1 for `gfx950`. |
| `undercloud-rax-ntp` | The four `rax-*` definitions install Chrony and configure the Rackspace NTP servers on Ubuntu 24.04 and 26.04. |

GitHub Releases require each asset to be under 2 GiB. The workflow publishes larger QCOW2 images as numbered parts and includes a SHA-256 checksum for the complete image. Download all parts and the checksum from the same release into one directory, then join and verify them before use.

```bash
image=rax-amd-ubuntu-resolute.qcow2
cat "$image".part-[0-9][0-9][0-9] > "$image"
sha256sum --check "$image.sha256"
```

## Ironic ESP image build

The ESP image build process is in github actions: `.github/workflows/build-ironic-images.yaml`

ESP image documentation:

* <https://docs.openstack.org/ironic/latest/install/configure-esp.html>
* <https://docs.openstack.org/ironic/latest/install/configure-pxe.html#uefi-pxe-grub>
