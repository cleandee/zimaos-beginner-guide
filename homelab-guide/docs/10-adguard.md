# 10. AdGuard Home

AdGuard Home is a DNS server that filters requests. I run it on ZimaOS and, for now, only my Windows PC uses it.

<img src="../images/10-dns.svg" alt="A DNS lookup is either blocked or forwarded" width="520">

## Why I chose it over Pi-hole

Pi-hole is a capable tool that blocks unwanted domains, including ads, trackers and known malicious sites depending on the lists you use. I chose AdGuard Home because more is built into it, such as encrypted upstream DNS, parental controls, safe search and one-click blocking of particular services. Both are reasonable choices.

## What DNS blocking cannot do

It blocks domains, not parts of a page. Ads served from the same domain as the content, as many video platforms do, often get through. It is not an antivirus. Apps using their own encrypted DNS can bypass it. Keep your browser and computer protections.

## Install on ZimaOS

1. Give the server a fixed address first.
2. Search the app store for AdGuard Home and install it.
3. Check the port mappings in the app settings.

The official ZimaOS instructions describe host port 3001 for the setup wizard and host port 82 for the normal web page. Port 53 carries DNS and must stay as 53 for both TCP and UDP. If 82 is taken, choose another free port and use it everywhere. After setup, change the app's web address setting from 3001 to 82 so the icon opens the right page.

## Run the setup wizard

1. Choose the listening interfaces. Inside a container you may see unfamiliar addresses, which is normal.
2. Leave the web port inside the container on 80 so it matches the mapping.
3. Leave DNS on port 53.
4. Create the admin user with a unique password.
5. Finish and sign in.

## Choose upstream resolvers

AdGuard Home passes allowed requests to an upstream resolver. In the DNS settings you can use an encrypted one. Examples are below.

```text
https://dns.quad9.net/dns-query
https://cloudflare-dns.com/dns-query
```

Use the test button before saving. Each provider has its own privacy policy and filtering choices, so read them.

## Blocklists

Start with the default list and add very little. A large pile of lists causes broken sites and makes faults hard to trace. Add one, use it for a few days and then decide.

## Point Windows at it

1. Open Windows Settings, then Network and internet.
2. Open your Ethernet or WiFi connection.
3. Find DNS server assignment and choose edit.
4. Choose manual and turn on IPv4.
5. Enter your server's local address as the preferred DNS.
6. Save.

Do not add a public resolver as the alternate. Windows may use it at any time, which lets blocked requests through. Also check IPv6. If your PC has an IPv6 resolver from the router, some lookups may skip AdGuard Home.

Flush the old cache in a terminal.

```bash
ipconfig /flushdns
nslookup example.com
```

The second command should report your server as the resolver. Then check the AdGuard Home query log for your PC.

## Why only one device

My Virgin Media Hub 5 does not let me change the DNS server it gives to other devices. So I set it on each device by hand. Chapter 11 explains the plan to fix that.

## Fix a site that breaks

Open the query log, find the blocked domain that appeared when the site failed and unblock only that one. You can add an allow rule like this.

```text
@@||example.com^
```

## Other features

You can block named services, force safe search, set rules for particular devices and view statistics. Turn features on one at a time. The query log records what devices look up, which is private information. Set a short retention period and tell others in your home if their devices use it.

## When the internet seems down

If the server is off, a PC that depends on it cannot resolve names. Set Windows DNS back to automatic to recover, then fix the server. Write this step on paper, because you may not be able to search for it.
