OOTB, PiVPN doesn't support L2TP + IPSec so uhh [here is an alternative](https://ritazh.com/setup-your-own-l2tp-vpn-server-with-raspberry-pi-170d3d4df04c). L2TP is needed because the option in step 1 isn't available for a basic wireguard or OpenVPN setup. See [here for more info](https://support.apple.com/en-hk/guide/mac-help/mchlp1579/mac).

1. Disable “Send all traffic over VPN” in network settings
1. Open terminal and do ifconfig to see the interfaces
1. Connect to VPN and see which interface is assigned
1. Run `netstat -rn`or `route -n` to see routing table and find the default VPN gateway
1. Use `route` to add specific IPs that should not go through the VPN.
   - There should be a way to do this via DNS and not IP, will have to investigate

`ifconfig` no VPN vs VPN diff:
```bash
[Oct 2 09:56 AM] 6 mahmed6:[~]$ diff no_vpn_ifconfig.txt vpn_ifconfig.txt
71,72c71,72
<         ether 12:f4:3e:53:5a:7c
<         inet6 fe80::10f4:3eff:fe53:5a7c%awdl0 prefixlen 64 scopeid 0xf
---
>         ether e2:d7:c2:8c:31:a8
>         inet6 fe80::e0d7:c2ff:fe8c:31a8%awdl0 prefixlen 64 scopeid 0xf
78,79c78,79
<         ether 12:f4:3e:53:5a:7c
<         inet6 fe80::10f4:3eff:fe53:5a7c%llw0 prefixlen 64 scopeid 0x10
---
>         ether e2:d7:c2:8c:31:a8
>         inet6 fe80::e0d7:c2ff:fe8c:31a8%llw0 prefixlen 64 scopeid 0x10
123a124,127
> utun8: flags=8051<UP,POINTOPOINT,RUNNING,MULTICAST> mtu 1420
>         options=6460<TSO4,TSO6,CHANNEL_IO,PARTIAL_CSUM,ZEROINVERT_CSUM>
>         inet 10.122.207.2 --> 10.122.207.2 netmask 0xffffff00
>         nd6 options=201<PERFORMNUD,DAD>
```

The eth MAC and ipv6 changing are not relevant so the part that is relevant would be the `utun8` interface. That is added when the VPN is active.
