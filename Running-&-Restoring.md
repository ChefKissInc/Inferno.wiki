## Running the emulated iPhone

> [!NOTE]
> This is done in the host.

Example command:

```sh
QEMUAppleSilicon/build/qemu-system-aarch64 -M t8030,trustcache=iPhone11_8_iPhone12_1_14.0_18A5351d_Restore/Firmware/038-44135-124.dmg.trustcache,ticket=root_ticket.der,sep-fw=sep-firmware.n104.RELEASE.new.img4,sep-rom=AppleSEPROM-Cebu-B1,kaslr-off=true \
-kernel iPhone11_8_iPhone12_1_14.0_18A5351d_Restore/kernelcache.research.iphone12b -dtb iPhone11_8_iPhone12_1_14.0_18A5351d_Restore/Firmware/all_flash/DeviceTree.n104ap.im4p \
-append "tlto_us=-1 mtxspin=-1 agm-genuine=1 agm-authentic=1 agm-trusted=1 serial=3 launchd_unsecure_cache=1 wdt=-1 -vm_compressor_wk_sw" \
-smp 7 -m 4G -serial mon:stdio \
-drive file=sep_nvram,if=pflash,format=raw \
-drive file=sep_ssc,if=pflash,format=raw \
-drive file=root,format=raw,if=none,id=root -device nvme-ns,drive=root,bus=nvme-bus.0,nsid=1,nstype=1,logical_block_size=4096,physical_block_size=4096 \
-drive file=firmware,format=raw,if=none,id=firmware -device nvme-ns,drive=firmware,bus=nvme-bus.0,nsid=2,nstype=2,logical_block_size=4096,physical_block_size=4096 \
-drive file=syscfg,format=raw,if=none,id=syscfg -device nvme-ns,drive=syscfg,bus=nvme-bus.0,nsid=3,nstype=3,logical_block_size=4096,physical_block_size=4096 \
-drive file=ctrl_bits,format=raw,if=none,id=ctrl_bits -device nvme-ns,drive=ctrl_bits,bus=nvme-bus.0,nsid=4,nstype=4,logical_block_size=4096,physical_block_size=4096 \
-drive file=nvram,if=none,format=raw,id=nvram -device apple-nvram,drive=nvram,bus=nvme-bus.0,nsid=5,nstype=5,id=nvram,logical_block_size=4096,physical_block_size=4096 \
-drive file=effaceable,format=raw,if=none,id=effaceable -device nvme-ns,drive=effaceable,bus=nvme-bus.0,nsid=6,nstype=6,logical_block_size=4096,physical_block_size=4096 \
-drive file=panic_log,format=raw,if=none,id=panic_log -device nvme-ns,drive=panic_log,bus=nvme-bus.0,nsid=7,nstype=8,logical_block_size=4096,physical_block_size=4096
```

For restore, you must set the ramdisk. For example: `-initrd iPhone11_8_iPhone12_1_14.0_18A5351d_Restore/038-44135-124.dmg`.

> [!NOTE]
> The cursor will be hidden when hovering over the screen. The window may also be gigantic. To fix this:
> On macOS: add `-display cocoa,zoom-to-fit=on,zoom-interpolation=on,show-cursor=on`
> On Linux and Windows: add `-display gtk,zoom-to-fit=on,show-cursor=on` or `-display sdl,show-cursor=on`

## Starting the Restore

> [!NOTE]
> This is done in the companion.

> [!CAUTION]
> USB is currently unstable. Things like SSH connections may cause resource constraints. We recommend disconnecting from them before restore.

The restore can now be started with the following command:
```sh
idevicerestore --erase --restore-mode -i 0x1122334455667788 iPhone11,8,iPhone12,1_14.0_18A5351d_Restore.ipsw -T root_ticket.der
```

To complete data migration (restore stage 2), the iOS VM must currently be closed after first stage restore is complete, and have [filesystem patches applied](https://github.com/ChefKissInc/QEMUAppleSilicon/wiki/Filesystem-Patches).

You must close it in time to ensure data migration will be able to finish properly with the workarounds applied.

You will know that restore has been completed from idevicerestore finishing and the screen of the iOS VM switching to the penguin logo.

## Using the device's buttons

| Key Press | Action              |
|-----------|---------------------|
| `F1`      | Force shutdown      |
| `F2`      | Toggle ringer       |
| `F3`      | Volume down         |
| `F4`      | Volume up           |
| `F5`      | Power/Side button   |
| `F6`      | Home/Menu button    |
| `F7`      | Help                |
| `F8`      | Help Double         |
| `F9`      | Hall Effect 1       |
| `F10`     | Hall Effect         |

### Trigger SOS/Slide-to-power-down screen

Hold volume up, and then hold side button after around half a second (not both at the same time).

### Go to the Home Screen

Press the Home button once.

### Open the App Switcher

Press the Home button twice.
