# 📡 HC-12 433MHz Wireless Serial Transceiver (Linux + FTDI)

Experiments and test implementations for UART wireless communication using the **HC-12 (SI4463)** RF module interfaced with a Linux host via an **FTDI USB-to-TTL serial converter** (e.g., FT232RL on `/dev/ttyUSB0`).

---

## 🔌 Hardware Pinout & Wiring (HC-12 ↔ FTDI FT232RL)

> **Important Hardware Configuration:**
> * **Jumper at 5V (Mandatory):** Set the FTDI voltage selection jumper strictly to **5V** to match the USB bus power supply and prevent current brownouts during `+20dBm` (~100mA) RF transmission bursts (the HC-12 operates from 3.2V to 5.5V and includes an internal 1kΩ protection resistor on RXD).
> * **Software Mode Switching (`DTR` → `SET`):** Connect the FTDI **DTR** pin directly to the HC-12 **SET** pin to programmatically switch between **AT Command Mode** and **Transparent Data Mode** from Linux (`ioctl` / `TIOCM_DTR` in C or `ser.dtr` in Python).

| HC-12 Pin | Function | FTDI USB-TTL Pin | Notes |
| :--- | :--- | :--- | :--- |
| **VCC** | Power Supply | `VCC` (`5V`) | FTDI jumper must be set to **5V**. Add a `100µF–1000µF` decoupling capacitor across VCC/GND for stable TX bursts. |
| **GND** | Ground | `GND` | Common ground required. |
| **RXD** | UART Receive | `TXD` | Cross-connect (`RXD` → `TXD`). 5V tolerant via internal 1kΩ resistor. |
| **TXD** | UART Transmit | `RXD` | Cross-connect (`TXD` → `RXD`). |
| **SET** | Mode Control | `DTR` | Controlled via software:<br>**DTR Asserted (`LOW` / `0V`):** AT Command Mode (9600 bps).<br>**DTR De-asserted (`HIGH` / `5V`):** Transparent Data Mode. |

---

## ⚙️ Common AT Commands

To enter AT Command Mode via software: assert **DTR** (pulls `SET` to **LOW**), wait `~40ms`, and communicate at **9600 bps, 8N1**. De-assert **DTR** (pulls `SET` to **HIGH**) and wait `~80ms` to return to normal transparent transmission.

| Command | Description | Default / Example |
| :--- | :--- | :--- |
| `AT` | Test communication | Returns `OK` |
| `AT+RX` | Query all current parameters | Returns Baud, Channel, Mode, Power |
| `AT+Bxxxx` | Set UART baud rate | `AT+B9600` (1200 to 115200) |
| `AT+Cxxx` | Set RF channel (`001`–`127`) | `AT+C001` (433.4 MHz; +400 kHz per step) |
| `AT+FUx` | Set transmission mode (`FU1`–`FU4`) | `AT+FU3` (General purpose, up to 1000m) |
| `AT+Px` | Set TX power level (`1`–`8`) | `AT+P8` (+20 dBm / 100 mW max) |
| `AT+V` | Check firmware version | Returns firmware info |
| `AT+DEFAULT` | Restore factory defaults | `9600 bps`, `CH001`, `FU3`, `+20dBm` |

---

## 🖥️ Quick Linux Serial Test (FTDI Driver)

### 1. Verify FTDI detection & permissions
Linux loads the `ftdi_sio` kernel driver automatically and maps the adapter to `/dev/ttyUSB*`:
```bash
dmesg | grep -i ftdi
sudo usermod -aG dialout \$USER   # Required once (re-login to apply)
```

### 2. Interactive test via `picocom`
*(Note: By default, `picocom` asserts DTR upon opening the port, which automatically places the HC-12 into AT Command Mode. Use `--lower-dtr` or toggle DTR inside `picocom` with `Ctrl+A` `Ctrl+P` to switch modes).*
```bash
picocom -b 9600 /dev/ttyUSB0
```
*(Exit `picocom` with `Ctrl+A` followed by `Ctrl+X`)*

### 3. Build & Run C Implementation
```bash
gcc -Wall -Wextra serial_hc12.c -o bin/serial_hc12
./bin/serial_hc12 /dev/ttyUSB0
```

