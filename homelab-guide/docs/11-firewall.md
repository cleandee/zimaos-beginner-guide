# 11. Future plan: router and firewall

**This chapter is a plan. I have not built it yet.** My aim is to upgrade my router and create my own firewall so AdGuard Home can filter the whole network instead of being set up device by device.

<img src="../images/11-future.svg" alt="The hub in modem mode feeding a firewall, switch, access point and server" width="640">

## The idea

A **modem** talks to your internet provider. A **router** moves traffic between your home and the internet. A **firewall** decides what is allowed. A **switch** adds wired ports. An **access point** provides WiFi. A Virgin Media hub combines several of these jobs. The plan is to split them.

The Hub 5 has a modem mode. It turns off the hub's routing and WiFi so your own router takes over. The newer Hub 5x does not currently offer it, so check which model you have before buying anything.

## Choosing a firewall

| Option | Good point | Trade-off |
| --- | --- | --- |
| OPNsense on a small PC | Flexible and great for learning | More to configure |
| pfSense on a small PC | Long established | Check current editions and terms |
| OpenWrt router | Light and affordable | Support depends on the exact model |
| Ready-made router with custom DNS | Simplest | Less control |

For an OPNsense build, look for a 64-bit PC with at least two network ports. A small SSD and 8GB of memory make a comfortable target. Check the official hardware page before buying. If your broadband is faster than 1Gbps you also need faster ports. Modem mode needs no special feature from the firewall beyond a normal wired connection.

You also need a separate access point, because a small firewall PC usually has no useful WiFi.

## Keep the firewall separate

Run the firewall on its own device. If it lived on the server, restarting the server would cut off the whole house.

## Before the change

- Save screenshots of your current router settings.
- Note WiFi names so you can reuse them.
- Tell everyone at home there will be downtime.
- Download the installer while you still have internet.
- Pick a time when nobody needs the connection urgently.

## Build it in stages

1. Install the firewall software while it is not yet your main router.
2. Set the admin password and update it.
3. Choose a local network range.
4. Connect the access point and set WiFi with WPA2 or WPA3.
5. Turn on modem mode on the hub.
6. Connect the hub to the firewall's internet port.
7. Power off both, then start the hub first and the firewall second.
8. Test the internet before changing anything else.

Virgin Media documents modem mode in the hub's settings page. Connect one cable only to your own router. In modem mode the hub's settings page normally moves to 192.168.100.1.

## Move DNS to the whole network

1. Reserve a fixed address for the ZimaOS server.
2. In the firewall's DHCP settings, hand out that address as the DNS server.
3. Reconnect one device and check the AdGuard Home query log.
4. Then reconnect the others.
5. Remove the manual DNS entry from the Windows PC.

If the server is off, the whole house loses name lookups. Decide how to handle that. You could accept it, switch the DHCP setting back by hand or run a second AdGuard Home on another small device. A public backup resolver keeps the internet working but lets requests skip filtering.

## Sensible firewall rules

Block unrequested traffic from the internet, which is the usual default. Do not forward ports. Keep the admin page reachable only from inside. Later you could put smart devices on a separate network so they cannot reach your files. That needs a switch and access point that support VLANs.

## Plan your way back

If it fails, turn modem mode off and reconnect your devices to the hub as before. If you cannot reach the settings, a factory reset of the hub restores router mode. Keep its default WiFi details from the sticker.

## What success looks like

A new phone joins WiFi and appears in the AdGuard Home log with no manual setup. Remote access through Tailscale still works. A speed test is close to what you had before.
