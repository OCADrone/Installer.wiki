Tools to manage OCADrone OS from virtual machines.
Tools are available in `installer/ocadrone_os/vmutils/`

## qemu-ocadrone
This tool can start an OCADrone virtual machine in qemu. The image can still be written in the Raspbery Pi SD-Card after.

### Usage
Script require the following:
* `qemu-system-arm` package (you have to install it manually)
* `qemu-kernel` ARM kernel. You can download it here: http://xecdesign.com/downloads/linux-qemu/kernel-qemu
* A Raspbian or OCADrone OS image.
  - Raspbian is available here: http://www.raspberrypi.org/downloads/
  - OCADrone OS can be build from a Raspbian installation: see https://github.com/OCADrone/Installer/wiki/OCADrone-OS-:-setup



