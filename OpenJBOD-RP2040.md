# OpenJBOD RP2040

The OpenJBOD RP2040 is a mini-ITX-compatible board, the main features of which include:

- An RP2040 microcontroller
- A PCI-e slot for powering standalone SAS expanders with 3.3v and 12v power
- A W5500 NIC
- The ability to control a power supply via the ATX-24 header
- An EMC2301 fan controller with attached headers

The board is licensed under the CERN-OHL-P-2.0 license, with the KiCad and production files available on [GitHub](https://github.com/openjbod/rp2040).

## How to use

If you need to flash software onto your board (for example if it was shipped without software or if you ordered a batch from a PCB house yourself) you should plug the board into USB and do this first before installing it in a case. Note that you can still do it in a case, but it is easier to do outside of it.

If your board is already flashed, you will just need to install it into your case, plug in the 24-pin ATX connector and the board will power on when the power supply is turned on.

From here, you can continue to the OpenJBOD Software configuration (link here when the article is written)

## Development

The OpenJBOD RP2040 board was designed with KiCad 8.0.2. Please ensure your version of KiCad is at least 8.0.2 to prevent issues opening the project. While there is no specific style-guide, you should as best as possible match the existing schematic formatting if you plan to contribute changes to the project.