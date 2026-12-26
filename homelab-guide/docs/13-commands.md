# 13. Network checks from your Windows PC

A few commands answer most questions about a home network. This chapter teaches them one at a time, with what a good result looks like and what to do with a bad one. Open Windows Terminal or Command Prompt to try them. None of the commands here change your settings unless the text says so.

<img src="../images/12-fix.svg" alt="Work upwards from power to network to app to logs" width="520">

## Find your own addresses

```bash
ipconfig /all
```

Look for the adapter you actually use. The IPv4 address is your PC on the local network. The default gateway is your router. DNS servers shows who answers your name lookups. DHCP server shows who gave you the address.

A good result on my kind of setup is a local IPv4 address, the hub as the gateway and the home server as the DNS server. If the address begins with 169.254, the PC never received one from DHCP. Check the cable, then restart the router.

Write these values into your setup record while everything works. When something fails you will have a healthy example to compare against.

## Check you can reach the router

```bash
ping 192.168.0.1
```

Replies with low times mean your PC can talk to the router. On a wired connection the times are usually very small. Request timed out means the fault is close to you, such as a cable, adapter or router. Do not start changing server apps yet.

## Check you can reach the server

Replace the address with your own.

```bash
ping 192.168.0.50
```

If the router replies but the server does not, check that the server is switched on, its network light is lit and its address has not changed. The router's device list is the quickest way to confirm the address. Some devices ignore ping, so also try the web page.

## Check the internet without DNS

```bash
ping 1.1.1.1
```

This goes straight to a public address, so no name lookup is involved. If this works but websites do not load, DNS is the likely fault. This single test separates a broadband outage from a resolver problem.

## Check DNS itself

```bash
nslookup example.com
```

The first lines name the resolver that answered. The later lines give the addresses for the site. Now ask your server directly.

```bash
nslookup example.com 192.168.0.50
```

Then ask a public resolver.

```bash
nslookup example.com 1.1.1.1
```

Compare the three. If the public one answers but your server does not, the fault is in AdGuard Home or the path to it. If your server answers directly but the first command uses something else, the PC is not pointed at your server.

## Test that blocking works

Pick a domain from your own query log that shows as blocked, then look it up.

```bash
nslookup blocked-domain-from-your-log.example 192.168.0.50
```

A blocked name usually returns 0.0.0.0 or no usable address, depending on your blocking mode. The query log should show the request and the rule that matched. Do not visit suspicious sites just to test a filter. A log entry is enough evidence.

## Check whether a port is open

PowerShell can test a single port.

```powershell
Test-NetConnection 192.168.0.50 -Port 82
```

Look for TcpTestSucceeded. True means something is listening. False means the app is stopped, mapped to a different port or blocked. This tool tests TCP, so it does not prove that DNS over UDP works. Use nslookup for that.

## See the path traffic takes

```bash
tracert -d 1.1.1.1
```

Each line is one hop. The first should be your router. Later hops belong to your provider and beyond. Some hops never reply, which is normal if later ones still do. This helps you see whether a failure is inside your home or past it.

## Clear old answers

Windows remembers lookups for a while. After changing DNS, clear the memory.

```bash
ipconfig /flushdns
```

Browsers keep their own memory too, so close and reopen the browser. Some browsers have a secure DNS setting that sends lookups to another provider. If blocking works in one program and not in another, look there.

## A five-minute diagnosis

| Step | Command | If it fails |
| --- | --- | --- |
| 1 | ipconfig | Cable, adapter or DHCP |
| 2 | ping the router | Local network |
| 3 | ping the server | Server power, cable or address |
| 4 | ping 1.1.1.1 | Broadband or router |
| 5 | nslookup a website | DNS |
| 6 | Test-NetConnection | App or port |

Stop at the first failing step and fix that layer. Write down what you saw before changing anything. A note such as the router replied, the server replied and DNS timed out is far more useful than saying the internet is broken. It is also exactly how support technicians are taught to describe a fault.

## Practise while things work

Run every command once on a healthy network. Then stop the AdGuard Home app for a minute and run them again. Watch which ones change. Start the app again and confirm recovery. Do this when nobody else needs the connection. Ten minutes of planned breakage teaches more than a week of reading.
