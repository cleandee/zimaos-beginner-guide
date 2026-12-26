# 17. Build workbook

Use this chapter as you build. Copy it into a private file and fill it in. Each stage has actions and a test that proves the stage is finished. Do not move on because a screen looked right. Move on because the test passed.

<img src="../images/06-backup.svg" alt="The backup plan" width="520">

## Stage 1. Prepare

- Copy files from every drive that will go into the server.
- Open several copied files.
- Note each drive's size and purpose.
- Connect the server with a cable.
- Make the USB installer.

**Test.** You can unplug the server drives and still open your important files from another place.

## Stage 2. Install

- Set UEFI on and Secure Boot off.
- Install to the small system drive.
- Remove the USB drive.
- Sign in to the dashboard and set the time zone.
- Reserve the address.

**Test.** Restart twice. The dashboard opens at the same address both times.

## Stage 3. Storage and data

- Prepare the data drives.
- Create the folder structure.
- Copy a small test batch.
- Copy the rest by category.
- Compare counts and sizes.

**Test.** Open a document, a photo and a video from the server.

## Stage 4. Monitoring

- Install Uptime Kuma.
- Add the router, server and internet monitors.

**Test.** Stop a harmless test app and watch its monitor change. Start it again.

## Stage 5. Remote access

- Create the Tailscale account and turn on two-step verification.
- Connect the server and phone.
- Decide about key expiry.
- Turn on MagicDNS and HTTPS certificates.

**Test.** On mobile data the dashboard opens with Tailscale on and fails with it off.

## Stage 6. Password vault

- Install Vaultwarden.
- Set up Tailscale Serve.
- Create the account and two-step login.
- Turn sign-ups off.
- Connect the phone.
- Make the first backup.

**Test.** Save a dummy login on one device and see it appear on another. Try to register a second account and confirm it is refused.

## Stage 7. DNS filtering

- Install AdGuard Home and map the ports.
- Choose upstream resolvers.
- Point one PC at it.
- Flush the cache.
- Add a DNS monitor.

**Test.** nslookup names your server, and the query log shows your PC.

## Stage 8. Recovery drill

- Write down how to restore automatic DNS.
- Restore one file from backup.
- Restore app data into a test copy.
- Store recovery codes offline.

**Test.** Another day, follow your own notes without searching online. Fix any step that was unclear.

## Address and service record

| Service | Local address and port | Data folder | Backed up |
| --- | --- | --- | --- |
| ZimaOS dashboard |  |  |  |
| AdGuard Home |  |  |  |
| Vaultwarden |  |  |  |
| Uptime Kuma |  |  |  |

## Change log

| Date | Change | Reason | Test result | How to undo |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## Lessons learned

After each stage write three short notes. What did you expect? What happened? What would you do differently? These notes turn a list of installed apps into evidence that you understand them. They are also the part of a GitHub project that nobody else can copy.
