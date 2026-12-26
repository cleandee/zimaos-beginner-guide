# 1. Ideas you need first

You do not need to be a networking expert to build a home server. You do need a handful of ideas, because almost every problem later comes back to one of them. Read this chapter once, then come back to it when something confuses you.

## What a home server is

A server is a computer that provides something to other devices. A home server is that same idea inside your house. It can be an old desktop, a small mini PC or a purpose-built box. It usually stays switched on, has no screen after setup and is controlled from a web page on another device.

People use a home server to keep files in one place, back up phones, run a password manager, block unwanted domains or learn how real systems work. The learning is a big part of it. You will meet storage, networking, containers and security in a setting where mistakes are cheap, as long as your important files are backed up somewhere else.

## Your local network

Your router creates a local network. Every phone, laptop and server connected to it gets a local address, often something like 192.168.0.25. This is called an IP address. Devices at home use these addresses to find each other.

Your router also has its own local address. Typing that address into a browser usually opens the router settings page. On a Virgin Media hub it is normally 192.168.0.1.

A local address is different from your public address. The public address is what websites see, and your whole home usually shares one.

## DHCP and fixed addresses

DHCP is the service that hands out local addresses. It is normally built into your router. A device joins the network, asks for an address and receives one.

The catch is that the address can change later. That is fine for a phone. It is a problem for a server, because your bookmarks and settings point at a specific address. The fix is a DHCP reservation. You tell the router to always give your server the same address. If your router cannot do this, you can set a static address on the server itself. Choose one that the router will not hand to another device.

## DNS

DNS turns names into addresses. When you type a website name, your device asks a DNS resolver where that site lives. The resolver answers with an IP address and your device connects to it.

This matters because a resolver can refuse to answer. If it knows a domain belongs to an advertiser or a malware site, it returns nothing useful and the connection never happens. That is how AdGuard Home and Pi-hole work.

It also means DNS is critical. If your resolver stops working, the internet appears to be down even though the connection is fine. Remember that sentence. It will save you an hour one day.

## Ports

One computer can run many services. Ports keep them apart. You can think of the IP address as a building and the port as a door number. Web pages use port 80 or 443. DNS uses port 53. An app on your server might use port 3001 or 10380.

Two apps cannot both listen on the same port of the same address. When an app refuses to start, a port conflict is one of the first things to check.

## Containers

Most apps on modern home server systems run in containers. A container is a packaged app with everything it needs, kept apart from other apps. Docker is the best known tool for running them.

Containers have two settings you will see often. A port mapping connects a port on the server to a port inside the container. A volume connects a folder on the server to a folder inside the container. The volume is where your app data lives. If you delete a container but keep its volume folder, your data usually survives. If you delete both, it is gone.

## HTTP and HTTPS

HTTP sends web traffic without encryption. HTTPS encrypts it and proves which server you are talking to by using a certificate. Some apps refuse to work properly without HTTPS. A password manager is the classic case, because your browser only allows the encryption features it needs on a secure page.

## VPNs and overlay networks

A traditional VPN gives you a tunnel into one network. Tools such as Tailscale and NetBird build an overlay network. Each device you add gets a private address, and those devices can reach each other wherever they are. The traffic between them is encrypted using WireGuard.

The big benefit for beginners is that you usually do not need to open any ports on your router. That removes one of the easiest ways to expose a home server to strangers.

## A few safety rules

- Do not forward ports from the internet to your server unless you understand exactly why.
- Use a different strong password for every admin page.
- Turn on two-step verification for the accounts that control your network.
- Never post passwords, setup keys or public addresses in a screenshot.
- Treat the server as a place to hold copies of files until you have a tested backup.

## Check yourself

Before moving on, try to answer these in your own words. What gives a device its local address? What does DNS do? Why would two apps fail to share a port? Where does a container keep your data? If you can answer all four, you are ready.
