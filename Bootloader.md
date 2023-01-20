This page details the bootloader design and boot protocol for the Osmium Bootloader. It has been designed for the Aarch64 port with intensions to extend it as the bootloader for x86_64 in the future.

## Bootloader design

The bootloader itself will be a (relatively) simple UEFI application which will prepare the environment and provide the information for the OS kernel. This entails reading the bootloader configuration, reading the kernel, locating all information it needs, initializing the paging and so forth for the kernel and jumping to the kernel binary with all information placed in the appropriate places. See the bootloader protocol and bootloader configuration sections of this page.

## Bootloader configuration

The primary bootloader configuration file will be found at /boot/osmium/boot.toml on the same device as the bootloader itself. The following section describes the supported keys:

* timeout (integer): the amount of time the bootloader screen is displayed.
* default (string): the default OS entry to boot if none is selected by the user.
* <entry>.kernel (string): the (absolute) path on this device to the kernel binary, using / as a separator.



*TODO: finish this page*