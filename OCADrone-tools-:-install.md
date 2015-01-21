This page explains how to install the OCADrone tools, and how to adapt your tool or library for the installer.

## Users
Run the script `install.sh` (**as root** or with `sudo`)on the system where the OCADrone tools have to be installed. It's done !

## Developers
OCADrone tools are installed in `/ocadrone/apps/tool_directory/tool_binaries`. The installer script create the base hierarchy, but your makefile must be able to install it's binaries in the correct path.

### Installation process
* `install.sh` create base hierarchy and check if everything is ok
* tool repository is locally cloned by the script: you must provide the repository address in the `variables.sh` file
* the script call your `make build` or `make whatever` to build your tool(s)
* the script call your `make install` to install your tool: **you** must write your own *install* target

### Tools installation
Your `make install` must install the tool in the correct path. For instance, the [registry](https://github.com/ocadrone/Registry) tools are installed in `/ocadrone/apps/registry/regserver` and `/ocadrone/apps/registry/regclient`

### Library installation
Your library have to be installed in `/usr/local/lib` for the `.so` file, and the headers have to be copied in `/usr/local/include/lib_name` directory.