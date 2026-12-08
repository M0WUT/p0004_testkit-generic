# P0004 - Testkit Generic
Designs for rackmount testkit that will be reused across multiple projects
## KiCad PCB Projects
| Reference | Name | Description | Repo URL | Github Pages Status | Image | Github Pages URL |
| ---| ---| ---| ---| ---| ---| ---|
| P0004-PCB-001 | LCD Board | Front panel board featuring MCU and LCD | [Link](https://github.com/m0wut/p0004-pcb-001_lcd-board) | ![Github Pages deployment](https://github.com/m0wut/p0004-pcb-001_lcd-board/actions/workflows/main.yml/badge.svg) | ![Board image](https://m0wut.github.io/p0004-pcb-001_lcd-board/P0004-PCB-001-front.png) | [Link](https://m0wut.github.io/p0004-pcb-001_lcd-board) |
| P0004-PCB-002 | IO Board | Connector and power muxing board | [Link](https://github.com/m0wut/p0004-pcb-002_io-board) | ![Github Pages deployment](https://github.com/m0wut/p0004-pcb-002_io-board/actions/workflows/main.yml/badge.svg) | ![Board image](https://m0wut.github.io/p0004-pcb-002_io-board/P0004-PCB-002-front.png) | [Link](https://m0wut.github.io/p0004-pcb-002_io-board) |
| P0004-PCB-003 | CI Rig Board | Hardware to provide CI test functionality to AI agents | [Link](https://github.com/m0wut/p0004-pcb-003_ci-rig-board) | ![Github Pages deployment](https://github.com/m0wut/p0004-pcb-003_ci-rig-board/actions/workflows/main.yml/badge.svg) | ![Board image](https://m0wut.github.io/p0004-pcb-003_ci-rig-board/P0004-PCB-003-front.png) | [Link](https://m0wut.github.io/p0004-pcb-003_ci-rig-board) |
## Requirements Specifications
| Reference | Name | Description | URL |
| --- | --- | --- | --- |
| P0004-REQ-001 | LCD Board Requirements | LCD Board Requirements | [Link](https://github.com/m0wut/p0004_testkit-generic/blob/main/requirements/P0004-REQ-001_LcdBoardRequirements/P0004-REQ-001.md) |
| P0004-REQ-002 | System Requirements | Requirement for the generic test equipment module | [Link](https://github.com/m0wut/p0004_testkit-generic/blob/main/requirements/P0004-REQ-002_SystemRequirements/P0004-REQ-002.md) |
| P0004-REQ-003 | CI Rig PCB Requirements | Requirements for CI rig PCB | [Link](https://github.com/m0wut/p0004_testkit-generic/blob/main/requirements/P0004-REQ-003_CiRigPcbRequirements/P0004-REQ-003.md) |
## Software Projects
| Reference | Name | Description | URL |
| --- | --- | --- | --- |
| P0004-SW-001 | Generic Arduino Firmware | Firmware common to all GTE platforms | [Link](https://github.com/m0wut/p0004-sw-001_generic-arduino-firmware) |
| P0004-SW-002 | Claude Firmware | Experimental writing of the firmware using Claude Code | [Link](https://github.com/m0wut/p0004-sw-002_claude-firmware/tree/main/software/P0004-SW-002_ClaudeFirmware) |
| P0004-SW-003 | SCPI Manual Generator | Automatically generates PDF documentation for supported SCPI commands from comments in header files | [Link](https://github.com/m0wut/p0004-sw-003_scpi-manual-generator/tree/main/software/P0004-SW-003_ScpiManualGenerator) |
