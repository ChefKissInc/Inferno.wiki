## Home/App Switcher (including "Welcome to iPhone", "Swipe up to get started" screen) gesture does not work.

For the "Welcome to iPhone" screen, just restart the emulator after like 30 seconds to a minute (to allow the disk changes to flush).

See also https://github.com/ChefKissInc/QEMUAppleSilicon/wiki/Running-&-Restoring#using-the-devices-buttons

## The emulator may get stuck near "skipping unencrypted volume" or "SEP accepted IMG4".

Just restart the emulator until it works for now.

## Kernel panic "cannot find IOAESAccelerator".

User error. Likely one of two cases:
- Disk corrupted or similar. `sync` command after creating/editing the disks may help.
- Attempting to boot restore without the restore ramdisk. Specify it with `-initrd` as mentioned in the guide.

## Kernel panic similar to "panic(cpu 0 caller 0xfffffff009686590): "dart-sep (0xffffffe19b81c000): DART(DART) error: SID 0 TTBR invalid exception on read with DVA 0 (TTBR 0 SEG 0 PTE 0) ERROR_STATUS 0x80000001 TIME 0x45270237 TTE 0xffffffffffffffff AXI_ID 0)""

User error: bad SEP ROM or SEP Firmware.

## Can't mount disk or (re)mount it as read-write.

User error: outdated macOS version or other APFS driver.

## "at24c-eeprom: Backing file size 65536 != 2048"

The `sep_nvram` file size got consolidated.

For Linux and macOS, use this command: `truncate -c -s 64K [path to disk images]/sep_nvram`

For Windows, use this command: `fsutil file seteof [path to disk images]\sep_nvram 65536`

## "Unable to send data to ASR. Sent 0 of 131092 bytes."

We're not sure what's causing this. Some users have reported that starting from scratch (doing the entire wiki process again) helps. Others have reported that increasing RAM for the companion helps.

## Do the iServices like iCloud, App Store, etc work?

No. Not yet at least. They possibly require something iOS refers to as the "Legacy FairPlay Key Descrambler" AES (hardware) command.

## Do biometrics and passcode work?

No. Feel free to implement PKA for the latter.

## Does NFC/Apple Pay work?

No....? Stop asking stupid questions.

Maybe in the future. Imaging being at [big coffee chain] and being asked if you can pay with Apple Pay. And you say "sure", while pulling out your Android device and starting the emulator.