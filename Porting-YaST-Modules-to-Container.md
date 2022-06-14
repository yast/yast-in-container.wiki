# How to Make an YaST Module to Work in a Container

Here is a short documentation describing how to port an YaST module to container environment so it can manage the host system.

## Pre-requisites

- Install a virtual machine with openSUSE Leap 15.4 or SLE-15-SP4 (there are no special requirements, install the desktop environment you prefer)
- Using a virtual machine is recommended, there is a high risk of breaking the system, it might easily happen that part of the configuration will be save into the host system and the other part into the container. That might easily turn your system into inconsistent state.
- In the virtual machine install install a container run time, both Docker and Podman are currently supported by the `yast-in-container` package. Using Podman is slightly easier as it does not need any setup and does not require a running service.
- Just run `zypper install podman`  (if you use SLE you have to enable the "Containers" module)