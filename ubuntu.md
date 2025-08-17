# Installing Ubuntu on a macmini8,1 A1993 2018 Intel Mac Mini

This is one of the latest Apple models that I find to be reliable as a homelab server. I find myself often having to reference a few different places to fix some things or configure my servers how I like to so I have decided to just have my notes here

## Things You Need

- A1993 Mac Mini
- A USB to flash Ubuntu iso onto
- A seperate computer to set up the live usb
- A ethernet connection (explained later)

## The Setup

The Apple T2 chip is annoying and so to boot from and install Ubuntu, there are some steps that we need to take first. The most reliable method that I find is the following:

### Clean Start and Reinstalling macOS

1. Power on the Mac Mini and hold `cmd+r` (boots to recovery mode).
1. Click on `Disk Utility` and then click on `View > Show All` Devices.
1. On the internal SSD, click on the container and erase the entire thing and format it (anything option is fine, this isn't as important; I use APFS).
1. Exit `Disk Utility`.
1. Plug in the ethernet.
1. Reinstall the OS that is available (it's likely macOS 10.15 Catalina).

### Updating the OS

Once the OS is setup, I disconnect the ethernet and let the machine boot to the OOBE. At the networking screen, click "Other options" and select the option for no networking. Go through the setup and make a temporary user. Once you have a temporary user, make changes to things as you need. Plug in the ethernet or connect to wifi and update the machine to the latest available OS.

## Final Preparations

We updated the OS in the previous part because most times the device will complain about a software update that will prevent you from booting from an external drive, even if you allow it. That being said, this is how you allow booting from an external drive.

1. Reboot the machine and enter recovery mode again.
1. Click on `Utilities` and then `Startup Security Utility`.
1. Enter the password for the account we created previously.
1. Change the options to `No Security` and `Allow booting from external or removable media`.
1. Shutdown the machine.

## Creating An Ubuntu Live Installer

There are many ways to create an Ubuntu live installer. The Ubuntu iso can be found [here](https://ubuntu.com/download/), I don't use the GUI so I get the "Server" iso. The software I use to flash the iso to the drive is balenaEtcher, it's free and is available for many operating systems. Get it [here](https://etcher.balena.io/).

Once you have the iso downloaded, plug in your flashdrive and use balenaEtcher to flash the iso onto it.

## Installing Ubuntu

1. Plug in the Ubuntu live installer.
1. Boot the device and hold the `option` (alt) key.
1. Boot from the live installer (should be orange drive icon named "EFI Boot").
1. Go through the install like normal.

## Getting The WiFi Interface's Firmware (optional)

For most installs, the wifi interface will not work out of the box. The necessary firmware is available from [this repo](https://github.com/NoaHimesaka1873/apple-bcm-firmware). I downloaded the zip onto my machine and used sftp to transfer it onto the server like this:

```
sftp <user>@<ip>
<user>@<ip>'s password: <enter password here>
sftp> put apple-bcm-firmware-14.0-1-any.pkg.tar.zst
sftp> exit
```

And then on the server, unzip it.

```bash
$ tar --use-compress-program=unzstd -xvf apple-bcm-firmware-14.0-1-any.pkg.tar.zst
```

Copy it over and reboot.

```bash
$ sudo cp -r usr/lib/firmware/brcm /lib/firmware/
$ sudo reboot
```

If you are ssh'd into the server, you will be disconnected at this point, that's fine. Once the machine is booted, you should now see the wifi interface in `ip a` or `ip link show`.

```bash
user@hostname:~$ ip link show
3: wlp3s0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 3c:22:fb:6f:2d:27 brd ff:ff:ff:ff:ff:ff
```

Now we just have to get it working. To do this we can edit the `/etc/netplan/50-cloud-init.yaml` file. This is mine:

```yaml
network:
  version: 2
  ethernets:
    enp4s0:
      addresses:
        - 192.168.1.235/24 # Ethernet static IP
      nameservers:
        addresses:
          - 192.168.1.46 # My DNS server

  wifis:
    wlp3s0:
      addresses:
        - 192.168.1.234/24 # Wifi static IP
      routes:
        - to: default
          via: 192.168.1.254
      nameservers:
        addresses:
          - 192.168.1.46 # My DNS server
      access-points:
        "MyWifiSSID":
          password: "MyWifiPassword"
```

And then `sudo netplan apply`. Now do `sudo apt install wpasupplicant` and then:

```bash
$ wpa_passphrase "YourSSID" "YourPassword" | sudo tee /etc/wpa_supplicant.conf
$ sudo ip link set wlp3s0 up
$ sudo wpa_supplicant -B -i wlp3s0 -c /etc/wpa_supplicant.conff
```

I have the IPs mapped in my router but if you don't, run `sudo dhclient wlp3s0`. I also like to have the network not stall the boot up so I run:

```bash
$ sudo systemctl disable systemd-networkd-wait-online.service
$ sudo systemctl mask systemd-networkd-wait-online.service
```
