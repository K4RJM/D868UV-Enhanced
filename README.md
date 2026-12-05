# D868UV-Enhanced

Unofficial K4RJM firmware and Windows CPS for the AnyTone AT-D868UV.

**Firmware compatibility warning.** A stock AT-D868UV must have **hardware version 1.1 (shown as 1.10)** and be **running factory firmware 2.40** before conversion. Before flashing, visually verify both part numbers printed on the chips inside your own radio:

- **GigaDevice GD32F303VGT6** — main processor
- **Toshiba TC58CVG0S3HRAIG** — external NAND flash

The hardware version shown on the screen alone cannot identify those chips. If either prerequisite is unmet or either chip marking cannot be matched, **do not flash this firmware**. An incompatible image can leave the radio unable to boot.

## V2.45 K4RJM prerelease for the D868UV

**[Download the V2.45 K4RJM RX time-slot update](downloads/D868UV-Enhanced-2.45-K4RJM-Factory-Menus-RX-Clock-Menu-Labels-RX-Slot.zip?raw=true)** · [Verify the ZIP checksum](downloads/SHA256SUMS.txt)

The D868 could receive a call on time slot 2 and display `TS1` from an earlier call. This update carries the time slot with each accepted call as it waits for the caller screen. In firmware emulation, the same TG91 call displayed `CC1 TS2` when received on slot 2 and `CC1 TS1` when received on slot 1. Tests also covered private calls, Digital Monitor, queued calls and the screen held after a call ends. Handset confirmation of this RX slot correction is pending.

The update also includes the RX clock change that keeps the timestamp steady during caller refreshes. Custom settings and programmable-key choices have a trailing period. The factory menu artwork, numbered submenu entries and factory volume response carry forward from the [earlier V2.45 Factory Menus prerelease](https://github.com/K4RJM/D868UV-Enhanced/releases/tag/v2.45-factory-menus).

### Installing V2.45

1. Check the hardware requirements above and back up your codeplug. Extract the complete V2.45 ZIP. Read `Firmware/READ FIRST - Hardware compatibility.txt`.
2. Close CPS. In the installed QXCodePro writer, select **`Firmware/D868UV_2.45_K4RJM.SPI`** from the newly extracted folder. Keep the matching `.CDD` and `.CDI` beside it. The firmware filenames are shared across V2.45 revisions, so use all three files from this download. If you need the writer, the [V2.44 package](https://github.com/K4RJM/D868UV-Enhanced/releases/tag/v2.44) includes QXCodePro 1.02.
3. With a charged battery, connect the powered-off radio. Hold **PTT + the top orange button** while powering on. When the red LED blinks, select the radio’s COM port and click **Write**. Keep power and cable connected until the writer finishes.
4. **Already on Enhanced 2.44 or 2.45 with a working contact list?** The firmware update completes the installation. Your existing codeplug and digital contacts can stay in place. For CPS access, keep the entire extracted `CPS` folder together and launch `CPS/D868UVE.exe`.
5. **Coming from eligible stock 2.40 or Enhanced 2.43?** Back up any recordings you want to keep before flashing. The 2.44/2.45 layout repurposes recorder storage. After flashing, use the included CPS to import your callsign CSV and write the complete Digital Contact List. On a new Windows PC, install the manufacturer’s D868UVE CPS 1.40 first for its runtime.

After restarting, compare the RX caller screen against your hotspot dashboard during the same call. For a TG91 call transmitted by your hotspot on CC1, TS2, the footer should show `CC1 TS2`.

## Stable V2.44 release

**[Download D868UV Enhanced 2.44 for Windows](https://github.com/K4RJM/D868UV-Enhanced/releases/tag/v2.44)**

2.44 remains the supported stable release. The free ZIP includes the Windows CPS installer, the three matching firmware files, AnyTone’s QXCodePro 1.02 writer, checksums and step-by-step instructions.

### Upgrading to V2.44 from stock or 2.43

Save your codeplug and any recordings you want to keep. Version 2.44 uses the former voice-recorder storage for its expanded digital callsign index. Recording and playback end with this upgrade. After flashing 2.44, import your CSV with the matching CPS and write the complete Digital Contact List. You can write it independently of channels and other codeplug settings.

## New in 2.44

- Import the original RadioID CSV with names, callsigns, cities, regions and countries. The radio accepts up to 350,000 DMR IDs within a 20,000,000-byte encoded database limit. It checks the completed upload before enabling the list.
- Upload and read back two independent 160 × 128 standby photos from **Tool > Standby BK Picture1** or **Standby BK Picture2**. Select **Default**, **Custom 1** or **Custom 2** under **Wallpaper** on the radio or in the CPS. **Tool > Boot Image** handles the separate startup picture.
- Change ten settings under **Menu > Settings > Radio Set**. Date & Clock, Date Format, Time Format, Channel Type, Time Slot, Color Code, Color Pair, A/B Layout, Wallpaper and Talker Alias RX are available from the keypad. Ten preset color pairs work with A/B Match or A/B Contrast.
- The six-row caller screen shows the amber name and callsign on the left and the DMR ID and GRP/PVT on the right. The last row uses the codeplug talkgroup name and adds color code and time slot when both fit. Talker Alias supplies details for ID-only callers.
- Last Caller cycles redraw their own fields. Zone/talkgroup rotation skips identical text. The clock aligns with the battery edge for both one- and two-digit hours. Returning from a submenu restores the correct main-menu selection.

## Programmable keys carried forward from 2.41

Eight added shortcuts bring the D868UV from 38 to 46 assignable functions. Choose them under **Optional Setting > Key Function**. The choices depend on the button and whether you select a short or long press.

1. **Zone Select** opens zone selection.
2. **Mute timing** mutes receive audio for 1–256 minutes. Set the duration under **Optional Setting > Other**. Audio returns when the timer expires, or you can press the key again to cancel.
3. **CTC/DCS Set** opens the CTCSS/DCS tone settings.
4. **Gps** switches GPS on or off.
5. **Ch.Name** switches the channel display between name and frequency.
6. **CDT Scan** searches for a matching receive tone or code in the configured CTCSS or DCS family on an analog signal. Press again to restore the channel’s receive filter.
7. **Dim Shut** switches off the display backlight.
8. **ANA SQL** adjusts the analog squelch level.

## Color choices carried forward from 2.41

Under **Optional Setting > Display**, you can set each of these independently.

| CPS setting | What it colors |
| --- | --- |
| Call Sign Display Color | Callsign text |
| A Channel Name Color | Channel A name |
| B Channel Name Color | Channel B name |
| Zone Name Colour A | Channel A’s zone name |
| Zone Name Colour B | Channel B’s zone name |
| Standby Char Color | Standby text |

All six offer **orange, red, yellow, green, turquoise, blue and white**. Standby text also offers **black**.

## Display options added since 2.41

Under **Optional Setting > Display**, you can change these settings in the codeplug and write it to the radio.

- **Display Channel Type** shows or hides the channel-type indicator.
- **Display Time Slot** shows or hides the DMR time slot.
- **Display Color Code** shows or hides the DMR color code. Each of the three indicators has its own switch.
- **Date Display Format** offers `DD-MM-YYYY` (stock), `MM/DD/YYYY`, `DD/MM/YYYY` and `YYYY/MM/DD`.
- **Time Format** offers a 24-hour clock or a 12-hour clock with a capital **A** or **P**. On standby, the date sits on the left and the time on the right.

## Standby screen changes since 2.41

- **Power badges for both channels.** A red badge shows each channel’s transmit-power setting beside its name. Both badges share the same left edge. The larger badge follows the selected channel when you switch between A and B.
- **D890UV-style status icons.** The power indicator moved from the top bar to the channel rows, and the remaining status icons use fixed positions.
- **Battery gauge.** The outline stays white as the battery discharges. The bars are green at full charge.
- **Divider lines.** Removed the line below the status bar and the line above the bottom menu.
- **Bottom menu.** The green MENU and red LIST labels match their buttons. The centered ZONE label includes a compact pair of up/down arrows.

## Installing the V2.44 firmware and CPS

1. Verify both chip markings above. With your current working CPS, read the radio in normal mode and save a backup of the codeplug. Keep a copy of your digital callsign CSV and stock recovery firmware.
2. Extract **D868UV-Enhanced-2.44.zip** and read **Read Me.txt**. Install **Setup-2.44.exe**. On a new PC, install the manufacturer's D868UVE CPS 1.40 first for its Windows runtime.
3. Install the included **Firmware Updater/QXCodePro_Update_dpinst_Setup_1.02.exe** if needed. Close the CPS before starting the writer. In QXCodePro, open **Firmware/D868UV_2.44.SPI** with its CDI and CDD beside it.
4. Connect the powered-off radio with a charged battery. Hold **PTT + the top orange button** while switching it on. When the red LED blinks, select the radio's COM port and click **Write**. Keep power and cable connected until the writer finishes.
5. Once the radio restarts, close the writer and open **D868UV Enhanced CPS 2.44**. Use a copy of your saved codeplug. When upgrading from stock or 2.43, write a fresh Digital Contact List. An already working 2.44 contact list is preserved.

The release notes describe the hardware and emulation checks and the remaining handset observations. [2.44 release notes](https://github.com/K4RJM/D868UV-Enhanced/releases/tag/v2.44)
