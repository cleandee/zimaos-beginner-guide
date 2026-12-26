# 2. Hardware and preparation

A calm hour of preparation prevents most bad evenings. This chapter covers what to gather, what to check and what to write down.

<img src="../images/02-prepare.svg" alt="Four preparation steps before installing" width="520">

## Choosing a computer

You probably do not need new hardware. An old desktop or mini PC often makes a good first server. Check these points.

| Part | What to look for |
| --- | --- |
| Processor | 64-bit Intel or AMD |
| Firmware | UEFI support. ZimaOS does not support old Legacy BIOS in its normal install |
| Memory | 8GB is a comfortable starting point |
| System drive | A small SSD |
| Data drive | One or more separate drives |
| Network | A wired Ethernet port |
| Power | Sensible idle use, because it may run all day |

TrueNAS has its own requirements, so check its official hardware guide if you plan to follow chapter 3. It expects a dedicated system drive that you cannot also use for your files.

## Why wired matters

Plug the server into the router with an Ethernet cable. WiFi on a server causes slow transfers and random disconnections, and some server systems will not support your wireless card at all. A cable removes a whole class of problems.

## Inspect the drives

Old drives fail. Before trusting one with files, check its health using its SMART data. Windows tools such as CrystalDiskInfo can read it. Replace any drive that reports reallocated or pending sectors and keeps climbing. A healthy report is not a promise, which is why chapter 6 covers backups.

## Back up first

Installing an operating system erases the target drive. So can creating a storage pool. Copy anything you care about from every drive that will be inside the server. Then unplug any external backup drive before you start installing, so that you cannot select it by mistake.

## What you need on the desk

- A USB drive of at least 8GB that you can erase.
- A monitor, keyboard and mouse for the server.
- A second computer to download images and use web pages.
- An Ethernet cable.
- The balenaEtcher flashing tool.
- A notebook or a password manager for your settings.

## Write a setup record

Start a simple record now. Note the server name, its reserved address, which drive is which, each app and its port, and the date you changed things. Do not write passwords in a file that you will publish. This record becomes very useful when something breaks six months later, because you will not remember what you chose.

| Item | Example |
| --- | --- |
| Server name | homeserver |
| Local address | 192.168.0.50 |
| System drive | 120GB SSD |
| Data drive | 2TB hard drive |
| Dashboard | http address of the server |
| Last change | Installed Uptime Kuma |

## Make a USB installer

1. Download the installer image from the official site or release page of the system you chose.
2. Open balenaEtcher.
3. Choose the image file.
4. Choose the USB drive. Read the drive name and size twice.
5. Start flashing and wait for the check to finish.
6. Eject the drive safely.

The ZimaOS community guidance recommends balenaEtcher and warns that some other USB tools do not handle its image properly.

## Change the firmware settings

Plug the USB drive into the server and switch it on. Press the key that opens the firmware setup or boot menu. It is often Delete, F2, F10, F11 or F12, depending on the maker.

- Turn on UEFI boot.
- Turn off Secure Boot for ZimaOS.
- Choose the USB drive as the first boot device, or pick it from the boot menu.
- Consider turning on the setting that powers the PC back on after a power cut.
- Enable virtualisation options if you expect to run virtual machines.

Take a photo of each settings screen before you change it. If the PC stops booting, you can put things back.

## Common preparation problems

If the USB drive does not appear, try another port, preferably one on the back of the machine. If it still does not appear, flash it again. If the screen stays black, check the monitor cable is in the graphics card when one is fitted. If the machine only offers Legacy boot, it may be too old for a normal ZimaOS install.

## Ready check

You are ready when your files are copied elsewhere, the server is wired to the router, the USB installer is made and your setup record has been started.
