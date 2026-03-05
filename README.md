# BeeOS

A bare-metal x86 bootloader and operating system written in 16-bit x86 assembly (NASM). BeeOS boots directly from a floppy disk image, provides an interactive sector loader, and includes a sample program — a decimal-to-binary converter.

---

## Overview

BeeOS is a two-stage bootloader that runs in real mode on x86 hardware (or an emulator). The first stage fits in the standard 512-byte MBR and hands off control to a second stage, which provides an interactive interface for loading and executing programs stored on the floppy disk.

A sample program (`menu.asm`) is included to demonstrate the system: it reads a decimal number from the user and displays its 16-bit binary representation.

---

## Project Structure

```
.
├── boot.asm      # Stage 1 bootloader (fits in MBR, 512 bytes)
├── boot.bin      # Compiled bootloader binary
├── main.asm      # Stage 2 bootloader (sector loader interface)
├── menu.asm      # Sample program: decimal-to-binary converter
└── menu.bin      # Compiled sample program binary
```

---

## How It Works

### Stage 1 — `boot.asm`
- Loaded by the BIOS at address `0x7C00`
- Reads 8 sectors from the floppy disk into memory starting at `0x7E00`
- Jumps to the Stage 2 bootloader

### Stage 2 — `main.asm`
An interactive sector loader that prompts the user for:

| Field      | Description                              |
|------------|------------------------------------------|
| `SIDE`     | Floppy disk side (0 or 1)                |
| `TRACK`    | Track number (1–18)                      |
| `SECTOR`   | Sector number (0–79)                     |
| `SEC CT`   | Number of sectors to read (0–30)         |
| `ADDRESS`  | Memory address to load into (`seg:off`)  |

After loading, it jumps to the specified address to execute the loaded program.

### Sample Program — `menu.asm`
A decimal-to-binary converter that:
- Accepts a decimal number up to 65535 (16-bit)
- Converts it to a 16-bit binary string and displays the result
- Supports backspace for input correction
- Press **ESC** to return to the Stage 2 bootloader, or any other key to convert another number

---

## Requirements

- [NASM](https://www.nasm.us/) assembler
- An emulator such as [QEMU](https://www.qemu.org/) or [Bochs](https://bochs.sourceforge.io/), or real x86 hardware with a floppy drive

---

## Building

Assemble the bootloader:
```bash
nasm -f bin boot.asm -o boot.bin
```

Assemble the sample program:
```bash
nasm -f bin menu.asm -o menu.bin
```

---

## Running

Boot the image with QEMU:
```bash
qemu-system-x86_64 -fda boot.bin
```

Once booted, use the Stage 2 interface to load `menu.bin` from the floppy at the appropriate sector address, then press any key to execute it.
