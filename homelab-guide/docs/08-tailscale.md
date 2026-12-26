# 8. Tailscale

Tailscale gives me a private way to reach the server from my iPhone. It is built on WireGuard and handles most of the awkward networking for you.

<img src="../images/08-tailscale.svg" alt="A tailnet joining the server, phone and computer" width="640">

## Why use it

Without it, your server is only reachable at home. The risky way to change that is to open ports on the router, which lets anyone on the internet knock on your door. Tailscale lets your own devices reach each other without doing that in normal use.

Your private network is called a **tailnet**. Every device in it receives a private address that usually begins with 100. MagicDNS can also give each device a readable name.

## Create the account

1. Sign up on the official Tailscale site.
2. Turn on two-step verification for the sign-in provider you used.
3. Open the admin console and keep it bookmarked.

Your sign-in account controls the whole network. Protect it well.

## Install on ZimaOS

1. Install Tailscale from the app store.
2. Open the app.
3. Choose to sign in and follow the link.
4. Approve the server.
5. Check that it appears in the admin console.

In the admin console you can open the server's menu and disable key expiry. This stops the server dropping off the network when its key would normally expire. Only do this for a device you control and keep secure.

## Install on an iPhone

Install Tailscale from the App Store, sign into the same account and allow it to add a VPN configuration. Switch it on. The server should now show in the device list.

## Install on Windows

This is optional. I had not added it to my Windows PC when I wrote this guide. Download the official client, sign in and check the device list. Note that Tailscale can change which DNS server Windows uses, so check chapter 10 if blocking behaves differently afterwards.

## Test from outside

1. Turn WiFi off on your phone.
2. Make sure Tailscale is connected.
3. Open the server's Tailscale address in the browser.

If the dashboard appears, remote access works. Turn Tailscale off and try again. The page should now fail, which proves the server is private.

## MagicDNS and HTTPS certificates

In the DNS section of the admin console, turn on MagicDNS and HTTPS certificates. Your server can then have a name ending in ts.net with a trusted certificate. Certificate names are recorded in public logs, so do not put anything personal in your machine or network names.

## Serve and Funnel

**Serve** shares a service with devices inside your tailnet. **Funnel** publishes a service to the public internet. For a home server, use Serve. Do not turn on Funnel unless you understand that strangers will be able to reach that service.

You can check what is being served with this command in the Tailscale terminal.

```bash
tailscale serve status
```

## Using AdGuard Home away from home

This is an optional extra. You can add your server's Tailscale address as a nameserver in the admin console and choose to override local DNS. Devices connected to the tailnet then send lookups to AdGuard Home. Two cautions apply. If the server is offline, those devices may fail to resolve names. Turning Tailscale off returns them to normal. Test on one phone before relying on it.

## Sharing and access

Invite other people with care. A person on your tailnet may be able to reach services you did not mean to share. Access controls in the admin console can restrict this.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Server shows offline | App running, server internet and key expiry |
| Name fails but address works | MagicDNS setting on both ends |
| Works at home only | Phone VPN switch is on |
| Slow transfers | The connection may be relayed, so test on another network |
| Certificate warning | Use the full ts.net name, not the number address |

## Remove old devices

When you replace a phone or retire a PC, remove it from the admin console. A short list is easier to protect.
