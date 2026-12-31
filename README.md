# World Radio

Station list and firmware for my handmade internet radios. Radios check here when they are switched on.

## Change a station
1. Open `stations.txt` and click the pencil.
2. Change the address at the end of the station's line. Leave the short name at the start alone.
3. Click **Commit changes**.
4. After about 10 minutes, open the web page to see that the list has no mistakes.

## Publish new firmware
1. In `world_radio.ino`, raise `FW_VERSION` and set `UPDATE_PASS` to `""`.
2. Try it on your own radio first, over WiFi from the laptop. The radio remembers its password.
3. In the Arduino IDE: **Sketch > Export Compiled Binary**.
4. In the sketch's `build` folder, find `world_radio.ino.bin` (not the merged, bootloader or partitions file). Rename it to match the version, such as `world_radio_5.2.bin`.
5. Upload it here with **Add file > Upload files**.
6. Then change the number in `firmware.txt`.

Never upload `world_radio.ino` here: it can hold the update password. Never rename this repository or the account.
