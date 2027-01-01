# CarlOS

```text
   ______           __ ____  _____
  / ____/___ ______/ // __ \/ ___/
 / /   / __ `/ ___/ // / / /\__ \
/ /___/ /_/ / /  / // /_/ /___/ /
\____/\__,_/_/  /_/ \____//____/  v1.0(x64)

Carlos's Advanced Reliable Little Operating System
Written from scratch by Carlos. If it breaks, blame Carl.
```

CarlOS is an operating system written from scratch in C and assembly (started in 2012–13, expanded in 2026). It has its own kernel, a Windows-style desktop, a C library, and a POSIX shell and utilities. This repository hosts bootable disk images and demo videos.

- **Latest — 64-bit (`x86_64`, UEFI + GPT + SMP):** [CarlOS v1.0(x64)](https://github.com/Dongbin-dev/CarlOS-releases/releases/latest)
- **Legacy — 32-bit (`i686`, Legacy BIOS):** [CarlOS v1.0](https://github.com/Dongbin-dev/CarlOS-releases/releases/tag/v1.0)

**[Download CarlOS and get the demo videos](https://github.com/Dongbin-dev/CarlOS-releases/releases/latest)** · [Quick start (x64)](#quick-start-64-bit-uefi) · [Quick start (32-bit)](#quick-start-32-bit-legacy-bios)

![CarlOS desktop](manual/shots/desktop.png)

## Screenshots

| Firefox 153 ESR | Emacs 31.1 |
| :---: | :---: |
| ![Firefox running on CarlOS v1.0(x64)](manual/shots/firefox.png) | ![Emacs running on CarlOS v1.0(x64)](manual/shots/emacs.png) |
| **Media Player (FFmpeg 9.1)** | **MyEditPlus** |
| ![Media Player playing the CarlOS demo](manual/shots/mediaplayer.png) | ![MyEditPlus editing a C program](manual/shots/myeditplus.png) |

## Highlights (v1.0 x64)

- **64-bit kernel and drivers:** Native PE32+ UEFI loader (`BOOTX64.EFI`), GPT + write-back FAT32, 4-core SMP, higher-half ELF64 kernel, NVMe and SATA AHCI, xHCI/EHCI USB, Ethernet, Wi-Fi (Intel Wireless-AC 9560 + Broadcom BCM43228), USB Bluetooth (HID & A2DP), Intel HD Audio, and uACPI 7.0.0.
- **Desktop apps:** Native ELF64 desktop (`GUI64.ELF`) with Explorer, Terminal (`sh`, core Unix utilities, `man`), Notepad, Paint, Calculator, Minesweeper, MyEditPlus, Media Player, Browser, TaskManager, Search, System Setup (`setup`), and a Chinese Pinyin input method.
- **Software ports:** Native x64 dynamic linker (`ld.so`, `libc.so`, `libm.so`), Firefox 153.7 ESR (multi-core WebRender/Stylo, JS JIT, AV1, HD Audio), Emacs 31.1 (vterm, tree-sitter, Hunspell, native compilation), GCC 16.2 + Binutils 2.47 (`mkCarlOS` self-hosting), FFmpeg 9.1, Git 2.56.1, curl 8.23.0, awk, and NASM.
- **Runs on real hardware:** Verified in QEMU (OVMF UEFI) and on a Lenovo ThinkPad Twist S230u (UEFI USB boot, SSD installation, Firefox over Wi-Fi, Emacs, and Bluetooth mouse).
- **Known hardware issues:** Sleep is disabled by default on x64 bare metal because ThinkPad Twist S230u and X1 Extreme Gen 1 can resume with a dark panel; Wi-Fi throughput on X1 Extreme Gen 1 is not confirmed fixed.

## Quick start (64-bit UEFI)

1. Download `c-x64.img.xz` and `SHA256SUMS` from the release page. Verify the downloaded archive, then extract it:

   ```bash
   awk '$2 == "c-x64.img.xz"' SHA256SUMS | shasum -a 256 -c && xz -dk c-x64.img.xz
   ```

2. Run in QEMU with UEFI firmware (macOS):

   ```bash
   OVMF_CODE=${OVMF_CODE:-/opt/homebrew/share/qemu/edk2-x86_64-code.fd}
   qemu-system-x86_64 -machine q35 -cpu max -smp 4 -m 8192 -vga std -rtc base=localtime \
       -drive "if=pflash,format=raw,readonly=on,file=$OVMF_CODE" \
       -drive file=c-x64.img,format=raw,if=none,id=nv0 -device nvme,drive=nv0,serial=CARLOS01 \
       -netdev user,id=net0 -device e1000e,netdev=net0 \
       -audiodev coreaudio,id=snd0 -device intel-hda -device hda-duplex,audiodev=snd0
   ```

   On Linux, set `OVMF_CODE` to your system's `OVMF_CODE.fd` (for example `/usr/share/OVMF/OVMF_CODE.fd`) and replace `coreaudio` with `pipewire`, `pa`, or `alsa`. Add `-snapshot` to keep `c-x64.img` unmodified.

3. Boot from a USB stick on a real PC (UEFI boot, Secure Boot disabled; unsigned bootloader, no legacy BIOS support):

   ```bash
   # macOS (check diskutil list for N):
   sudo dd if=c-x64.img of=/dev/rdiskN bs=4m

   # Linux (check lsblk for sdX):
   sudo dd if=c-x64.img of=/dev/sdX bs=4M status=progress conv=fsync
   ```

## Quick start (32-bit Legacy BIOS)

For the frozen 32-bit `i686` release (`c.img.xz`), see [CarlOS v1.0](https://github.com/Dongbin-dev/CarlOS-releases/releases/tag/v1.0).
