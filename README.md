# CarlOS Releases

```
   ______           __ ____  _____
  / ____/___ ______/ // __ \/ ___/
 / /   / __ `/ ___/ // / / /\__ \
/ /___/ /_/ / /  / // /_/ /___/ / v1.0
\____/\__,_/_/  /_/ \____//____/

Carlos's Advanced Reliable Little Operating System
Written from scratch by Carlos. If it breaks, blame Carl.
```

Prebuilt bootable disk images and demo videos for **CarlOS**, a 32-bit x86 (`i686`) operating system written from scratch in C and assembly (2012–13, expanded in 2026) with its own kernel, Windows-style desktop GUI, C library, POSIX utilities, and ports of Firefox 153 ESR, Emacs 31.1, GCC 16.2 (self-hosting), FFmpeg 9.1 Media Player, git, and curl.

Download the latest image and demo videos from the [Releases](https://github.com/Dongbin-dev/CarlOS-releases/releases) page.

## Quick Start

1. Download `c.img.xz` and `SHA256SUMS` from the release page, extract, and verify:

```bash
xz -dk c.img.xz
shasum -a 256 -c SHA256SUMS
```

2. Run in QEMU (macOS):

```bash
qemu-system-i386 -m 8192 -vga std -rtc base=localtime -boot c \
    -drive file=c.img,format=raw,if=ide,index=0 \
    -audiodev coreaudio,id=snd0 -device AC97,audiodev=snd0
```

(On Linux, replace `coreaudio` with `pipewire`, `pa`, or `alsa`; `-m 2048` or more also works.)

3. Boot from a USB stick on a real PC (Legacy/CSM BIOS boot):

```bash
# macOS (check diskutil list for N):
sudo dd if=c.img of=/dev/rdiskN bs=4m

# Linux (check lsblk for sdX):
sudo dd if=c.img of=/dev/sdX bs=4M status=progress conv=fsync
```
