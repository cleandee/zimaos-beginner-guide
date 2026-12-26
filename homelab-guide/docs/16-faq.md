# 16. Questions and answers

## General

**Do I need a powerful computer?** Usually not for files, DNS and a password manager. Video conversion and virtual machines need more.

**Can I use a laptop?** It can work for learning. Check heat, battery condition and whether it has a wired port.

**Does it need to stay on all the time?** For DNS, monitoring and phone access, yes. For occasional file storage, no.

**How much does it cost to run?** It depends on the power it draws and your tariff. A plug-in power meter gives you the real figure.

**Can I follow this with other hardware?** The ideas carry over. Menu names and supported devices will differ.

## TrueNAS and ZimaOS

**Is TrueNAS bad?** No. I found it too confusing at the time. People who want detailed control over storage often like it.

**Which should a beginner choose?** If you want apps and files with less setup, try ZimaOS. If you want to learn ZFS, give TrueNAS time and spare drives.

**Can I switch without losing files?** Only safely if you copy them elsewhere first. Do not expect one system to adopt the other's storage.

**Can I try both?** A virtual machine or a spare PC lets you experiment without risking your main setup.

## Remote access

**Do I need NetBird and Tailscale together?** No. Pick one. I now use Tailscale.

**Do I need to open ports?** Not for the normal private use described here.

**Can my friend reach one file?** They need access to your network or another sharing method. Think carefully before adding anyone.

**What if Tailscale is down?** Local access at home still works through the local address. New remote connections may fail.

## Blocking

**Is AdGuard Home the same as AdGuard apps?** No. AdGuard Home is a DNS server you host. Other AdGuard products run on individual devices.

**Will it block all ads?** No. It blocks domains.

**Will it speed up my internet?** It may make some pages load less content. It does not increase your broadband speed.

**Does it hide what I do from my provider?** Encrypted upstream DNS hides the lookups from easy inspection in transit. It does not hide which servers you connect to, and the DNS provider still receives the lookups.

**Why not set it on the hub?** The Hub 5 does not offer the setting, which is why my plan includes my own firewall.

## Passwords and files

**Is self-hosting passwords safer?** Not automatically. You control the server and you also carry the updates and backups.

**What if I forget the master password?** It cannot be reset. You may be able to delete the account and start again, but the old vault contents are not recoverable without it.

**Is RAID enough?** No. It handles some drive failures and nothing else.

**Should my only photos live here?** No. Keep more than one copy.

## The future firewall

**Do I need a firewall PC for network-wide blocking?** Not strictly. Many ordinary routers let you set the DNS server. A dedicated firewall gives more control and more to learn.

**Will my hub still be needed?** On Virgin cable, yes. In modem mode it passes the connection to your own router.

**Will WiFi still work in modem mode?** The hub's WiFi turns off. You need your own router or access point.

## Learning and careers

**Is this useful for a job in IT?** It gives you real things to discuss. Be ready to explain one fault you found, how you narrowed it down and what you changed. Only claim what you have done yourself.

**What should I learn next?** IP addressing and subnets, DNS record types, DHCP, firewall rules and VLANs. Then document each experiment the same way as this guide.

**How should I show it on GitHub?** Keep a clear front page, add dated notes as you change things and include screenshots with private details hidden. Say what is finished and what is only planned.

## When things change

**The buttons do not match the guide. What should I do?** Check the app version, then read the official documentation for that version. Look for the same idea under a different name, such as a port mapping or a data folder. Do not guess on a screen that can erase a drive or change your whole network.

**A command failed. Should I keep trying variations?** Read the error first. Copy it into your notes, remove private details and search for that exact message. Running commands you do not understand can create a second problem on top of the first.

**Should I update as soon as a new version appears?** Security fixes should not wait long. For bigger releases, take a backup, read the notes and check whether others have reported serious faults. Then update at a time when you can deal with any problem.

**What if I want to stop using the server?** Export your passwords to a safe new home, copy your files and return every device to automatic DNS before you switch it off. Chapter 12 explains how to retire it properly.
