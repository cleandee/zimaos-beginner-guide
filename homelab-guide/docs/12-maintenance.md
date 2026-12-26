# 12. Maintenance, troubleshooting and glossary

Building the server is the start. Keeping it healthy is the real skill.

## A simple schedule

| When | Task |
| --- | --- |
| Weekly | Glance at Uptime Kuma |
| Monthly | Update apps, check free space and copy a backup |
| Every three months | Restore a test file and review devices on the tailnet |
| Yearly | Review passwords, hardware and unused apps |

## Before any big change

Back up, write down the current settings and change one thing. Test it before changing another. If you cannot undo a change, think twice before making it.

## Troubleshoot in order

<img src="../images/12-fix.svg" alt="Check power, then network, then app, then logs" width="520">

Work from the bottom up. Is it powered and plugged in? Can another device reach the server address? Is the app running? What do its logs say? Changing five settings at once hides the cause.

## Common situations

**Nothing loads after a power cut.** Check the server started. Turn on the firmware option to power on automatically.

**The dashboard address changed.** Find the server in the router list and add a reservation.

**No websites open on one PC.** Test a lookup with nslookup. If it fails, check AdGuard Home or return DNS to automatic.

**An app will not start.** Check the logs, free space and port conflicts.

**The drive is full.** Look for large uploads, old backups and growing logs. Do not delete app database files to make room.

**A drive shows errors.** Copy important files elsewhere at once, then replace the drive.

**A device or key may be stolen.** Remove it from Tailscale, change passwords and review sessions in Vaultwarden.

## Publishing your own version

Before adding screenshots to GitHub, blur public addresses, email addresses, tailnet names, device names, serial numbers, QR codes, tokens and file names that reveal personal details. Deleting a secret in a later commit does not remove it from history. If you publish one, revoke it.

## Glossary

| Term | Meaning |
| --- | --- |
| Access point | Device that provides WiFi |
| Backup | A separate copy you can restore |
| Blocklist | List of domains to refuse |
| Certificate | Proof used by HTTPS |
| Container | Packaged app kept apart from others |
| Dataset | A managed area inside a ZFS pool |
| DHCP | Service that hands out addresses |
| DNS | Service that turns names into addresses |
| Firewall | Controls which traffic is allowed |
| IP address | Number that identifies a device |
| MagicDNS | Tailscale device names |
| Peer | A device on a private network |
| Pool | Group of drives in ZFS |
| Port | Numbered entry point for a service |
| RAID | Drive redundancy to survive some failures |
| Share | Folder offered over the network |
| SMB | File sharing method used by Windows |
| Snapshot | Record of data at one moment |
| Tailnet | Your private Tailscale network |
| UEFI | Modern PC firmware |
| Upstream | Resolver that answers allowed lookups |
| Volume | Folder a container uses to keep data |

## Where to learn more

Use the official documentation for ZimaOS, TrueNAS, NetBird, Tailscale, Vaultwarden, Uptime Kuma, AdGuard Home and OPNsense. Community forums help with unusual hardware. Check the date on any advice you follow.

## Final checklist

- The server has a fixed address.
- Files exist in more than one place.
- A restore has been tested.
- Admin passwords are unique.
- No router ports are forwarded.
- Remote access works from mobile data.
- Sign-ups on Vaultwarden are off.
- You know how to restore DNS if the server fails.

## Retiring or replacing the server

At some point you will replace the hardware. Plan it like the first install. List every app, port and data folder from your setup record. Take a fresh backup and test that it opens. Set up the new machine while the old one still works, then move one service at a time.

Move DNS carefully. Before switching off the old server, set your PC back to automatic DNS or point it at the new one and confirm lookups work. If your firewall hands out the server address, update that setting too. Then move the vault and check that the phone can sync with the new address. Update your Uptime Kuma monitors and bookmarks.

Keep the old machine switched off but untouched for a few weeks. If you discover a missing folder, you can still fetch it. When you are sure, remove it from your Tailscale device list and revoke any keys it used.

Before giving away or recycling the computer, deal with its drives. A normal delete or quick format can leave data recoverable. Use a secure erase method suited to the type of drive, or keep the drives yourself. Check that you are erasing the old machine and not your new one or your backup drive.

Finally, update your repository. Note why you replaced the hardware, what moved easily and what caused trouble. That entry will help you more than anything else the next time you do it.
