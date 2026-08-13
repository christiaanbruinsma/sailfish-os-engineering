# Sailfish OS SDK Installation

**Status:** Partially verified  
**Last verified:** 2026-08-13

This guide documents the Linux installation workflow that was successfully used to install the Sailfish OS SDK and launch the Sailfish IDE.

Official reference: https://docs.sailfishos.org/Tools/Sailfish_SDK/Installation/

## Tested environment

- Linux host based on Ubuntu 24.04
- x86_64
- AMD CPU with AMD-V available
- VirtualBox 7.0.16
- Sailfish SDK installer 3.13.5, Linux x86_64 online installer

The Build Engine, emulator and first application build are not yet verified in this repository.

## 1. Verify hardware virtualization

Check CPU virtualization support in a locale-independent way:

```bash
grep -m1 -E 'svm|vmx' /proc/cpuinfo
```

Look for:

- `svm` on AMD processors
- `vmx` on Intel processors

On the tested AMD system, `svm` was present.

### Why not rely only on `lscpu`?

A command such as:

```bash
lscpu | grep -i virtualization
```

can return no result on a localized Linux installation because `lscpu` field names may be translated. Checking `/proc/cpuinfo` avoids that problem.

## 2. Check whether VirtualBox is installed

```bash
command -v VBoxManage && VBoxManage --version
```

No output generally means that `VBoxManage` is not installed or is not available in `PATH`.

## 3. Inspect the available VirtualBox package

On an APT-based distribution:

```bash
apt-cache policy virtualbox
```

The tested system offered VirtualBox 7.0.16.

## 4. Install VirtualBox

```bash
sudo apt install virtualbox
```

## 5. Verify VirtualBox

Check the installed version:

```bash
VBoxManage --version
```

Tested result:

```text
7.0.16_Ubuntur162802
```

Then verify that the VirtualBox kernel modules are loaded:

```bash
lsmod | grep '^vbox'
```

The tested system reported:

```text
vboxnetadp
vboxnetflt
vboxdrv
```

This confirmed that the VirtualBox kernel components were active.

## 6. Make the Sailfish SDK installer executable

Assuming the installer is in `~/Downloads`:

```bash
chmod +x ~/Downloads/SailfishSDK-3.13.5-linux64-online.run
```

No terminal output is expected on success.

## 7. Start the Sailfish SDK installer

Run the installer as the normal desktop user:

```bash
~/Downloads/SailfishSDK-3.13.5-linux64-online.run
```

Do not launch the SDK installer with `sudo`.

The graphical Sailfish SDK installer should open.

## 8. Complete the graphical installation

Proceed through the installer and use VirtualBox for the virtualized Sailfish development environment where prompted.

The Sailfish IDE was successfully installed and launched on the tested system.

For 4K and HiDPI displays, see [HiDPI Scaling](hidpi-scaling.md).

## Verification status

- [x] Hardware virtualization available
- [x] VirtualBox installed
- [x] VirtualBox version verified
- [x] VirtualBox kernel modules verified
- [x] Sailfish SDK installer made executable
- [x] Sailfish SDK installer launched
- [x] Sailfish IDE installed
- [x] Sailfish IDE launched
- [ ] Build Engine verified
- [ ] Emulator verified
- [ ] First project created
- [ ] First project built
- [ ] First application launched in emulator

The remaining checks should be completed before this workflow is promoted from **Partially verified** to **Verified**.
