# OriginFx

**A desktop companion for the Celestron Origin telescope.**

OriginFx brings telescope control, imaging and observing preparation together
in a desktop application. Connect to an Origin on your local network to control
an observing session, or explore catalogs and prepare plans offline.

> **Development and testing:** OriginFx is a work in progress, not a finished
> production release. Features and supported workflows may change, and not every
> operation has been verified on every telescope, firmware version or platform.

## What you can do

- Connect to an Origin, monitor its status and control telescope operations.
- Find targets in built-in and personal catalogs, then prepare observing plans
  and telescope imaging lists.
- Capture and download images, inspect image quality, and work with snapshots
  and calibration data.
- Plan offline using observing recommendations, and connect Stellarium for
  target intake.
- Browse comet and minor-body catalogs and estimate observing windows. These
  moving-object entries are currently for planning and information: GoTo,
  imaging and scheduling for them are not enabled.

The interface supports English, German, French and Spanish, following the
computer's language settings.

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

## Getting started

OriginFx is being tested as portable, platform-specific ZIP packages for
Windows x86-64, Linux x86-64 (glibc), macOS Intel and macOS Apple Silicon.
Each package includes its own Java runtime. Extract the entire package before
launching it; the launcher, libraries and runtime must remain together.
Packages are not signed or notarized installers.

The project's quick-start and volunteer testing guides are being reviewed
separately. For an initial test, obtain a package and the corresponding guides
from the project maintainer. A packaged platform is not, by itself, a claim of
from the project maintainer. A packaged platform is not, by itself, a claim of
complete testing on that platform.

## Project status and licensing

This repository is intended for publishing pre-built releases and patches.
The software is provided under a freeware license, see the included LICENSE file for details. The source code is not currently published.
