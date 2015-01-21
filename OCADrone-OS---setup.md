The `configure-raspbian.sh` script from `installer/ocadrone-os/setup` can configure an existing Raspbian image to transform it into a ready-to-use OCADrone distribution.

## What is done
* The original Raspbian image is cleared: development files, python support, medias libraries, ... are deleted from system. All non-necessary tools and components are deleted.
* Non-mandatory services, such as networks system maintenance services are disabled.
* SSH server is configured to increase security
* `root` account is disabled
* OCADrone tools are installed

## Changleog
A more complete *changelog* is available at [http://wiki.ocadrone.com/doku.php?id=ocadrone:os:details_en](OCADrone wiki).