This page details the bootloader design and boot protocol for the Osmium Bootloader. It has been designed for the Aarch64 port with intensions to extend it as the bootloader for x86_64 in the future.

## Bootloader Design

The bootloader itself will be a (relatively) simple UEFI application which will prepare the environment and provide the information for the OS kernel. This entails reading the bootloader configuration, reading the kernel, locating all information it needs, initializing the paging and so forth for the kernel and jumping to the kernel binary with all information placed in the appropriate places. See the bootloader protocol and bootloader configuration sections of this page.

## Bootloader Configuration

The primary bootloader configuration file will be found at /boot/osmium/boot.toml on the same device as the bootloader itself. The following section describes the supported keys:

* timeout (integer): the amount of time (in seconds) the bootloader screen is displayed.
* default (string): the default OS entry to boot if none is selected by the user.
* \<entry\>.kernel (string): the (absolute) path on this device to the kernel binary for this entry, using / as a separator.

## Boot Protocol

There are two parts to this section: the state of the machine upon kernel entry (paging, registers etc.) and the request structures in the kernel (which may alter the machine state if necessary).

### Machine State

The machine state is obviously very architecture-specific, however they all will include a few common aspects. The kernel will have its sections mapped in the requested places, boot information requests will be filled out and a region of memory will be mapped to hold any kernel information which can't be placed directly into the information requests. This additional area of memory may also include a bit of machine code which was used to finalize the page tables and enter the kernel. There will always be a valid stack, aligned to the necessary boundaries and set up in a way which is compatible with the platform's ABI, enabling the kernel entrypoint to be written in a high-level language.

#### Aarch64 Machine State

Upon entry to the kernel, the SP register points to the stack specified in the kernel information if present, otherwise it is set to the top of the lower-half address space (0x0000ffffffffffff). The MMU is enabled, TTBR0_EL1 points to a zeroed out page and TTBR1_EL1 is initialized to the kernel's address space (this means that the kernel is required to be in the higher-half of memory). TCR_EL1.TG0 and TG1 are initialized to 0b00 and 0b10 respectively (I.E. 4k granularity). TCR_EL1.T0SZ and T1SZ are initialized to 16 (i.e. 48 bit virtual addresses).

Anything not specified here has an unknown value.

### Boot Request Protocol

TODO
