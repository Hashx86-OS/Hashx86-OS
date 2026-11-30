
# Hashx86 Operating System

<p align="center">
  <img width="500" height="500" alt="Hashx86 logo" src="https://github.com/user-attachments/assets/e7a30385-11d8-454c-9654-6f251f28f610" />
</p>


**Status**: 🚧 This project is currently under development.

Hashx86 is a minimalistic operating system built for the **x86 architecture**. Designed primarily for educational and experimental purposes, it provides basic functionality and serves as a foundation for exploring OS concepts and low-level system programming.

Simple yet effective, Hashx86 focuses on core features without unnecessary complexity.

---

## 🔧 About

This project focuses on low-level system development, implementing core operating system functionalities such as:

- Interrupt Service Routines (ISRs)
- Physical Memory Management (PMM)
- Dynamic Kernel Heap (KHeap)
- Direct video memory manipulation (supports both VGA Text and VGA Graphics modes)
- High-resolution graphics rendering via VESA
- Hardware interaction through custom drivers
- Paging
- ELF binary loading and execution
- System call interface for custom binaries
- Multitasking with process and thread management
- Basic event handling
- Widget-based GUI framework
- GUI performance optimization using draw caching
- Support for dynamic resolution switching via dynamic drivers
- HDD driver implementation
- FAT32 filesystem support (via FatFs R0.16)
- IPv4 networking via lwIP over RTL8139 and Intel 82540EM/e1000 (ARP, ICMP, DHCP, DNS, UDP, TCP)
- User-space BSD-style socket API (`libhx86/Hx86/Hnet`)
- User-space DNS resolution and certificate-validated TLS 1.2 (mbedTLS)
- DMA / PCI driver framework
- Audio driver support
- Task State Segment (TSS) integration

### Project History

Hashx86 began in July 2024 as an independent exploration of x86 architecture and operating system development.
The original implementation was developed without third-party libraries. As the project evolved, development migrated to this organization repository to support its continued growth and maintenance.

The legacy repository preserves the original commit history and early implementations, documenting the project's technical evolution from its inception.

**Legacy Repository:** [View original repository](https://github.com/sdmdg/Hashx86)

---

## 🖼 Demonstrations

- 📺 **Full System Demonstration**

  A full video demonstration of Hashx86 OS.

  https://github.com/user-attachments/assets/943c6e01-8a59-48e3-9f32-55225d03b2d7

- 📺 **Concurrency & Kernel Error Handling**

  https://github.com/user-attachments/assets/63dbf463-cb2d-4e7b-83dc-c5fb6a2dcb69

- 🧪 **Early GUI (VGA Mode 320×200)**

  Initial implementation of the graphical interface using legacy VGA mode.

  https://github.com/user-attachments/assets/e4f244ec-4996-43c0-a84d-7cb74f135137

- 🧩 **Interrupt Service Routines**

  Custom ISRs tested for hardware event response and system stability.

  https://github.com/user-attachments/assets/859b1a6b-4d5c-47d7-a7fc-679594a35b53

---

## 🚀 Ready to Build Your Own OS?

Dive deep into the fundamentals of operating system development with our comprehensive tutorial series.

**👉 [Start the Tutorial Series](https://sdmdg.github.io/workshops/build-your-own-operating-system-from-scratch/)**

Learn to build your own digital world from the ground up!

---

## 🧪 Development Roadmap

Hashx86 is under active development. The roadmap separates working features
from areas that still need development and testing.

### Implemented

- [x] Desktop taskbar, application launcher, and dynamic display settings.
- [x] User-space applications, system calls, and process/thread scheduling.
- [x] User-process crash diagnostics and cleanup.
- [x] FAT32 storage and an installer for IDE/ATA disks.
- [x] DHCP, DNS, TCP/UDP sockets, and certificate-validated HTTPS.
- [x] Catalog-based App Store with verified application downloads.
- [x] AC97 playback, audio mixing, and streaming audio APIs.

### Next priorities

- [ ] Harden process teardown, memory isolation, and thread synchronization.
- [ ] Expand automated tests for crashes, recovery, networking, and audio.
- [ ] Improve GUI responsiveness, rendering performance, and input handling.
- [ ] Expand `libhx86` APIs, application examples, and developer documentation.
- [ ] Improve filesystem reliability and storage error recovery.
- [ ] Add USB support and drivers for additional storage, network, and audio hardware.

Implemented features remain experimental; broader hardware and VM testing is ongoing.

---

## 🛠 Build Instructions

The prerequisites below are for source builds on Linux. A published installer
ISO can be used directly in VirtualBox without installing the development tools.

> Source-build prerequisites:
>
> - `git`
> - `gcc` / `g++` with 32-bit multilib support (the OS builds with `-m32`)
> - GNU binutils (`ld`, `ar`, and `nm`)
> - `nasm` (assembly sources)
> - `make`
> - GRUB (`grub-mkrescue` / `grub-mkimage`, from `grub-common` and `grub-pc-bin`)
> - `xorriso` and `mtools` (ISO generation)
> - `clang-format` (for `make check-style`)
> - `qemu-system-i386` and `qemu-img` (for running the OS)
> - For the manual development disk: `qemu-nbd` (`qemu-utils`), `parted` / `partprobe`,
>   `mkfs.fat` (`dosfstools`), and `sudo`; the Linux host must support the `nbd` module

### 1. Clone the Repository

```bash
git clone https://github.com/Hashx86-OS/Hashx86-OS
cd Hashx86-OS
```

### 2. Install the OS

Choose one of the methods below:

**Option A: Quick Start (Recommended)**

- Download the installer ISO from the [Releases page](https://github.com/Hashx86-OS/Hashx86-OS/releases), then boot it to install the OS onto a disk.

To install onto an ATA disk in VirtualBox:

1. Create a new VM (e.g. *My Operating System*), OS type *Other/Unknown (32-bit)*, at least **1 GB RAM**. Apply the [VirtualBox configuration](#virtualbox-configuration) below before starting it.
2. Create a virtual **IDE (ATA)** hard disk (VDI, dynamically sized, at least **1 GB**) and attach it as the IDE **primary master**. The installer only targets ATA disks, so use an IDE controller rather than SATA.
3. Mount the downloaded **installer ISO** as the VM's **Optical Drive**.
4. Start the VM. The installer will format the ATA disk and install the OS.
5. After installation, eject the ISO from the Optical Drive and reboot the VM to boot the installed system.

**Option B: Manual Setup**

From the source checkout, create a development disk and boot ISO:

1. Create a 1 GB VirtualBox Disk Image (VDI):

    ```bash
    mkdir -p build
    make hddinit
    ```

2. Build the OS

    ```bash
    make build
    ```

3. Boot the OS in QEMU

    ```bash
    make runq
    ```

The initialization step recreates `build/HDD.vdi`; use `make build` for later
rebuilds. The supplied QEMU launcher currently starts without an audio device;
use the VirtualBox sound configuration below for playback.

To run a manual build in VirtualBox, attach `build/HDD.vdi` as the IDE primary
master and mount `build/kernel.iso` in the optical drive. Boot from the optical
drive and keep that ISO attached for subsequent boots: this manual disk setup
does not install a bootloader onto the VDI. The installer method above installs
the bootloader and can boot from disk after its ISO is ejected.

### VirtualBox configuration

Power off the VM before changing its virtual hardware. These settings match
Hashx86's current drivers on an x86 host:

| Settings page | Setting |
|---|---|
| General | Other / Unknown (32-bit); skip unattended installation if offered. |
| System → Motherboard | At least 1024 MB RAM; EFI/UEFI disabled (legacy BIOS). |
| System → Processor | 1 virtual CPU. |
| System → Motherboard → Pointing Device | PS/2 Mouse. |
| Display → Screen | VBoxVGA, 32 MB video memory, 3D acceleration disabled. |
| Storage | VDI attached to an IDE controller as primary master; ISO in the optical drive for the selected installation method. |

Hashx86 supplies its own display, network, and audio drivers; Guest Additions
are not required for this setup. See Oracle's
[VM settings reference](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html)
for the VirtualBox controls.

#### Network setup

1. Open **Settings → Network → Adapter 1** and enable the network adapter.
2. Set **Attached to** to **NAT**.
3. Set **Adapter Type** to **Intel PRO/1000 MT Desktop (82540EM)**. Expand
   **Advanced** if that field is hidden.
4. Enable **Cable Connected** and disable any additional network adapters for
   this setup.

The 82540EM is supported by Hashx86's e1000 driver. PCnet and virtio-net are
not supported by the current drivers. NAT provides DHCP and outbound internet
access through the host; no port forwarding is needed for App Store downloads.
With default NAT settings, the guest normally receives `10.0.2.15`, gateway
`10.0.2.2`, and DNS `10.0.2.3`. See Oracle's
[networking reference](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html).

Wait for DHCP to assign an address before opening the App Store. If it was
opened during network startup, use **Refresh** after the connection is ready.
If DNS still fails, check the adapter model, cable setting, and the host's
internet connection.

Networking and TLS also require the guest CPU to expose **RDRAND**. If the boot
log reports `[NET] disabled: hardware entropy is unavailable`, changing DNS
settings will not fix it: the host CPU and VM CPU configuration must provide
RDRAND. Keep the host clock correct as HTTPS certificate validation uses the
guest's RTC time.

#### Sound setup

1. Open **Settings → Audio** and enable audio.
2. Set **Host Audio Driver** to **Default**, or a working audio backend for your
   host platform.
3. Set **Audio Controller** to **ICH AC97** (Intel AC'97).
4. Enable **Audio Output**. Audio Input can remain disabled; the current driver
   provides playback.

Hashx86's audio driver targets Intel AC97 (`8086:2415`); Intel HD Audio and
SoundBlaster 16 are not supported. VirtualBox's host driver and guest controller
are separate settings, as described in Oracle's
[audio settings reference](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html).

After boot, the log should show the AC97 driver loading and reporting
`[AC97] Ready`. Test playback with a sound-producing application. If the driver
loads but playback is silent, check **Audio Output**, the host volume/mute
controls, and the selected host audio backend. For a manual build, ensure
`Hashx86/drivers/ac97.sys` was copied to the guest disk by `make hdd`.

---

## 📄 License

This project is licensed under the MIT License. See `LICENSE` for more details.

---

## 👤 Author

Hashx86 is developed and maintained by **[@sdmdg](https://github.com/sdmdg)**.  
Built with ❤️ for learning and having fun with bare-metal programming.

---

## ❤️ Special Thanks

This project wouldn’t have been possible without the help, guidance and inspiration from:

- **[Viktor Engelmann](https://www.youtube.com/watch?v=1rnA6wpF0o4&list=PLHh55M_Kq4OApWScZyPl5HhgsTJS9MZ6M)** – *Write your own Operating System* YouTube series  
- **[OSDev.org](https://wiki.osdev.org/Main_Page)** – Incredible community and resources for OS development  
- **[lowlevel.eu](https://lowlevel.eu)** – Excellent tutorials on low-level programming  


## 🎨 Credits

* **TLSF 3.1:** Two-Level Segregated Fit memory allocator by **mattconte** (BSD 3-Clause) — [github.com/mattconte/tlsf](https://github.com/mattconte/tlsf)

* **FatFs R0.16:** Generic FAT Filesystem Module by **ChaN** on [elm-chan.org](https://elm-chan.org/fsw/ff/)

* **stb_truetype.h:** Single-header TTF rasterizer by **Sean Barrett** (public domain) — [github.com/nothings/stb](https://github.com/nothings/stb)

* **Sun fdlibm:** Freely Distributable LIBM by **Sun Microsystems** (public domain) — [netlib.org/fdlibm](https://www.netlib.org/fdlibm/)

* **PDCLib:** Public Domain C Library by **the PDCLib contributors** (CC0) — [github.com/DevSolar/pdclib](https://github.com/DevSolar/pdclib)

* **lwIP 2.1.3:** Lightweight TCP/IP stack by **the lwIP contributors** (BSD 3-Clause) — [savannah.nongnu.org/projects/lwip](https://savannah.nongnu.org/projects/lwip/)

* **Mbed TLS 2.28.8:** TLS library by **The Mbed TLS Contributors** (Apache-2.0) — [github.com/Mbed-TLS/mbedtls](https://github.com/Mbed-TLS/mbedtls)

* **Mozilla CA Bundle:** Root certificate bundle distributed by **curl** (MPL-2.0) — [curl.se/ca/cacert.pem](https://curl.se/ca/cacert.pem)

* **BootUp Sound:** "New Notification 09" by **Universfield** on [Pixabay](https://pixabay.com/sound-effects/film-special-effects-new-notification-09-352705/)

---
