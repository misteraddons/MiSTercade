# MiSTercade V1 firmware from before V1 2025

Use [MiSTercade V1 2025](../../mistercade_v1_2025/firmware/) for a new installation. This folder is for boards that stay on the older firmware.

`mistercade_firmware_updater.sh` downloads its two files from this folder and installs `MiSTercade_FW-latest.bin`, the version of 10 January 2024.

1. Copy `mistercade_firmware_updater.sh` to the `Scripts` folder on the MiSTer SD card.
2. Power off and place the jumper on the `STM32 DFU` header pins.
3. Power on with a network connection and a USB keyboard. Run the script from the Scripts menu.
4. When it says the update is complete, power off, remove the jumper and restart.

The older firmware needs the maps in [`mistercade_v1/mappings/`](../../mistercade_v1/mappings/). Firmware and maps must match.

`MiSTercade Firmware/Experimental/` holds test versions, for example `P2B8` for the P2B8 jumper position.
