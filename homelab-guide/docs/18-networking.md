# 18. A closer look at your network

You can run the server without this chapter. It helps when you reach the firewall stage, because a firewall asks you to choose settings that a home hub normally chooses for you.

<img src="../images/07-current.svg" alt="The current home network layout" width="640">

## Reading an IP address

An IPv4 address has four numbers from 0 to 255, such as 192.168.0.50. Part of it names the network and part names the device. The subnet mask says where the split is. A common home mask is 255.255.255.0. With that mask the first three numbers name the network and the last number names the device.

So 192.168.0.50 and 192.168.0.60 are on the same network. 192.168.1.50 is on a different one. Devices on the same network talk directly. Traffic for another network goes to the gateway, which is the router.

The same mask is often written as /24. It means the first 24 bits name the network. A /24 has 256 addresses, of which 254 can normally be given to devices. The first one names the network and the last one is used to broadcast to everyone.

## Private addresses

Three ranges are set aside for private networks.

| Range | Common use |
| --- | --- |
| 10.0.0.0 to 10.255.255.255 | Larger networks |
| 172.16.0.0 to 172.31.255.255 | Containers and businesses |
| 192.168.0.0 to 192.168.255.255 | Home routers |

These addresses are not routed across the public internet. Your router uses network address translation, often called NAT, to let many private devices share one public address. It remembers which device asked for what so that replies find their way back.

## Planning addresses for the firewall

Decide on a layout before building. Here is an example.

| Addresses | Purpose |
| --- | --- |
| .1 | Firewall |
| .2 to .20 | Network equipment |
| .21 to .49 | Servers |
| .100 to .220 | DHCP pool for phones and laptops |

Keep fixed addresses outside the DHCP pool so two devices never claim the same one. Two devices sharing an address causes strange faults that come and go.

If your new firewall uses the same network range as your old hub, saved server addresses may keep working. If you choose a new range, plan to update the server, bookmarks, monitors and DNS settings.

## DNS records

A DNS answer can have different types.

| Type | Meaning |
| --- | --- |
| A | Name to an IPv4 address |
| AAAA | Name to an IPv6 address |
| CNAME | One name that points to another |
| MX | Where email for a domain goes |
| PTR | Address back to a name |

You can ask for a type with nslookup.

```bash
nslookup -type=AAAA example.com
```

AdGuard Home can also create local names using DNS rewrites. You could point a name such as server.home.arpa at your server. The home.arpa ending is reserved for home networks, so it will not clash with a public website. This only works for devices that use AdGuard Home, and a local name will not automatically receive a trusted certificate.

## IPv6

IPv6 is the newer addressing system with far more addresses. Your provider may give you IPv6 and your devices may use it without you noticing. It matters for filtering, because a device can learn an IPv6 resolver from the router and use it beside your IPv4 setting. When you build the firewall, decide how IPv6 will work and test it. Check the query log and check the DNS servers listed by ipconfig.

## TCP and UDP

TCP sets up a connection and makes sure data arrives in order. Web pages and file shares commonly use it. UDP sends messages with less ceremony. Ordinary DNS usually uses UDP and switches to TCP for some answers. That is why both are mapped for port 53. WireGuard, which sits under Tailscale and NetBird, uses UDP.

## VLANs

A VLAN splits one physical network into several separate ones. A later plan might look like this.

| Network | Who is on it | Allowed to reach |
| --- | --- | --- |
| Trusted | Your PC and phone | Server and internet |
| Smart devices | TV and plugs | Internet only |
| Guests | Visitors | Internet only |

Each separate network still needs DHCP and DNS. Rules must allow the DNS traffic to your server while blocking everything else you do not want. You need a managed switch and an access point that understand VLAN tags. Build the simple single network first and only add VLANs once it has been stable for a while.

## Speed

Network speeds are measured in bits and file sizes in bytes. There are eight bits in a byte. A 1Gbps link can move at most about 125 megabytes each second, and real transfers are a little lower. A 100Mbps link manages about 12. If a copy sits near 11 or 12, check for a slow cable or port somewhere in the path.

## Test your understanding

Which of these are on the same /24 network, 192.168.0.10, 192.168.0.200 and 192.168.1.10? The first two are. Why keep the server outside the DHCP pool? So its address is never given to something else. Why can a PC skip filtering even with the right IPv4 setting? It may be using IPv6 or a browser's own secure DNS.
