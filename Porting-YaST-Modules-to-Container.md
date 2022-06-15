# How to Make an YaST Module to Work in a Container

Here is a short documentation describing how to port an YaST module to container environment so it can manage the host system.

## Pre-requisites

- Install a virtual machine with openSUSE Leap 15.4 or SLE-15-SP4 (there are no special requirements, install the desktop environment you prefer)
- Using a virtual machine is recommended, there is a high risk of breaking the system, it might easily happen that part of the configuration will be save into the host system and the other part into the container. That might easily turn your system into inconsistent state.
- In the virtual machine install install a container run time, both Docker and Podman are currently supported by the `yast-in-container` package. Using Podman is slightly easier as it does not need any setup and does not require a running service.
- Just run `zypper install podman` (if you use SLE you have to enable the "Containers" module)
- For using the latest `yast-in-container` scripts you need Git: `zypper install git-core`

## Sources of the Ported YaST Module

Then you need to somehow get the sources of the ported module into the container. Because the host root directory is available inside the container below `/mnt` then you can just clone the Git repository in the container host system:

```shell
# in the virtual machine
git clone git@github.com:yast/yast-yast2.git
cd yast-yast2
# edit the files as you need
```

Alternatively you can use `sshfs` and mount the Git checkout from the virtual machine host. That's actually preferred as you can easily use your favorite IDE or editor and the changes will be automatically propagated to the container inside virtual machine. (In SLE the `sshfs` package is available in the PackageHub module.)

```shell
sshfs user@host:dir mountpoint
```

## Starting a Container

Download the `yast-in-container` scripts:

```shell
git clone https://github.com/yast/yast-in-container.git
cd yast-in-container/src/scripts
```

Start the container (`root` access is required):

```shell
# -E to keep the env. variables to access the X server
sudo -E CMD=bash ./yast2_container
```

This will start an interactive `bash` session in the container instead of running YaST. Then you can install the YaST module from the sources and run it as usually:

```shell
# in container go the sources
cd /mnt/...
# install them
rake install
# and run the YaST module
yast2 <module>
```

### :warning: Notes

- By default all changes done _inside_ the container are lost when the container exits! If you start the container again you have to repeat the `rake install` command. (That is because of the `--rm` container option used at start.)
- If you need to use different Podman/Docker options just copy and edit the command printed by the script

## Porting an YaST module

When YaST is running in a management container the host system is mounted to `/mnt` directory.

Here are some hints for porting an YaST module:

- When initializing the package manager (libzypp) use the `Installation.destdir` target. In normal system it is set to `/`, when running in a container it is set to `/mnt`.
- When your YaST module needs some additional packages then be careful when using the package manager. It depends whether you need the package in the container (`/`) or in the installed system (`/mnt`). If you need a package in the container it should be preinstalled in the container. In that case edit the respective `Dockerfile`.
- If you need to distinguish between running in an normal installed system or running in a container then check the `WFM.scr_chrooted?` value. For normal systems it returns `false`, when running in a management container it returns `true`.
- If the used library does not allow reading files from different root (`/mnt`) then a possible workaround is to copy the file inside the container or create a `/` → `/mnt` symlink. Each container run uses a new fresh instance, even if the file (or symlink) is not removed it will not affect the next run.

## Debugging

- YaST when running in the container logs to the usual `/var/log/YaST2/y2log` place in the host system, the log is preserved when the container exits
- If you need some additional tools in the container just run `zypper install` as usually

## Updating the image

After merging the changes in Git and submitting the package to YaST:Head you need to update the container image.

- Install the package in the container, add it to the `zypper install` command
- Include the desktop file name in the allowed list so the module is displayed in the YaST control center
