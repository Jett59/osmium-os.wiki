This page details the design and protocol for the Beryllium bootloader. It has been designed for the Aarch64 port with intensions to extend it as the bootloader for x86_64 in the future.

## Bootloader Design

The bootloader itself will be a UEFI application which will prepare the environment and provide the information for the OS kernel. This entails reading the bootloader configuration, reading the kernel, locating all information it needs, initializing the paging and so forth for the kernel and jumping to the kernel binary with all information placed in the appropriate places. See the bootloader protocol and bootloader configuration sections of this page.

## Bootloader Configuration

The primary bootloader configuration file will be found at /boot/beryllium/boot.toml on the same device as the bootloader itself. The following section describes the supported keys: (. indicates a section)

* boot.timeout (integer): the amount of time (in seconds) the bootloader screen is displayed (unless the user presses a key).
* boot.default (string): the default OS entry to boot if none is selected by the user.
* \<entry\>.kernel (string): the (absolute) path on this device to the kernel binary for this entry, using / as a separator.
* \<entry\>.initial_ramdisk (string): the (absolute) path on this device to the initial ramdisk file for this entry, using / as a separator.

## Boot Protocol

There are two parts to this section: the state of the machine upon kernel entry (paging, registers etc.) and the request structures in the kernel (which may alter the machine state if necessary).

### Machine State

The machine state is obviously very architecture-specific, however they all will include a few common aspects. The kernel will have its sections mapped in the requested places (according to the ELF headers), boot information requests will be filled out and a region of memory will be mapped to hold any kernel information which can't be placed directly into the information requests. This additional area of memory may also include a bit of machine code which was used to finalize the page tables and enter the kernel. The stack (provided through the kernel's bootloader request structures) must be set up in a way which is compatible with the platform's [Application Binary Interface (ABI)](https://en.wikipedia.org/wiki/Application_binary_interface), enabling the kernel entrypoint to be written in a high-level language.

#### Aarch64 Machine State

Upon entry to the kernel, the [stack pointer (SP)](https://developer.arm.com/documentation/dui0801/a/Overview-of-AArch64-state/Stack-Pointer-register) register (SP_EL1) points to the stack specified in the boot request tags if present, otherwise it is set to the top of the lower-half address space (0x0001000000000000). 

The [memory management unit (MMU)](https://en.wikipedia.org/wiki/Memory_management_unit) is enabled, with the following [register values](https://developer.arm.com/documentation/ddi0595/2021-06/AArch64-Registers):

* Translation Table Base Register 0 ([TTBR0_EL1](https://developer.arm.com/documentation/ddi0595/2021-06/AArch64-Registers/TTBR0-EL1--Translation-Table-Base-Register-0--EL1-?lang=en)) is in an undefined state and needs to be initialized by the kernel, typically for user mode program memory.
* Translation Table Base Register 1 ([TTBR1_EL1](https://developer.arm.com/documentation/ddi0595/2021-06/AArch64-Registers/TTBR1-EL1--Translation-Table-Base-Register-1--EL1-?lang=en)) is initialized to the kernel's address space (this means that the kernel is required to be in the higher-half of memory)
* Translation Control Register ([TCR_EL1](https://developer.arm.com/documentation/ddi0595/2021-06/AArch64-Registers/TCR-EL1--Translation-Control-Register--EL1-?lang=en)) is initialised with:
  * TG0: 0b00 (4k granularity for TTBR0_EL1)
  * TG1: 0b10 (4k granularity for TTBR1_EL1)
  * T0SZ: 16  (48 bit virtual addresses (i.e. 256TB size offset of the memory region addressed by TTBR0_EL1))
  * T1SZ: 16  (48 bit virtual addresses (i.e. 256TB size offset of the memory region addressed by TTBR1_EL1))
* Memory Access Indirection Register ([MAIR_EL1](https://developer.arm.com/documentation/ddi0595/2021-12/AArch64-Registers/MAIR-EL1--Memory-Attribute-Indirection-Register--EL1-?lang=en)) is initialized with:
  * Entry 0: 0b00000000 (device memory, no gathering, no read-reordering, no early write acknowledgement)
  * Entry 1: 0b11111111 (Normal memory, Inner and Outer Write-Back Non-transient)

There will also be a recursive mapping in `TTBR_EL1`, so the first entry will point back to the `TTBR`.

Anything not specified here has an unknown value.

### Boot Request Protocol

There will be a section in the ELF binary named .beryllium, which must be marked as at least allocated and readable. This must begin with the beryllium kernel signature ("Beryllium Ready!"), followed by a series of structures, each aligned to an eight-byte boundary, each of differing length. Some request tags will be requests of the environment (I.E. no information must be placed in the request), some will be information requests which have space in the binary for the bootloader to drop the information and some will be information requests with the data in some region of memory designated through a pointer placed in the tag. The region where these additional pieces of information are stored shall be in some space after the end of the kernel's memory. Since this position may be (more-or-less) anywhere in the address space above the kernel, it is adviseable to either not use the virtual memory after the kernel, or else to unmap this region when all information has been read from it.

#### Boot Request Tags

Each tag begins with the following structure:

```rust
#[repr(C, align(8))]
struct BootRequestTag {
    tag_type: BootRequestTagType,
    size: u16, // Including the eight-byte alignment
    flags: u16,
}

#[repr(u32)]
enum BootRequestTagType {
    StackPointer = 0,
    MemoryMap = 1,
    FrameBuffer = 2,
    Acpi = 3,
    InitialRamdisk = 4,
}
```

Currently the only flag which is defined is bit 0, which means required (0) or optional(1). If a tag is marked as optional and the bootloader doesn't recognise it or is unable to provide it for another reason it will not modify the tag structure. If it is able to fulfil the request it will set this flag to 0 (as though it was required). If this flag is zero and the bootloader either doesn't recognise it or can't find the necessary information the bootloader will refuse to boot.

##### Stack Pointer Tag

This tag informs the bootloader where the stack is in memory.

```rust
#[repr(C, align(8))]
struct StackPointerTag {
    tag_type: BootRequestTagType, // = BootRequestTagType::StackPointer
    size: u16, // = 24 (64-bit) or 16 (32-bit)
    flags: u16,
    base: *mut u8,
    memory_size: usize,
}
```

base is the pointer to the first byte of the space reserved for the stack and memory_size specifies the length of this memory region. If the platform has a growing down stack, the stack pointer will be set to base + memory_size upon kernel entry, whereas it would simply be base on a growing-up stack (if there is such an architecture).

While it is legal to specify that this tag is optional, it doesn't really make sense and therefore this bit should be set to zero (although the kernel should still load if this flag is set).

This tag does not get written by the bootloader since it doesn't request any information.

##### Memory Map Tag

```rust
#[repr(C, align(8))]
struct MemoryMapTag {
    tag_type: BootRequestTagType, // = BootRequestTagType::MemoryMap
    size: u16, // = 24 (64-bit) or 16 (32-bit)
    flags: u16,
    base: *mut u8,
    memory_size: usize,
}
```

This tag requests that the bootloader find the memory map for the current system and provide the kernel with a pointer to it through this tag. Upon kernel entry, base will point to the memory map (in the virtual address space) and memory_size will give the size of this region (and must therefore be a multiple of the entry size).

Each entry in this region has the following structure:

```rust
#[repr(C)]
struct MemoryMapEntry {
    address: *mut u8,
    size: usize,
    memory_type: MemoryMapEntryType,
}

#[repr(u32)]
enum MemoryMapEntryType {
    Reserved = 0,
    Available = 1,
    EfiRuntime = 2,
    AcpiReclaimable = 3,
    Kernel = 4,
}
```

Out of all of the entry types, the only one which is freely usable is the Available type. EfiRuntime is required to remain in memory (according to the UEFI spec), AcpiReclaimable may be used after ACPI is enabled, Kernel is memory used by the kernel image and Reserved is anything else (off limits).

All memory which the bootloader allocates for the kernel's info (the memory map itself, page tables etc.) is marked as Kernel by the bootloader (this makes it unnecessary for the kernel to know the physical addresses of any of these structures).

##### Frame Buffer Tag

```rust
#[repr(C, align(8))]
struct FrameBufferTag {
    tag_type: BootRequestTagType, // = BootRequestTagType::FrameBuffer
    size: u16, // 40 (64-bit) or 32 (32-bit)
    flags: u16,
    address: usize,
    width: u32,
    height: u32,
    pitch: u32,
    bits_per_pixel: u32,
    red_byte: u8,
    green_byte: u8,
    blue_byte: u8,
}
```

This tag requests that the bootloader find a framebuffer with the prefered specifications (width, height and bits per pixel). If any of these three fields are zero, this indicates that the kernel doesn't care and the bootloader will simply pick one. `width` and `height` are expressed in pixels, but `pitch` is in bytes. `address` is the physical address of the framebuffer. `red_byte`, `green_byte` and `blue_byte` may not be specified here and are simply to make sure the kernel is able to write the pixels correctly. Likewise, `pitch` is not respected by the bootloader.

##### Acpi Tag

```rust
#[repr(C, align(8))]
struct AcpiTag {
    tag_type: BootRequestTagType, // = BootRequestTagType::Acpi
    size: u16, // 16 (64-bit) or 12 (32-bit)
    flags: u16,
    rsdt: usize,
}
```

Requests that the bootloader find the address of the ACPI structures and provide it to the kernel. The address is actually the address of the RSDT or XSDT, not the RSDP, since most of the information in the RSDP is unnecessary to the kernel or can be found through other means.

##### Initial Ramdisk Tag

```rust
#[repr(C, align(8))]
struct InitialRamdiskTag {
    tag_type: BootRequestTagType, // = BootRequestTagType::InitialRamdisk
    size: u16, // = 24 (64-bit) or 16 (32-bit)
    flags: u16,
    base: *mut u8,
    file_size: usize,
}
```

This tag, together with the initial_ramdisk key in the boot configuration, allows a kernel to request a file to be loaded from the disk for OS initialization. It will generally be formatted using some sort of simple filesystem, such as CPIO or USTAR.

`base` gives the (virtual) address where the kernel can find the data, and `file_size` gives the size of the data.
