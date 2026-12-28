# STM32 WebUSB DFU Firmware Dumper

A zero-dependency, single-file browser utility (`stm32_dfu_dumper.html`) for reading internal flash memory from STM32 flight controllers (STM32F405, F411, F722, F745/F765, H743) using the **WebUSB** and **Web Serial** APIs.

---

## Features Built

1. **Direct WebUSB DfuSe Flash Reader (`navigator.usb`)**
   - Implements the STMicroelectronics **DfuSe** protocol (`SET_ADDRESS_POINTER` `0x21`, block `UPLOAD` starting at `wValue = 2`, `GETSTATUS`, `CLRSTATUS`, and `ABORT`) directly in client-side JavaScript.
   - Supports presets for **STM32F405 (1 MB)**, **STM32F411 (512 KB)**, **STM32F722 (512 KB)**, **STM32F745 (1 MB)**, **STM32F765 (2 MB)**, and **STM32H743 (2 MB)**, plus custom start address and length inputs.
   - Reads `wTransferSize` from the DFU functional descriptor (block N maps to `address + (N-2) * wTransferSize`, so a wrong size silently corrupts the dump), and parses the bootloader's memory-layout string (`@Internal Flash /0x08000000/...`) to **clamp the read length to the real flash size** instead of stalling on an oversized preset.
2. **Automatic Bootloader Entry (`navigator.serial`)**
   - **Connect Device** reboots a board running normal firmware into DFU automatically: it opens the flight controller's serial port at `115200` baud, transmits Betaflight/INAV `MSP_REBOOT` with the *reboot-to-bootloader* payload (`$M<\x01\x44\x01\x44`; without the payload byte the FC just restarts into firmware) along with a `#`/`bl`/`dfu` CLI fallback, and listens for `0x0483:0xDF11` (`STM32 BOOTLOADER`) to enumerate on USB.
   - Automatically issues USB `DFU_DETACH` (`0x00`) if a device is connected in runtime DFU mode (`bInterfaceProtocol = 0x01`).
3. **Intel HEX (`.hex`) & Raw Binary (`.bin`) Export**
   - Defaults to **I32HEX (`.hex`)** using Extended Linear Address (`04`) records so dumped firmware can be loaded directly into Betaflight Configurator via **Load Firmware [Local]**.
   - Provides post-dump **Download .hex** and **Download .bin** buttons so either format can be saved without re-reading flash.
4. **Smart Trim Empty Flash**
   - Stops reading early once 16 KB of consecutive erased `0xFF` is detected past the initial 16 KB, trims trailing `0xFF` bytes, and omits empty `0xFF` records from `.hex` output to speed up transfers and reduce file size. Only `0xFF` is trimmed: trailing `0x00` can be real data (e.g. the `.data` load image). **Caveat:** anything stored *after* a 16 KB erased gap (some targets keep custom defaults or config at the end of flash) is not read; untick Smart Trim for a full-flash image.
5. **Post-Dump Verification**
   - Checks the first 4 KB for all-`0x00` or all-`0xFF` payloads to flag Readout Protection (**RDP**) or blank flash, decodes the ARM Cortex-M initial Stack Pointer (`SP`) and Reset Vector (flagging implausible values), and renders a hex dump preview.
6. **Light / Dark / Auto Theme Switcher**
   - Defaults to **Auto**, resolving to **Light** between `06:00` and `17:59` local time and **Dark** overnight (`18:00`–`05:59`), with `localStorage` persistence and safe `try/catch` fallbacks for sandboxed environments.

7. **English / Ukrainian Interface (EN / УКР)**
   - The language is picked automatically from the browser's language list (the first supported one wins, otherwise English). The EN / УКР switch in the header overrides it and the choice is remembered in `localStorage`. Everything is translated, including the activity log, status texts and the verification card, and it updates live when you switch.

8. **Exit DFU (run firmware)**
   - Leaves the bootloader without unplugging the board: sets the DfuSe address pointer to the start of flash, sends the zero-length manifest request and lets the bootloader jump into the application. The USB device then disappears, which is the expected result.

9. **Favicon**
   - An STM32 chip icon is embedded as a data URI, so the app stays a single self-contained HTML file.

---

## Quick Start

1. **Open Locally in Chrome / Edge:**
   - Open `stm32_dfu_dumper.html` directly in a top-level desktop Chromium tab (`file://` or `http://localhost:8000` via `python3 -m http.server`).
   - *Note:* WebUSB and Web Serial require a top-level secure context (`https://`, `http://localhost`, or local `file://`) and will not access hardware inside sandboxed preview iframes.
2. **Enter DFU Mode:**
   - Either hold the **BOOT** button while plugging in USB, **or** just plug in normally: choosing a board that is not in DFU in the **Connect Device** picker reboots it into the bootloader automatically.
   - Browsers only let a page open a USB device the user has explicitly granted, so after the automatic reboot the page opens the USB picker again by itself: pick `STM32 BOOTLOADER` when it appears in the list. If the original click has expired by then (Chrome allows about 5 seconds), a dialog asks for a click anywhere to open that picker. Likewise, if the browser has already expired the click that opened the USB picker, the button becomes **Select serial port to reboot FC** for one extra click (subsequent sessions can auto-connect).
3. **Connect & Dump:**
   - Click **Connect Device** and select `STM32 BOOTLOADER` (`0483:DF11`).
   - Select your MCU preset (default: `STM32F405 (1 MB)`), keep **Intel HEX (.hex)** and **Smart Trim Empty Flash** selected, and click **Dump & Download Firmware**.

---

## Platform & Hardware Notes

- **Device picker:** by default it lists any DFU device plus every USB device from STMicroelectronics, Artery, GigaDevice and Geehy, so a board running normal firmware (`0483:5740`) is visible too. Selecting one that is not in DFU mode explains how to enter DFU instead of failing silently; tick *Show every USB device* only for unlisted VID/PIDs.
- **Windows Driver:** If `STM32 BOOTLOADER` does not appear or fails to claim in Chrome on Windows, use **ImpulseRC Driver Fixer** or **Zadig** to bind the `WinUSB` driver to `STM32 BOOTLOADER` (`0483:DF11`).
- **Linux Permissions:** Ensure your user has `udev` read/write permissions for USB device `0483:df11` (and `dialout` group membership for Web Serial).
- **Readout Protection (RDP):** Commercial/proprietary firmware with RDP Level 1 or 2 enabled cannot be read over DFU or SWD; the verification panel will report `Protected / Blank (RDP?)`.
