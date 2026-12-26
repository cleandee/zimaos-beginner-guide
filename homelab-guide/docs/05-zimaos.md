# 5. Installing ZimaOS

ZimaOS is a server system with a friendly web dashboard and an app store. It grew out of CasaOS. You can install it on Zima hardware or on many ordinary x86-64 PCs that support UEFI.

<img src="../images/05-zima.svg" alt="The four stages of installing ZimaOS" width="520">

## Why it suited the job

The dashboard puts files, storage and apps in one place. Many apps install with a click, and the system handles the container details for you. You still benefit from knowing what ports and volumes are, but you do not have to write configuration files to get started.

Simple does not mean you can skip security or backups. Those remain your job.

## Get the image

Open the official ZimaOS releases page and download the latest installer image. The file name ends in installer.img and includes a version number. Flash it with balenaEtcher as described in chapter 2.

## Run the installer

1. Plug the USB drive and an Ethernet cable into the server.
2. Start the PC and open the boot menu.
3. Pick the USB entry that says UEFI.
4. Follow the prompts until you reach disk selection.
5. Choose the system drive carefully. **Everything on the selected disk is erased.**
6. Confirm and wait.
7. Remove the USB drive when told to and restart.

If you are unsure which disk is which, power off and disconnect the data drives. Connect them again after the install. This takes a few minutes and removes the risk of wiping the wrong one.

## Find the dashboard

On another computer on the same network, open a browser and enter the server's local address. You can find that address on the server screen or in the router's list of connected devices. Create your account when asked. Use a long unique password.

Bookmark the page. Then reserve the address in your router so the bookmark keeps working.

## First settings

- Set a clear device name.
- Check the time zone.
- Install any system update.
- Open the storage section and confirm each drive is listed with the expected size.
- Decide which drive will hold app data before you install many apps.

That last point matters. Moving app data later is more work than choosing well at the start.

## Add data drives

New drives may need to be formatted before ZimaOS can use them. Formatting erases them, so confirm the name and size first. If a drive came from TrueNAS it will carry a ZFS pool. Do not assume your old files will appear. Copy them off before the switch.

If you have two or more matching drives, ZimaOS offers RAID options. RAID keeps the server running after some drive failures. It does not protect you from deletion, malware, theft or fire.

## Explore the dashboard

Spend ten minutes clicking around before installing anything. Find the files area, the app store, the settings page and the storage view. Create a test folder, upload a picture, download it again and delete it. You now know the basic loop.

## Shutting down properly

Use the dashboard to restart or shut down. Pulling the power while the server writes data can damage files or app databases. If power cuts happen often where you live, a small UPS is worth considering.

## Troubleshooting the install

| Problem | Try this |
| --- | --- |
| USB not listed | Another port, reflash and check UEFI is enabled |
| Installer fails to start | Turn off Secure Boot |
| Stops part way | Download the image again and test another USB drive |
| Target disk missing | Check cables and the storage mode in the firmware |
| Boots back into the installer | Remove the USB drive |
| Dashboard will not load | Check the cable, the address and the router device list |

## Record what you did

Add the ZimaOS version, the system drive, the data drives and the dashboard address to your setup record. Take screenshots of the finished dashboard for your repository after hiding addresses, names and personal file titles.
