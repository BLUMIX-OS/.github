# BLUMIX

<p align="center">
  <strong>Bringing modern computing to retro hardware.</strong>
</p>

BLUMIX-OS is an experimental, MINIX-inspired operating system ecosystem designed to turn the Super Nintendo Entertainment System (SNES) into a thin client connected to the computing power of a server.

By combining a microkernel-based operating system, an ESP32 communication bridge, and custom SNES software, BLUMIX explores a different approach to distributed computing and retro hardware integration.

**The idea is simple: let the SNES be the terminal, the ESP32 be the bridge, and the server do the computing.**

---

## Architecture

BLUMIX is divided into three independent components that work together as a distributed system.

```mermaid
flowchart TD
    A["BLUMIX Server<br/>x86 (i386)"] <-->|"USB"| B["BLUMIX ESP<br/>ESP32"]
    B <-->|"SNES hardware interface"| C["BLUMIX SNES<br/>Super Nintendo"]
```

### 1. BLUMIX Server

The server is the core of the ecosystem. It runs the BLUMIX operating system and provides the computing environment used by connected terminals.

- MINIX-inspired microkernel architecture.
- Designed exclusively for x86 (32-bit) processors, compatible with amd64 devices.
- POSIX compatibility.
- Kernel and system services.
- Driver and service isolation as an architectural objective.
- Provides the computing environment for connected clients.

**Architecture support:** i386 only (x86_64 with retro-compability). ARM and other server architectures are not currently targeted.

Repository: [blumix](https://github.com/BLUMIX-OS/blumix)

### 2. BLUMIX ESP

The ESP32 acts as the communication bridge between the SNES and the server.

Its purpose is to handle hardware interfacing and communication, allowing the console to interact with a modern computing environment without requiring it to implement the entire networking stack.

Repository: [blumix-esp](https://github.com/BLUMIX-OS/blumix-esp)

### 3. BLUMIX SNES

The SNES component provides the terminal-side software.

Instead of performing the main computing tasks locally, the console acts as a lightweight interface to the BLUMIX Server.

Repository: [blumix-snes](https://github.com/BLUMIX-OS/blumix-snes)

---

## Why Microkernel?

BLUMIX adopts a microkernel architecture inspired by MINIX.

We believe modern operating systems should prioritize isolation, security, and modularity. With the advancement of automated vulnerability discovery, reducing the amount of privileged code becomes increasingly important.

By designing drivers and system services to operate independently from the kernel, BLUMIX aims to reduce the impact of component failures and simplify maintenance.

Our goal is to build an operating system where components can be independently developed, replaced, and maintained.

## Project Structure

| Repository | Purpose |
|---|---|
| `blumix` | Server operating system and kernel |
| `blumix-esp` | ESP32 firmware and hardware interface |
| `blumix-snes` | SNES terminal software |

## Project Status

BLUMIX-OS is an experimental project under active development.

The architecture and individual components are evolving. Not all planned features are currently implemented.

## Name Origin

The name BLUMIX combines the identities of its creators with the project's architectural inspiration:

- **B** — Bruno
- **L** — Luis
- **U** — Unix
- **MIX** — Inspired by MINIX

## License

The project repositories are licensed under the GNU General Public License v3.0 (GPL-3.0).

## Documentation

Visit our official documentation:

**[docs.blumix.dpdns.org](https://docs.blumix.dpdns.org/)**

---

<p align="center">
  <strong>BLUMIX-OS</strong><br/>
  <i>Old hardware. New possibilities.</i>
</p>
