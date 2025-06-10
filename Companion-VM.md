The USB of the emulated iPhone cannot connect to the host computer at the moment.

Instead, it connects to another VM running on the same machine (via UNIX socket or TCP) or another machine (via TCP).

The remote USB solution has the following settings:
- On the iPhone, specified in the `-M` flag:
  - `usb-conn-type`: `unix` (default), `ipv4`, or `ipv6`. self-explanatory.
  - `usb-conn-addr`: Path or IP address, UNIX socket uses path. UNIX sockets are not supported on Windows.
  - `usb-conn-port`: Server port. Only applicable for `ipv4` and `ipv6`.
  - examples: no specification (uses default), `-M t8030,...,usb-conn-type=ipv4,usb-conn-addr=127.0.0.1,usb-conn-port=8030`
- On the companion VM, using `-device usb-tcp-remote`:
  - same as the iPhone, but without the `usb-` prefix.
  - examples: `-usb -device usb-ehci,id=ehci -device usb-tcp-remote,bus=ehci.0`,  `-usb -device usb-ehci,id=ehci -device usb-tcp-remote,conn-type=ipv4,conn-addr=127.0.0.1,conn-port=8030,bus=ehci.0`

> [!CAUTION]
> The companion VM must always be started before the emulated iPhone, otherwise no USB connection is established.

## VM Setup

Set up a Linux virtual machine (preferably something lightweight and without a DE, e.g. Artix Linux) the same way as regular QEMU.

## iDevice Tool Setup

We will be using the 3rd party [libimobiledevice](https://github.com/libimobiledevice) tools. These act similar to Apple's but are open source and cross-platform.

The latest releases are heavily outdated, we must build the tools from source.

More details in each project's README.

Required projects to build from the repositories: `idevicerestore libimobiledevice libimobiledevice-glue libirecovery libplist libtatsu libusbmuxd usbmux` (not in any particular order).

Example build command:
```sh
PKG_CONFIG_PATHS=/usr/local/lib/pkgconfig/ ./autogen.sh && make -j$(nproc) && sudo make install
```

For `idevicerestore`, you must apply the following small patch for the restore to succeed:

[idevicerestore.patch](https://github.com/user-attachments/files/20678871/idevicerestore.patch)

Apply it like so:
```sh
git apply ../idevicerestore.patch
```

## Creating the AP Ticket

The iOS version we are using is not signed, so we have to forge a ticket.

Use this script: https://github.com/ChefKissInc/QEMUAppleSiliconTools/raw/refs/heads/master/create_apticket.py

For your convenience, a ticket shsh is also provided: https://github.com/ChefKissInc/QEMUAppleSiliconTools/raw/refs/heads/master/ticket.shsh2

Before running the script, you must install `pyasn1` from distribution package manager (e.g. pacman, brew, apt, etc) or pip.

Run the script like this:

```sh
python3 create_apticket.py n104ap BuildManifest.plist ticket.shsh2 root_ticket.der
```

> [!NOTE]
> Windows users may instead need to write `py -3` instead of `python3`.

> [!CAUTION]
> Do not modify the generated ticket unless you are going to do a fresh restore. The ticket is required for all boot stages, even after installation completes.

## Transferring the IPSW and AP Ticket

You can use a tool such as `scp` to transfer the IPSW into the companion VM. Here is one of the ways to do it:

First, start a reverse SSH connection from the companion to your host:
```sh
ssh -fN -R 10222:localhost:22 <host-user-name>@<host-ip-address>
```

Afterwards, you can copy the IPSW and ticket into the VM like so:
```sh
scp iPhone11,8,iPhone12,1_14.0_18A5351d_Restore.ipsw scp://root@localhost:10222/
scp root_ticket.der scp://root@localhost:10222/
```

## Starting the restore

> [!NOTE]
> USB is currently unstable. The reverse SSH connection may cause bandwidth issues. It is recommended that you stop the reverse shell connection previously started before starting the restore.

The restore can now be started. You may use the following command:
```sh
idevicerestore --erase --restore-mode -i 0x1122334455667788 iPhone11,8,iPhone12,1_14.0_18A5351d_Restore.ipsw -T root_ticket.der
```
