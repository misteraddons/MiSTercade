# MiSTercade V2 Firmware

These files are staged when the consolidated main branch is generated.

Only flash firmware that matches your MiSTercade hardware.

MiSTercade V2 uses GP2040-CE UF2 firmware.

This folder holds the current MiSTercade V2 UF2 from the official GP2040-CE release.

## Flashing

From the MiSTer:

1. Copy the [`_MiSTercade_V2_`](../../Scripts/_MiSTercade_V2_/) folder to `/media/fat/Scripts/` on the SD card.
2. Hold `JOY1 PROG`, `JOY2 PROG`, or both buttons on the MiSTercade PCB while powering on MiSTercade. Each held player controller enters RP2040 bootloader mode.
3. With a USB keyboard, open the Scripts menu and run `MiSTercade_V2_Program`.
4. Wait for the script to finish, then power cycle MiSTercade.
5. If you only held one `PROG` button, repeat the process for the other player controller.

If the board has ever run version 0.7.12, run `MiSTercade_V2_Erase` first. That version uses a USB ID that the maps don't know, and the board keeps the ID until it is erased. Erasing also removes settings made in the configurator.

If the controls misbehave after an update, run `MiSTercade_V2_Erase` and then `MiSTercade_V2_Program` again.

From a computer:

1. Download `GP2040-CE_0.8.0_MiSTercadeV2.uf2`.
2. Power off MiSTercade and remove the USB bridge.
3. Hold a `PROG` button while you connect the MiSTercade micro USB port to the computer. The bootloader drive appears as `RPI-RP2`.
4. If the board has ever run version 0.7.12, copy `flash_nuke.uf2` from the [`_MiSTercade_V2_`](../../Scripts/_MiSTercade_V2_/) folder to that drive first and wait for the drive to come back.
5. Copy the UF2 file to that drive, then do the same with the other `PROG` button.
6. Disconnect the computer and put the USB bridge back.

## Files

| File | Size | SHA256 | Notes |
| --- | ---: | --- | --- |
| `GP2040-CE_0.8.0_MiSTercadeV2.uf2` | 3136512 | `b37d6eb5b77db2cb9d851d744649c20a380829c46a9a3c12fabb342cbafe92bf` | GP2040-CE MiSTercade V2 firmware (v0.8.0). |

Machine-readable checksums are also available in [`manifest.json`](manifest.json).
