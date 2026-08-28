## Overview

This repository contains supplementary information and resources for a microfluidic controller platform based on the plfluidic Python module. It is organized as follows:
- **application-software**: An extensive Python application that controls the microfluidic controller hardware and provides a configurable and scriptable user interface.
- **enclosure-cad**: STEP and STL files for 3D printing the controller enclosure. Links to the web-accessible Onshape source project is included.
- **hardware-bom**: A bill-of-materials for replicating the microfluidic controller.
- **solenoid-driver-pcb**: KiCAD design files for the custom PLRD1 solenoid driver PCB.
- **yocto-image**: An operating system compilation utility for generating a ready-to-use Raspberry Pi image with all required software.

Other supporting information including a build guide and operation instructions are published with the manuscript as supplementary information.

## Licensing

This work spans multiple domains and is therefore multi-licensed:

- **Hardware & Physical Designs:** Licensed under CERN-OHL-P v2 (see LICENSE-hardware.txt)
- **Firmware & Software Code:** Licensed under Apache License 2.0 (see LICENSE-software.txt)
- **Documentation & Protocols:** Licensed under CC BY 4.0 (see LICENSE-documentation.txt)