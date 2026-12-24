# SerialFlow Studio

**Version 2.0.1 | Windows x64 | Offline desktop application**

SerialFlow Studio helps embedded developers monitor serial traffic, test modem commands and inspect device responses across multiple COM ports.

[Download Windows installer](https://github.com/satish2707/SerialFlow_Studio/releases/download/v2.0.1/SerialFlow-Studio-Setup-2.0.1.exe) · [Read the PDF manual](SerialFlow_Studio_User_Guide.pdf)

## New in 2.0.1

- UTF-8 and ASCII terminals join fragmented reads into one row per message. Scroll horizontally to inspect long lines.
- Toggle **RX/TX** labels independently of timestamps. The packet viewer retains the original reads.
- Choose a preset baud rate or select **Custom** for a device-specific speed from 50 to 12,000,000 baud. Adapter support varies.
- A warning identifies all-zero reads so you can check the device speed and framing.

## Capabilities

| Workspace | Features |
| --- | --- |
| Terminal | Independent port tabs, device profiles, saved commands, repeat sends, raw file transfer and two-port bridging |
| AT tester | Editable Quectel, generic cellular, SIMCom and ESP-AT presets, response timing, errors and timeouts |
| Protocols | Modbus RTU coil and register access, DWIN VP reads and writes, frame preview |
| Inspection | Live sensor charts, byte inspection, HEX and float conversion, CRC and checksums |
| Recording | Separate TX and RX logs, timestamped text or CSV, raw binary, rotation and local log viewer |

## Quick start

1. Install SerialFlow Studio on 64-bit Windows with Microsoft Edge WebView2 Runtime and the appropriate USB adapter driver.
2. Select **Open demo port** to try simulated readings. In **AT tester**, run `AT+CSQ` for a simulated signal response.
3. For hardware, disconnect the demo, select the device's COM port and match its serial settings before connecting. Verify the device model and destination before issuing commands or writes.

No account or network connection is required to run the application. Logs and saved settings remain on the local PC. The demo and automated tests do not certify compatibility with a specific hardware model.

## Verify the installer

SHA-256: `583046dba0541d215d0774b87d1ab0465f7c0339cc69153169ba303921fa1c37`

Copyright Satish Kanawade. All rights reserved.
