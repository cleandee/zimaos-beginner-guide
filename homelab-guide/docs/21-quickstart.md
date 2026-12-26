# 21. The whole build as one story

This final chapter walks through the build from start to finish in plain language. Read it before you begin to see the shape of the job, or afterwards to check that nothing was missed. Each part points back to the chapter with the full steps.

<img src="../images/01-journey.svg" alt="From TrueNAS to ZimaOS and on to a firewall" width="520">

## Gather and protect

Start with a spare computer and a list of what you want it to do. Keep that list short. Storing files, reaching them from your phone, keeping passwords and filtering domains are plenty for a first build. Check that the computer is 64-bit, supports UEFI and has a wired network port. Look at the health of its drives.

Then protect your files. Copy them somewhere that will not be touched during the install and open a few copies to make sure they work. This is the least exciting step and the one that matters most. Chapter 2 has the full checklist.

## Choose a system

My first choice was TrueNAS with NetBird. It is a serious storage system, but the number of new ideas became too confusing for me. If you want to try it, chapters 3 and 4 explain pools, datasets, shares and setup keys. Give yourself time and do not use your only copy of anything.

I switched to ZimaOS. If you feel the same way, move on without guilt. Trying a tool, finding its limits for you and choosing another is a normal part of technical work. Write down why you changed, because that reasoning is useful later.

## Install and settle

Flash the ZimaOS installer to a USB drive, turn off Secure Boot, boot from the drive and choose the correct target disk. Open the dashboard from another computer, create your account and give the server a fixed address. Restart it and confirm the same page loads. Chapter 5 covers each step.

Do not install apps yet. First look at storage and decide where files and app data will live. Ten minutes of thought here saves an evening of moving folders.

## Bring your data over

Create a simple folder structure and copy a small batch. Check it, then copy the rest by category. Compare counts and sizes and keep the originals until a second backup exists. Then plan the regular backup, including the folders where your apps keep their databases. Chapter 6 explains how.

## Add apps one at a time

Install Uptime Kuma first if you want to watch the others arrive. Give each monitor a plain name. Then add the apps that do the work. After each one, open it, create its account, note its port and data folder and check the server still behaves. If a problem appears, you know which change caused it.

## Reach it safely

Set up Tailscale on the server and your phone. Test on mobile data with the switch on and then off. The page should load in the first case and fail in the second. That small test tells you more than any green status light. Chapter 8 also explains the difference between sharing privately with Serve and publishing with Funnel.

## Look after passwords

Add Vaultwarden only when you are prepared to back it up. Give it an HTTPS address through Tailscale Serve, create your account, turn on two-step login and close sign-ups. Connect your phone and test with a made-up login before moving real ones. Copy the data folder to your backup and prove that you can restore it. Chapter 9 has the commands.

## Filter domains

Install AdGuard Home, map port 53 for both TCP and UDP and finish the setup wizard. Point one device at it first. Use nslookup to prove that device is really using your server, then watch the query log. When a site breaks, allow only the domain that caused it. Keep a written note of how to return to automatic DNS. Chapter 10 covers the settings.

At this stage my Windows PC uses AdGuard Home. The hub does not offer the DNS setting needed to hand it to everything else.

## Plan the next stage

The next step for me is a new router setup with my own firewall. The hub would act as a modem, the firewall would handle routing and give every device the address of AdGuard Home and a separate access point would provide WiFi. It is a plan, not a finished part of this build.

Before spending money, draw the network, check the hub model, list the hardware and write the way back to the old setup. Chapters 11 and 18 will help. Build it in stages and test the internet after each one.

## Keep going

A finished server is never completely finished. Update it, check its drives, restore a test file and remove what you no longer use. Keep the change log honest. When something fails, treat it as material for your next entry and not as proof that you cannot do this.

If you follow only part of this guide, make it this part. Keep a second copy of your files, keep the server private, change one thing at a time and write down what happened.
