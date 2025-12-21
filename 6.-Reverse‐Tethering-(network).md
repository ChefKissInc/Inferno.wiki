Giving network access to the emulated device is simple. The companion gives network to the emulated device via reverse-tethering.

# Setup

First, we must instruct usbmuxd to use CDC-NCM/MBIM mode as the default, so that the emulated device can become USB ethernet.

Edit the `usbmuxd` service configuration and add `USBMUXD_DEFAULT_DEVICE_MODE=3` to the environment variables.

On systemd, you can do this by running

```
sudo systemctl edit --full usbmuxd
```

and adding `Environment="USBMUXD_DEFAULT_DEVICE_MODE=3"` to the `Service` section, like so:

<img width="636" height="190" alt="Screenshot 2025-12-19 at 22 53 25" src="https://github.com/user-attachments/assets/50ba0b4f-c160-4f3f-8301-c674cd9cc92b" />


## NetworkManager

### Command line

As simple as creating a connection profile in "shared" mode. For instance:

```
nmcli connection add type ethernet con-name "iPhone Reverse-Tethering" ipv4.method shared ipv6.method shared ifname INTERFACE_NAME
```

where INTERFACE_NAME is the USB ethernet interface of the emulated device, e.g. `enp0s3u1c4u2`. You can find it through standard means, e.g. `ip link`, `ifconfig`, etc.

If a connection profile already exists for the interface, you may modify it like so:

```
nmcli connection modify PROFILE_NAME ipv4.method shared ipv6.method shared
```

You list the available profiles using `nmcli connection show`.

### GUI

If you have a graphical DE, the process is straight forward, open the connection settings, add/modify the connection profile for the interface, and set IPv4 and IPv6 configuration to share connection or similar.

## iptables

Enable IPv4 and IPv6 forwarding in sysctl, e.g.

```
echo net.ipv4.ip_forward=1 | sudo tee /etc/sysctl.d/99_qemuas_forward.conf
echo net.ipv6.conf.all.forwarding=1 | sudo tee -a /etc/sysctl.d/99_qemuas_forward.conf
sudo sysctl -p
```

Add forwarding rules from the companion to the emulated device USB ethernet like so:

```
SOURCE_IF=enp0s2
DEST_IF=enp0s3u1c4u2

sudo iptables -t nat -A POSTROUTING -o $SOURCE_IF -j MASQUERADE
sudo iptables -A FORWARD -i $DEST_IF -o $SOURCE_IF -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i $SOURCE_IF -o $DEST_IF -j ACCEPT
```

Please fill in `SOURCE_IF` and `DEST_IF` correctly. `SOURCE_IF` should be the interface the companion is getting internet from the host, and `DEST_IF` the emulated device USB ethernet. You can find them through standard means, e.g. `ip link`, `ifconfig`, etc.

The emulated device should get an IP from a DHCP server running in the companion. The configuration for that may be required, it depends on your configuration.

If you are using `dnsmasq`, you'll likely need rules like the following at `/etc/dnsmasq.conf`:

```
interface=enp0s3u1c4u2
except-interface=enp0s2
dhcp-range=192.168.178.50,192.168.178.150,12h
dhcp-option=3,192.168.178.1
dhcp-option=6,192.168.178.1
```

Other software like `systemd-resolved` may automatically configure the IP of the emulated device's interface correctly.

# Troubleshooting

## I did all the steps, but the device still has no internet, shows up as unavailable, etc

Sometimes you may need to run a command in the emulated device, which is `ipconfig set en0 dhcp`. You can do this by installing bash to the device.

Make sure to also pair the device using `idevicepair pair`.

## The connection is unstable

Please be patient, the USB implementation is a bit wonky still.