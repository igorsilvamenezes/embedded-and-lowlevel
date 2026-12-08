# ⚙️ Embedded & Low-Level Systems Lab

> **Note:** This repository serves as a personal sandbox, study log, and proof-of-concept (PoC) archive for low-level programming, Linux internals, and embedded systems. Code here is focused on learning, hardware testing, and experimentation rather than production deployment.

## 📂 Repository Structure

The workspace is organized by target architecture, platform, and execution environment:

* **[`c-linux/`](./c-linux)** — POSIX system programming, sockets, multithreading (`pthreads`), file descriptors, serial communication (e.g., HC-12 radio), and C memory management.
* **[`python-linux/`](./python-linux)** — Linux system scripting, serial port interfaces (`pyserial`) for hardware debugging, raw sockets, and OS-level automation.
* **[`assembly-x86/`](./assembly-x86)** — Low-level x86/x86_64 assembly experiments, Linux syscalls, stack frames, and register manipulation (NASM/GAS).
* **[`raspberry-pi/`](./raspberry-pi)** — Embedded Linux development on Raspberry Pi SBCs (ARM), hardware interfacing via `libgpiod`, `/dev/i2c`, `/dev/spidev`, and C/Python daemons.
* **[`raspberry-pico/`](./raspberry-pico)** — Bare-metal microcontroller projects for RP2040/RP2350 using the Pico C/C++ SDK, Programmable I/O (PIO) state machines, DMA, and MicroPython.
* **[`avr/`](./avr)** — Bare-metal programming in C/Assembly for AVR microcontrollers (e.g., ATmega328P) using `avr-gcc` and `avrdude`, direct register manipulation, timers, and interrupts.
* **[`esp32/`](./esp32)** — IoT firmware prototypes, FreeRTOS tasks, Wi-Fi/BLE tests, and peripheral drivers using ESP-IDF and PlatformIO.
* **[`arduino/`](./arduino)** — Rapid hardware prototyping, sensor interfacing, and communication protocols (I2C, SPI, UART).

---

## 🛠️ Toolchains & Environment

Most experiments in this repository are built and tested on **Linux** using the following toolchains:

* **Compilers, Assemblers & Runtimes:** `gcc`, `g++`, `clang`, `nasm`, `avr-gcc`, `arm-none-eabi-gcc`, `Python 3`
* **SDKs, Frameworks & Libraries:** `Pico C/C++ SDK`, `ESP-IDF`, `PlatformIO`, `libgpiod`, `pyserial`
* **Build Systems:** `Make`, `CMake`, `Ninja`
* **Debugging & Analysis:** `gdb`, `gdb-multiarch`, `openocd`, `valgrind`, `objdump`, `strace`, `minicom` / `picocom`

---

## 🚀 General Usage

Each subdirectory is self-contained and includes its own `Makefile`, `CMakeLists.txt`, `requirements.txt`, or a brief `README.md` detailing pinouts and execution steps.

**Standalone C/Linux experiments:**
```bash
gcc -Wall -Wextra -O2 main.c -o bin/app
./bin/app
```

**Python/Linux experiments:**
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python3 main.py
```

---

## 🔒 Security Note

Sensitive configuration files (`secrets.h`, `.env`, Wi-Fi credentials, and API keys) are excluded via `.gitignore`. Where applicable, `.example` templates are provided to indicate required parameters.

