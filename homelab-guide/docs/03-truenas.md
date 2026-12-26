# 3. My first attempt with TrueNAS

I began with TrueNAS and the NetBird app. It became too confusing for me, so I moved on. This chapter walks through that route so you can try it and decide for yourself. Skip it if you only want the ZimaOS setup.

## What TrueNAS is

TrueNAS is a storage-focused server system. Its free version is aimed at keeping files safe and sharing them across a network, and it can also run apps. It is built around ZFS, a file system with strong features such as checksums and snapshots. Those features are powerful. They also bring new words to learn, which is where many beginners get stuck.

<img src="../images/03-truenas.svg" alt="Drives form a pool, which holds datasets, which are shared to your PC" width="520">

## The words that matter

A **pool** is a group of drives treated as one storage space. A **vdev** is a building block inside a pool. A **dataset** is like a folder with its own settings and permissions. A **share** makes a dataset visible to other computers. A **snapshot** records how a dataset looked at one moment.

If you only remember one chain, remember this one. Drives make a pool, a pool holds datasets and a share exposes a dataset.

## Install it

1. Download the installer image from the official TrueNAS site.
2. Flash it to a USB drive as described in chapter 2.
3. Boot the server from the USB drive.
4. Choose the install option.
5. Select the small system drive. Do not select a data drive.
6. Set the admin password when asked.
7. Restart and remove the USB drive.

The screen on the server will show a web address. Open that address in a browser on your other computer and sign in. Reserve the address in your router so it stays the same.

## Set the basics

Check the time zone and set it to Europe/London if you are in the UK. Wrong time causes confusing certificate and login errors. Then install any pending updates before you add data.

## Create a pool

Go to the storage area and choose to create a pool. You will be asked how to arrange the drives.

| Layout | Drives needed | Survives | Trade-off |
| --- | --- | --- | --- |
| Stripe | 1 or more | No drive failure | Most space, least safety |
| Mirror | 2 or more | One failure in a pair | Half the space with two drives |
| RAIDZ1 | 3 or more | One failure | Loses about one drive of space |
| RAIDZ2 | 4 or more | Two failures | Loses about two drives of space |

With one drive you only have a stripe. That is fine for learning if your files exist somewhere else too. Redundancy keeps you running after a drive dies, but it is not a backup. It will not save you from deleting a file, a theft or a fire.

Read the warning before you confirm. Creating a pool erases the selected drives.

## Create a dataset and a user

Create a dataset for your files, for example one called documents. Then create a normal user for file access. Do not use your admin account for everyday sharing. Give the new user permission to read and write that dataset.

Permissions are the most common source of frustration here. If your PC can see the share but cannot save to it, check which user owns the dataset and what that user may do.

## Share it with Windows

1. Open the shares area and add an SMB share.
2. Choose the dataset you made.
3. Start the SMB service when prompted.
4. On your Windows PC, open File Explorer and type two backslashes followed by the server address.
5. Sign in with the file user.

Copy one test file, open it and delete it. This proves that reading and writing both work.

## Set up apps

Apps on TrueNAS need a pool to store their data. The apps screen asks you to choose one the first time. After that you can browse the catalogue and install apps such as NetBird, which the next chapter covers.

## Turn on protection

Set a periodic snapshot task for important datasets. A snapshot lets you recover a file you changed or removed by mistake. Also check the alerts panel, because TrueNAS reports drive problems there. Keep a copy of the system configuration file, which the settings area can export. Store it off the server since it can contain sensitive information.

## Why it can feel confusing

TrueNAS asks you to make real decisions early. You need to understand pools, datasets, permissions, shares and app storage before the first app feels natural. None of these are bad ideas. They simply arrive all at once.

That was the point where I decided it was too confusing for me and tried ZimaOS. Changing tools is a fair choice. The goal is a server you understand and can maintain.

## Before you switch systems

- Copy all files off the server to another drive.
- Open a few of the copied files to check they work.
- Note which apps you used and export their settings where possible.
- Remove the old server from any remote access dashboard.
- Remember that ZimaOS may not read your existing pool, so plan to format and copy back.
