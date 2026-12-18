# OSTADIX Linux

**Lee Ostadi** · Universal release · 18 December 2026

[Download the complete ISO (5.34 GB)](https://leeostadi.com/downloads/ostadix-iso/OSTADIX-Linux-universal-20261216.iso) · [SHA-256](https://leeostadi.com/downloads/ostadix-iso/OSTADIX-Linux-universal-20261216.iso.sha256) · [Boot guide](https://leeostadi.com/downloads/ostadix-iso/OSTADIX-Linux-20261218.html) · [GitHub release](https://github.com/lostadi/OSTADIX-Linux/releases/tag/2026.12.18)

One optical image boots an x86-64 GNOME desktop or a network installer for five other architectures. Use compatible firmware for your board. The build date in the filename is 16 December. The publication date is 18 December.

| Target | Start here |
| --- | --- |
| amd64 | On a 64-bit Intel or AMD PC, choose the first entry for GNOME or select **Start installer**. |
| i386 | Use a 32-bit i686 processor with PAE and BIOS boot. |
| arm64 | Use an AArch64 board with compatible UEFI. |
| armhf | Use ARMv7 hard float with 32-bit UEFI. |
| riscv64 | Use an RV64 platform with OpenSBI and UEFI. |
| ppc64el | Use compatible little-endian POWER hardware and pSeries firmware. Big-endian Power Macs cannot boot this image. |

Back up the target disk before installing. Network installs need a reachable package mirror. USB boot depends on the board and its bootloader. The ISO can be attached as an optical disc to a virtual machine.

## Ventoy USB

On a 64-bit AMD or Intel PC, start the USB in **UEFI mode**. Select the ISO, choose **Boot in grub2 mode**, then choose GNOME or **Start installer**. In QEMU, Ventoy 1.1.17 normal mode failed to mount the root filesystem. GRUB2 mode started the AMD64 live system and the graphical installer.

You can keep the original filename and select GRUB2 manually. To select it automatically, rename the ISO to `OSTADIX-Linux-universal-20261216_VTGRUB2.iso` or use the [Ventoy download](https://leeostadi.com/downloads/ostadix-iso/OSTADIX-Linux-universal-20261216_VTGRUB2.iso) and [matching checksum](https://leeostadi.com/downloads/ostadix-iso/OSTADIX-Linux-universal-20261216_VTGRUB2.iso.sha256). This follows [Ventoy’s filename rule](https://www.ventoy.net/en/doc_name_identifier.html). The bytes and SHA-256 are identical. Run the verification command with the matching checksum filename.

In legacy BIOS mode, Ventoy GRUB2 defaults to the i386 installer. On a 64-bit PC with legacy BIOS, press `c` at the OSTADIX menu, type `configfile /ports/amd64/grub.cfg` and press Enter for the AMD64 boot menu. Keep the default i386 choice for a 32-bit i686 system.

## Verify the download

The ISO is **5,336,662,016 bytes**. The following examples use the standard filename. Save its SHA-256 file in the same folder and run `sha256sum -c OSTADIX-Linux-universal-20261216.iso.sha256` on Linux. On macOS use `shasum -a 256 -c OSTADIX-Linux-universal-20261216.iso.sha256`. Check for `OK` before booting.

```text
373ba69245bf7308b1379be1c7be5c23edc9c9990f5c9cb0ac1b84e7f007234b
```

## Reassemble the GitHub download

If you downloaded a complete ISO from leeostadi.com, you can skip this step.

From the [GitHub release](https://github.com/lostadi/OSTADIX-Linux/releases/tag/2026.12.18), save **all 12 files** ending in `.iso.001` through `.iso.012` and `join_github_iso.py` into one empty folder. Allow 11 GB on a filesystem that supports files over 4 GB. Keep the numbered filenames unchanged.

In that folder, run `python3 join_github_iso.py` on Linux or macOS, or `py -3 join_github_iso.py` on Windows with Python installed. The helper checks each file, joins them in order and reads back the finished ISO. It runs offline. Use the image only after final verification.

### Without Python

On Linux, save `SHA256SUMS.parts` and `OSTADIX-Linux-universal-20261216.iso.sha256` in the same folder and run the following commands. On macOS replace both uses of `sha256sum` with `shasum -a 256`.

```sh
sha256sum -c SHA256SUMS.parts &&
cat OSTADIX-Linux-universal-20261216.iso.00[1-9] OSTADIX-Linux-universal-20261216.iso.01[0-2] > OSTADIX-Linux-universal-20261216.iso &&
sha256sum -c OSTADIX-Linux-universal-20261216.iso.sha256
```

In Windows Command Prompt, use these commands and compare the result with the ISO checksum above.

```bat
copy /b OSTADIX-Linux-universal-20261216.iso.001+OSTADIX-Linux-universal-20261216.iso.002+OSTADIX-Linux-universal-20261216.iso.003+OSTADIX-Linux-universal-20261216.iso.004+OSTADIX-Linux-universal-20261216.iso.005+OSTADIX-Linux-universal-20261216.iso.006+OSTADIX-Linux-universal-20261216.iso.007+OSTADIX-Linux-universal-20261216.iso.008+OSTADIX-Linux-universal-20261216.iso.009+OSTADIX-Linux-universal-20261216.iso.010+OSTADIX-Linux-universal-20261216.iso.011+OSTADIX-Linux-universal-20261216.iso.012 OSTADIX-Linux-universal-20261216.iso
certutil -hashfile OSTADIX-Linux-universal-20261216.iso SHA256
```

## What runs on your machine

Firmware loads a bootstrap kernel. Early userspace compiles a small Linux object for that architecture before starting the desktop or installer. After installation the native builder can compile the full kernel and matching headers. Review the packages before installing them. The existing kernel stays available.

The builder sizes CPU and NUMA masks from the highest possible IDs, including offline capacity. It checks the resolved kernel configuration and keeps multiple mask words where the topology requires them. A one-word mask says how much storage it uses. The compiler can still emit a runtime search.

```sh
omerge machine
omerge binaries hello
omerge source hello
ostadix-kernel plan
```

Omerge looks for source recipes in APT, Nixpkgs and Portage where available. Explicit source mode reports a failed build. Normal installs can use a matching binary package. The desktop also includes `caffeinate`, `pbcopy`, `pbpaste` and `open`.

## Source and tests

Use the [release source kit](https://leeostadi.com/downloads/ostadix-iso/OSTADIX-Linux-20261216-source.tar) for the ISO build scripts, source packages, pinned input descriptions and artwork. The kit's README explains which base images and toolchains to obtain separately. The [portable native tools](https://leeostadi.com/downloads/ostadix-iso/OSTADIX-Linux-20261218-native.tar.gz) include the kernel builder and Omerge. Both archives are also attached to the release. GitHub's automatic repository archives contain the release documentation. Upstream packages keep their licenses and copyright notices.

This ISO reached userspace in AMD64 and RISC-V 64 UEFI guests. Native package tests covered CPU hotplug on both, including a separate 65-CPU AMD64 test. Configuration and compiled-object checks covered all six targets. Physical boot, Secure Boot and performance on a specific machine remain unverified.
