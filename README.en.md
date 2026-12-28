<div align="center">

# BMW Diagnostic Studio

**Independent, modern diagnostic software for BMW E-series vehicles.**

[![Windows x64](https://img.shields.io/badge/Windows-11%20x64-2476C5?style=flat-square&logo=windows&logoColor=white)](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases)
![Read only](https://img.shields.io/badge/Diagnostics-read%20only-1F9D78?style=flat-square)
![Development](https://img.shields.io/badge/Status-experimental-F0A356?style=flat-square)
[![Latest release](https://img.shields.io/github/v/release/iwhosts/bmw-diagnostic-studio-releases?label=Release&style=flat-square&color=407ACF)](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases)

[Magyar](README.md) · **English**

[**↓ Download Windows client**](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases/latest/download/BMWDiagnosticStudio-client.zip) · [Releases](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases) · [Installation](#installation) · [Features](#features) · [Support](#support)

</div>

![BMW Diagnostic Studio – E83 network map, simulation mode](assets/bus-map.png)

*Actual application screenshot from development version 0.2.0, using a simulated vehicle. The current application UI is Hungarian; this guide is available in English.*

## About

BMW Diagnostic Studio is a standalone diagnostic research application under development. The goal is to create an accessible and transparent diagnostic environment for BMW E-series vehicles. The first research profile is the **BMW X3 E83 3.0d (160 kW / 218 PS)**.

It **does not require INPA, ISTA, EDIABAS or proprietary BMW diagnostic data files to be installed**. It uses its own communication engine and an extensible ECU definition database.

> [!IMPORTANT]
> This is an experimental, read-only preview, not production-ready workshop software. Communication with real vehicles has not been fully validated. The simulator can be used without a vehicle or diagnostic cable.

## Installation

### 1. Download

Open the [Releases page](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases) and choose the latest published stable release.

Under **Assets**, download (or use the direct download link above):

`BMWDiagnosticStudio-client.zip`

This is the complete Windows client package. The `app.zip` and `manifest.json` files are intended for the updater; new users do not need to download them separately. GitHub's automatically generated *Source code* ZIP is not an installer.

The first Windows package (0.2.0) has been successfully built, tested, signed and published. Real vehicle testing and end-to-end update validation are still in progress.

### 2. Extract

Extract the entire ZIP into a writable folder. For example:

```text
%LOCALAPPDATA%\BMWDiagnosticStudio
```

Do not run the application directly from the ZIP or move individual files out of the extracted folder structure.

### 3. Launch

Run **start.bat** from the extracted folder. It opens the graphical launcher and starts the diagnostic application.

The distributed Windows client does not require a separate Python installation, a GitHub account or signing keys. The current package is a portable ZIP, not a setup wizard.

> [!NOTE]
> Update releases are digitally signed, but this is not the same as Microsoft Authenticode executable signing. Windows may display an unknown-publisher warning. Only use packages obtained from this repository and do not disable Windows security protections.

### 4. First use

Try **Szimulátor indítása** (Start simulator) first. The application identifies a virtual E83 and displays the vehicle-specific menus.

![Identification screen – interface detection and simulator](assets/identification.png)

For experimental testing on a real vehicle:

1. With the vehicle stationary and the engine switched off, connect a compatible FTDI K+DCAN interface in K-Line mode.
2. Turn on the ignition and close other diagnostic applications.
3. Check the selected COM port and experimental diagnostic mode.
4. Start the vehicle test. An unambiguous VIN match to a supported profile unlocks the vehicle-specific menus.

A failed read does not prove that an ECU is defective. Do not use the test while driving.

## Features

| Feature | Current status |
| :--- | :--- |
| Modern dark UI, icons and vehicle-specific navigation | Available |
| FTDI interface detection and manual COM port selection | Available |
| Local VIN decoding – supported E83 type codes | Available |
| VIN reading and ECU discovery on a real vehicle | Experimental |
| Direct DS2 / KWP communication over K-Line | Experimental |
| Graphical PT-CAN / K-Bus / D-Bus network map | Documentation-based E83 map |
| ECU response status and raw HEX data | Available / experimental hardware mode |
| Virtual vehicle and ECU simulator | Available |
| Live data graphs and CSV export | Simulated data only |
| JSONL communication log and offline frame validation | Available |
| Signed updates with user confirmation | Signed Windows release published; end-to-end update testing still required |

The map depicts a documented E83-family network, not the physically measured wiring of an individual car. A positive ECU response does not establish its exact variant, health or bus connection.

## Screenshots

| Control units | Live data |
| :---: | :---: |
| [![ECU list and HEX data](assets/ecu-list.png)](assets/ecu-list.png) | [![Simulated engine data](assets/live-data.png)](assets/live-data.png) |
| Selectable ECU list, response status, protocol and details. | Graphs for engine speed, rail pressure, boost pressure and coolant temperature. |

*The screenshots use simulated data, not measurements retrieved from a real vehicle.*

## System requirements

| | |
| :--- | :--- |
| Operating system | Windows 11, x64 |
| Installation | Extract complete ZIP; use a writable user folder |
| Diagnostic interface | Compatible FTDI K+DCAN cable in K-Line mode; separate driver may be required |
| Internet | Downloads and updates; not required for simulation |
| Vehicle | Initial research profile: BMW E83 X3 3.0d |

**Not currently supported:** D-CAN, ICOM, ENET, coding, flashing, fault code clearing, actuator tests and real live data. Other E-series vehicles are future research targets, not confirmed current compatibility.

## Automatic updates

The launcher checks for a new stable release on startup and every five minutes while the application is running. You must approve the download.

It verifies the release signature and SHA-256 package integrity. The new application is staged in a separate version directory and activated only after the running diagnostic application is closed normally. The previous version is retained; an early startup failure may trigger rollback. The updater does not force the vehicle test to close.

## Support

If you find a problem or the application cannot identify the interface, report it through [GitHub Issues](https://github.com/iwhosts/bmw-diagnostic-studio-releases/issues).

Useful details:

- Application version and Windows version.
- Interface type, COM port and selected protocol.
- A short description of the issue and, if needed, an anonymised log excerpt.

**Do not publish full VINs, personal data, licence keys, GitHub tokens or other confidential information.**

---

<div align="center">

[**↓ Download Windows client**](https://github.com/iwhosts/bmw-diagnostic-studio-releases/releases/latest/download/BMWDiagnosticStudio-client.zip) · [Magyar változat](README.md)

Independent development · Not an official BMW AG product or dealership diagnostic system.  
BMW is referenced solely to identify the intended vehicle compatibility.

</div>
