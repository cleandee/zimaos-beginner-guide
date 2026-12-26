# 14. Keeping it secure

A home server holds your files and passwords, so it deserves some thought. This chapter is about reducing risk in plain steps. It cannot make anything perfectly safe.

<img src="../images/08-tailscale.svg" alt="Devices connected privately through a tailnet" width="640">

## Know what you are protecting

List what would hurt to lose or leak. Personal documents, photos, saved passwords and the accounts that control your network are usually at the top. Then think about likely problems. A failed drive, an accidental deletion, a reused password and a lost phone are all far more common than a film-style attack. Spend effort in that order.

## Accounts

The most important accounts are your email, your Tailscale sign-in, your server admin account and your vault. Whoever controls your email can often reset the others.

- Give each a different long password.
- Turn on two-step verification wherever it exists.
- Store recovery codes offline.
- Never keep the only copy of the vault's own login inside the vault.
- Review signed-in devices a few times a year.

## Keep it private

The simplest rule is that nothing on the server should be reachable from the public internet. Use Tailscale for access away from home. Check your router for port forwarding rules and remove ones you do not recognise. Check for UPnP, which lets devices open ports on their own, and turn it off if nothing you use needs it.

Do not turn on Tailscale Funnel for your dashboard, file share or vault.

## Updates

Old software is a common weakness. Update the server system, the apps, the phone and the PC. Updates can also break things, so back up first and read the release notes for anything important. Remove apps you no longer use, because an app you forgot is an app you will not patch.

Choose apps from sources you trust. Before installing from a third-party store, check who publishes it, whether it is maintained and which folders it asks to access.

## Give apps only what they need

An app that only needs a films folder should not have access to all your documents. Check the folder mappings before installing. Avoid privileged mode and host networking unless the official instructions explain why they are needed.

## Protect the network

Change default passwords on the router. Use WPA2 or WPA3 for WiFi with a long passphrase. Put visitors on the guest network. Once you have your own firewall, you can separate smart devices from the computers that hold your files.

## Protect the hardware

Put the server somewhere dry with room for air to move. Keep it off carpet where possible. Dust the vents occasionally. Think about who can physically reach it, because someone holding the drives may be able to read unencrypted files.

## Protect your backups

A backup contains the same private data as the original. Keep backup drives somewhere safe and consider encrypting them. If you encrypt, store the key separately and test that you can still open the backup. A backup you cannot unlock is lost.

## Privacy in your home

A DNS server sees which domains devices look up. If other people use your network, tell them. Keep the query log short and do not browse through it out of curiosity. You are looking after a service, not watching people.

## If you think something is wrong

1. Stay calm and write down what you saw, with the time.
2. Disconnect the affected device or server from the network.
3. From a device you trust, change the email password first.
4. Sign out other sessions and remove unknown devices from Tailscale.
5. Change vault and server passwords and rotate any exposed keys.
6. Restore from a backup made before the problem if files were changed.
7. Work out how it happened before reconnecting.

## A quick audit

Go through these once a quarter.

| Question | Good answer |
| --- | --- |
| Any forwarded ports | None |
| Devices on the tailnet | All recognised |
| Vault sign-ups | Off |
| Last app update | Within a month |
| Last tested restore | Within three months |
| Unused apps | Removed |
| Default passwords | None |

## A note on certificates and names

When you turn on HTTPS certificates, the machine name appears in public certificate records. A name such as homeserver is fine. A name containing your full name, street or school is not. Choose dull names. Dull is good in security.
