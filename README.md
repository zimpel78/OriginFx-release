# OriginFx

**A desktop companion for the Celestron Origin telescope.**

OriginFx brings telescope control, imaging and observing preparation together
in a desktop application. Connect to an Origin on your local network to control
an observing session, or explore catalogs and prepare plans offline.

## Project status and licensing

This repository is intended for publishing pre-built releases and patches. The source code is not currently published.
> **Development and testing:** OriginFx is a work in progress, not a finished
> production release. Features and supported workflows may change, and not every
> operation has been verified on every telescope, firmware version or platform.

The software is provided under a freeware license, see the following freeware license:

**IMPORTANT: THIS END USER LICENSE AGREEMENT (“EULA”) IS A LEGAL AGREEMENT BETWEEN YOU AND THE DEVELOPER OF ORIGINFX. READ IT CAREFULLY BEFORE DOWNLOADING AND USING ORIGINFX. IT PROVIDES A LICENSE TO USE ORIGINFX. BY DOWNLOADING AND USING ORIGINFX, YOU ARE CONFIRMING YOUR ACCEPTANCE AND AGREEING TO BECOME BOUND BY THE TERMS OF THIS AGREEMENT. IF YOU DO NOT AGREE TO BE BOUND BY THESE TERMS, DO NOT DOWNLOAD ORIGINFX.**

**Disclaimer & Trademarks:** This is an independent, unofficial software project and is not affiliated with, endorsed, or supported by Celestron Acquisition, LLC. "Celestron" and "Origin" are registered trademarks or trademarks of Celestron Acquisition, LLC in the United States and/or other countries. All product names are used strictly for identification and compatibility purposes.

**Grantor:** The developer is a not-for-profit hobby programmer, located in Germany. OriginFx primary internet address is www.github.com/originfx-release. \
**Product:** OriginFx is a software program designed to control the Celestron Origin smart telescope using a desktop computer.\
**Grant:** The developer hereby grants a nonexclusive license to use OriginFx on the following terms\
**Free License:** The user is allowed to use OriginFx unlimited in duration. This version of OriginFx requires no payment by the user to the developer.\
**Third-party licenses:** This license does not infringe upon the rights of third-party rights holders. Information regarding these rights can be found within the files of the third-party components used, or is listed separately in a THIRD-PARTY-NOTICES.txt file.\
**Technical support:** Because this license is granted to the user for no cost, the user is not entitled to free technical support from the developer.

**You may:**
- download, unpack and use all product elements included in OriginFx at as many computer you want;
- copy OriginFx only as a personal backup.

**You may not:**
- redistribute OriginFx or parts of OriginFx not covered by a third-party license accordingly;
- reverse-engineer, decompile, disassemble or otherwise attempt to derive the source code of OriginFx;
- sell licenses for the Product;
- include OriginFx or any parts of OriginFx in any other collection or other product.

**Title:** Title, ownership rights, and intellectual property rights in and to OriginFx and all components within it shall remain with the developer or the original copyright holders. OriginFx and all components within it are protected by the copyright laws of the European Union and international copyright treaties.

**Warranty and liability:** The developer excludes any warrants for OriginFx and all components within it, that your use of OriginFx will be uninterrupted or that its operation will be error free. In no event shall the developer or any contributors be liable to the licensed user for any special, indirect, incidental, or consequential damages, including (but not limited to) loss of revenues or loss of profits, damage to computers or the Celestron Origin telescope used with OriginFx.

**Safety:** For the user's personal safety, follow the instructions of the respective hardware manufacturer.

## What you can do

- Connect to an Origin, monitor its status and control telescope operations.
- Find targets in built-in and personal catalogs, then prepare observing plans
  and telescope imaging lists.
- Capture and download images, inspect image quality, and work with snapshots
  and calibration data.
- Plan offline using observing recommendations, and connect Stellarium for
  target intake.
- Browse comet and minor-body catalogs and estimate observing windows. These
  moving-object entries are for immediate capture and information, scheduling for them is not enabled.

The interface supports English, German, French and Spanish, following the
computer's language settings.

## Getting started

OriginFx is being tested as portable, platform-specific ZIP packages for
Windows x86-64, Linux x86-64 (glibc), macOS Intel and macOS Apple Silicon.
Each package includes its own Java runtime. Extract the entire package before
launching it; the launcher, libraries and runtime must remain together.
Packages are not signed or notarized installers.

The project's quick-start and volunteer testing guides are being reviewed
separately. For an initial test, obtain a package and the corresponding guides
from the project maintainer. A packaged platform, by itself, is not a claim of
complete testing on that platform.

## Screenshots

Status view of Origin telescope initialized in demo mode (device identifiers,
network address and observing coordinates are redacted):
![Status view of Origin telescope initialized in demo mode](screenshots/main-status.png)

The numbered toolbar buttons are:

| | | | |
|---|---|---|---|
| 1 | Session planner | 2 | Mosaic planner |
| 3 | Look up GoTo target | 4 | File manager |
| 5 | Calibration library | 6 | Camera control |
| 7 | Snapshot | 8 | Telemetry |
| 9 | Firmware update | 10 | Download telescope logs |
| 11 | Preferences | 12 | Emergency stop |
| 13 | Restart telescope | 14 | Power off telescope |

The controls on the left select and connect the telescope, start initialization,
and show connection, initialization, battery, storage and Stellarium status.
Hover over controls and indicators for tooltips.

The GoTo catalog includes bundled comet data and predicted observability:

![GoTo target lookup showing the bundled comets catalog and predicted observability](screenshots/catalog%20comets.png)

Capture analysis brings guiding and image-quality metrics together:

![Capture analysis showing image quality metrics over time](screenshots/quality%20imaging.png)

Build an observing plan by selecting targets, setting durations and reviewing
their positions in the camera field of view:

![Session planner with a target list and camera field-of-view preview](screenshots/session-planner.png)

For larger targets, the mosaic planner previews tile coverage and estimated
exposure:

![Mosaic planner showing a multi-tile plan for the Triangulum Galaxy](screenshots/mosaic-planner.png)

## Safety first

Follow the telescope manufacturer's instructions for setup, safe operation and
shutdown. OriginFx does not replace them.

- Never point the telescope at the Sun or use this software for solar observing.
  Keep people, cables and equipment clear of the moving telescope.
- A minimum-altitude limit is not collision protection or a complete
  Sun-avoidance system.
- Start disconnected and configure the observing site and time zone before
  connecting. Use one application at a time to control the telescope until you
  understand the interaction between clients.
- Closing OriginFx or disconnecting does **not** necessarily stop a telescope
  task. Stop the task explicitly and check the reported status.
- Demo initialization is **not** a simulator for all commands. Use disconnected
  planning for a no-movement introduction.
