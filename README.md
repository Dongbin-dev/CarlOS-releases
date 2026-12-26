# CarlOS

```text
   ______           __ ____  _____
  / ____/___ ______/ // __ \/ ___/
 / /   / __ `/ ___/ // / / /\__ \
/ /___/ /_/ / /  / // /_/ /___/ / v1.0
\____/\__,_/_/  /_/ \____//____/

Carlos's Advanced Reliable Little Operating System
Written from scratch by Carlos. If it breaks, blame Carl.
```

CarlOS is a 32-bit x86 (`i686`) operating system written from scratch in C and assembly (started in 2012–13, expanded in 2026). It has its own kernel, a Windows-style desktop, a C library, and a POSIX shell and utilities. This repository hosts bootable disk images and demo videos.

**[Download CarlOS and get the demo videos](https://github.com/Dongbin-dev/CarlOS-releases/releases/latest)** · [Quick start](#quick-start)

![CarlOS desktop](manual/shots/desktop.png)

## Screenshots

| Firefox 153 ESR | Emacs 31.1 |
| :---: | :---: |
| ![Firefox running on CarlOS](manual/shots/firefox.png) | ![Emacs running on CarlOS](manual/shots/emacs.png) |
| **Media Player (FFmpeg 9.1)** | **MyEditPlus** |
| ![Media Player playing the CarlOS demo](manual/shots/mediaplayer.png) | ![MyEditPlus editing a C program](manual/shots/myeditplus.png) |

## Highlights

- **Kernel and drivers:** Preemptive multitasking, FAT32 with long filenames, USB, SATA AHCI, Ethernet, Wi-Fi, Bluetooth, and ACPI sleep and resume.
- **Desktop apps:** Explorer, Terminal, Notepad, Paint, Calculator, Minesweeper, MyEditPlus, Media Player, and a Chinese Pinyin input method.
- **Software ports:** Firefox, Emacs, GCC and binutils, FFmpeg, Git, and curl. CarlOS can rebuild its own kernel and desktop with `mkCarlOS`.
- **Runs on real hardware:** Tested in QEMU and on a Lenovo ThinkPad Twist S230u with USB boot, SATA installation, Wi-Fi, a Bluetooth mouse, and sleep and resume.

## Quick start

1. Download `c.img.xz` and `SHA256SUMS` from the release page. Verify the downloaded image, then extract it:

   ```bash
   awk '$2 == "c.img.xz"' SHA256SUMS | shasum -a 256 -c && xz -dk c.img.xz
   ```

2. Run in QEMU (macOS):

   ```bash
   qemu-system-i386 -m 8192 -vga std -rtc base=localtime -boot c \
       -drive file=c.img,format=raw,if=ide,index=0 \
       -audiodev coreaudio,id=snd0 -device AC97,audiodev=snd0
   ```

   On Linux, replace `coreaudio` with `pipewire`, `pa`, or `alsa`; `-m 2048` or more also works.

3. Boot from a USB stick on a real PC (Legacy/CSM BIOS boot):

   ```bash
   # macOS (check diskutil list for N):
   sudo dd if=c.img of=/dev/rdiskN bs=4m

   # Linux (check lsblk for sdX):
   sudo dd if=c.img of=/dev/sdX bs=4M status=progress conv=fsync
   ```
