# 15. Fault-finding walkthroughs

Each walkthrough below starts with a symptom and works towards the cause. Follow the steps in order and stop when the problem is solved.

<img src="../images/10-dns.svg" alt="The path of a DNS lookup" width="520">

## Websites stop loading on my PC

1. Ping the router. If there is no reply, fix the cable or adapter.
2. Ping 1.1.1.1. If there is no reply, check the hub lights and your provider's status page.
3. Run nslookup on a website. If it times out, note which resolver it tried.
4. Ping the server. If it is down, set Windows DNS to automatic to get online.
5. If the server is up, open AdGuard Home and check it is running.
6. Check the upstream resolvers with the test button.
7. When fixed, set the manual DNS again and flush the cache.

The lesson is that a DNS failure looks like an internet failure. Test a plain address first.

## One website is broken

1. Reload the page with the query log open.
2. Filter the log to your PC.
3. Look for blocked entries at the time of the fault.
4. Allow one domain and test again.
5. If it did not help, remove that allow rule before trying the next.

If nothing is blocked, the cause is somewhere else, such as a browser extension or the website itself.

## Ads still appear

1. Run nslookup and confirm your server answers.
2. Check for a second DNS server in the adapter settings.
3. Check IPv6 DNS.
4. Check the browser's secure DNS setting.
5. Check the query log for that device.
6. Remember that ads from the same domain as the content cannot be removed by DNS.

## The AdGuard Home app will not start

1. Read the app log.
2. Look for a message saying an address is already in use.
3. Check the web port mapping and port 53.
4. Look for another DNS app, such as a leftover Pi-hole, and stop it.
5. Change the web port if that is the conflict. Keep DNS on 53.
6. Restart and test with nslookup.

## I cannot reach the server away from home

1. Check the phone's Tailscale switch is on.
2. Check both devices show in the admin console.
3. Check the server has not reached key expiry.
4. Try the number address beginning with 100.
5. If the number works and the name fails, look at MagicDNS.
6. If neither works, check at home whether the Tailscale app is running.

## The vault will not sync

1. Open the full https address in the phone browser.
2. If it fails, check Tailscale on the phone.
3. Check the Vaultwarden app is running.
4. In the Tailscale terminal, run the serve status command.
5. Confirm the port in the status matches the app's port.
6. Check the server date and time.
7. Sign out of the mobile app only after confirming your web login works.

The last step matters. Signing out removes the local copy from the phone, which you do not want to lose while the server is faulty.

## Uploads are slow

1. Check the server is on a cable.
2. Check the PC connection. WiFi is often the limit.
3. Copy one large file and then many small ones. Small files are normally much slower.
4. Check processor and drive activity on the dashboard.
5. Check whether another backup or download is running.
6. If copying over Tailscale at home, use the local address and compare.

## A drive disappears

1. Do not format anything.
2. Shut down cleanly.
3. Reseat the data and power cables.
4. Start and check the storage view.
5. If it returns, copy important files off straight away and check its health.
6. If it does not, restore from backup onto a new drive.

## The server will not switch on

1. Check the socket with another device.
2. Check the power lead and the switch on the power supply.
3. Disconnect extra USB devices.
4. Connect a monitor and watch for messages.
5. Note any beeps or lights and look them up for your model.

Do not open a power supply. It can hold a dangerous charge.

## I changed something and cannot remember what

Stop changing things. Compare the current settings with your setup record. Look at the dates on recent app updates. Undo the most recent change and test. This is why the record in chapter 2 is worth keeping.

## How to ask for help

Give the system version, the app version, what you expected, what happened, the exact error and what you already tried. Remove passwords, keys, public addresses and tailnet names before posting. A clear question usually gets a faster and better answer.
