Epson ESC/P-R CUPS 2.4.21 Compatibility Fix

A community-maintained compatibility fix for Epson ESC/P-R inkjet printers affected by a regression in CUPS 2.4.21.

The Problem

After upgrading to CUPS 2.4.21, some Epson printers using the ESC/P-R driver (version 1.8.10) may produce completely blank pages.

The printer accepts print jobs and feeds paper, but no actual content is printed.

The root cause is an incompatibility in the raster data reading mechanism between CUPS 2.4.21 and the Epson ESC/P-R driver.

The Fix

This project applies a compatibility patch to the original Epson ESC/P-R 1.8.10 source code.

The patch changes:

c
#define CUPS_READ_LINE 128


to:

c
#define CUPS_READ_LINE 1


This avoids the problematic multi-line raster read operation and restores compatibility with CUPS 2.4.21.

Prebuilt Debian Package

A prebuilt Debian package is provided for convenient installation:

printer-driver-escpr_1.8.10-1_amd64.deb

Installation

Download the .deb package from the GitHub Releases section and install it using:

bash
sudo apt install ./printer-driver-escpr_1.8.10-1_amd64.deb


Restart CUPS:

bash
sudo systemctl restart cups

Supported Environment
Debian Sid
Debian-based Linux distributions
CUPS 2.4.21
Epson ESC/P-R driver 1.8.10
AMD64 architecture
Important

This is an unofficial community compatibility fix.

It is not affiliated with, endorsed by, or supported by Epson or the OpenPrinting project.

The original Epson driver remains subject to its respective license. The compatibility patch and reproducer are provided under GPL-2.0-or-later.

Use at your own risk. Always keep a backup of your existing printer driver.
