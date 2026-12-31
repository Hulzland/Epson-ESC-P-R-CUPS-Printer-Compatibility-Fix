# Epson ESC/P-R CUPS 2.4.21 Compatibility Fix

![Platform](https://img.shields.io/badge/platform-Linux-blue)
![Debian](https://img.shields.io/badge/Debian-Sid-red)
![CUPS](https://img.shields.io/badge/CUPS-2.4.21-orange)
![Driver](https://img.shields.io/badge/Epson_ESC%2FP--R-1.8.10-green)
![Architecture](https://img.shields.io/badge/architecture-amd64-lightgrey)
![License](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)

An unofficial community compatibility fix for Epson ESC/P-R inkjet printers affected by blank-page printing issues with CUPS 2.4.21.

## Problem

Some Epson printers using the Epson ESC/P-R driver version 1.8.10 may produce completely blank pages when printing with CUPS 2.4.21.

The printer accepts print jobs and feeds paper, but the printed pages contain no content.

This project provides a compatibility patch for the Epson ESC/P-R driver.

## Root Cause

The original Epson ESC/P-R driver uses the following setting:

    #define CUPS_READ_LINE 128

With CUPS 2.4.21, this multi-line raster read operation may fail.

The compatibility patch changes the setting to:

    #define CUPS_READ_LINE 1

This avoids the problematic multi-line raster read operation.

## The Fix

This project provides a compatibility patch for the original Epson ESC/P-R 1.8.10 driver.

Features:

- Fixes the CUPS 2.4.21 raster reading incompatibility.
- Addresses blank-page printing caused by this issue.
- Retains the original Epson ESC/P-R driver.
- Supports USB-connected Epson printers.
- Provides instructions for building a Debian package.
- Provides prebuilt Debian packages through GitHub Releases when available.

## Supported Environment

| Component | Version |
|---|---|
| CUPS | 2.4.21 |
| Epson ESC/P-R | 1.8.10 |
| Atlas | Debian | Ubuntu | 
| Architecture | AMD64 / x86_64 |
| Connection | USB |

Other Debian-based distributions may work but have not been fully tested.

## Tested Hardware

- Epson L565 Series (USB)

Additional printer models are welcome for testing.

## Installation

Download the Debian package from the [GitHub Releases](../../releases) section.

Install the package:

    sudo apt install ./printer-driver-escpr_1.8.10-1_amd64.deb

Restart CUPS:

    sudo systemctl restart cups

Check the printer status:

    lpstat -t

Print a test page:

    lp -d L565_Series /usr/share/cups/data/testprint

Replace L565_Series with your actual printer queue name.

## Building from Source

Install the required build dependencies:

    sudo apt update
    sudo apt install build-essential devscripts debhelper
    sudo apt build-dep printer-driver-escpr

Download the original Debian source package:

    mkdir -p ~/epson-build
    cd ~/epson-build
    apt-get source printer-driver-escpr

Enter the extracted source directory:

    cd epson-inkjet-printer-escpr-1.8.10

Apply the compatibility patch from this repository:

    patch -p1 < /path/to/epson-escpr-cups-2.4.21-fix/patches/cups-2.4.21-compatibility.patch

Verify the change:

    grep CUPS_READ_LINE src/wrapper.c

Expected output:

    #define CUPS_READ_LINE 1

Build the Debian package:

    dpkg-buildpackage -us -uc -b

The generated Debian packages will be located in the parent directory.

## Repository Structure

    epson-escpr-cups-2.4.21-fix/
    ├── README.md
    ├── LICENSE
    ├── patches/
    │   └── cups-2.4.21-compatibility.patch
    ├── source/
    │   └── README.md
    └── releases/
        └── README.md

## Disclaimer

This is an unofficial community project.

It is not affiliated with, endorsed by, or supported by Epson or OpenPrinting.

Epson is a trademark of Seiko Epson Corporation.

The original Epson driver remains subject to its respective license.

The compatibility patch and reproducer are provided under GPL-2.0-or-later.

Use this software at your own risk. Always keep a backup of your existing printer driver.

## Contributions

Bug reports, compatibility reports and additional printer testing are welcome.

When reporting an issue, please include:

- Linux distribution and version
- CUPS version
- Epson printer model
- Epson ESC/P-R driver version
- Connection type (USB or network)
- Printing test results

## Credits

Thanks to the original Epson ESC/P-R driver developers, Debian maintainers, and community members investigating the CUPS 2.4.21 compatibility issue.

---

Unofficial community fix – Epson ESC/P-R and CUPS 2.4.21
