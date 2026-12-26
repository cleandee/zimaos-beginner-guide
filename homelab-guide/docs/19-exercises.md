# 19. Practice exercises

These short exercises check that you can use the server, not just install it. Try each one before reading the hint. Do them at a quiet time and undo any temporary change when you finish.

<img src="../images/12-fix.svg" alt="The troubleshooting order" width="520">

## Exercise 1. Find your server without bookmarks

Pretend you lost the address. Find it again using only your router's device list. Then check it against your setup record.

**Hint.** Look for the device name you chose during setup. If several devices look similar, unplug the server cable briefly and see which entry drops away. The list may take a few minutes to update.

**What you learn.** A clear device name and a reserved address save time.

## Exercise 2. Recover a deleted file

Create a harmless test file, include it in your next backup and then delete it from the server. Bring it back from the backup and open it.

**Hint.** Do not practise on a file you care about. Time how long the recovery takes and note every step you had to work out.

**What you learn.** You find out whether your backup is usable before you need it.

## Exercise 3. Stop an app on purpose

Stop a test app from the dashboard. Watch what Uptime Kuma reports and how long it takes. Start the app again and confirm the monitor recovers.

**Hint.** The check interval and retry count control the delay. If nothing changes, the monitor may be testing the server and not the app's own port.

**What you learn.** A monitor is only as good as the thing it checks.

## Exercise 4. Separate a DNS fault from an internet fault

Stop AdGuard Home for a short time. On your PC, ping 1.1.1.1 and then run nslookup on a website. Write down what differs. Start the app and test again.

**Hint.** The ping should still work because it uses an address. The lookup should fail if your PC depends only on the server. If it still succeeds, find out which resolver answered.

**What you learn.** You can now explain the most common home network confusion.

## Exercise 5. Prove your server is private

Turn off WiFi and Tailscale on your phone. Try to open the server's local address and its Tailscale address. Neither should load. Turn Tailscale on and try the Tailscale address again.

**Hint.** Close the old browser tab first so that you are not looking at a saved copy of the page.

**What you learn.** Access comes from your private network and not from an open port.

## Exercise 6. Explain one setting

Pick any port mapping in one of your apps. Say aloud which number belongs to the server, which belongs to the container and what would happen if another app already used the server number.

**Hint.** Chapter 1 has the building and door comparison. Check the app settings screen to see which side is which.

**What you learn.** If you can explain a setting, you can troubleshoot it.

## Exercise 7. Follow your own notes

Ask someone to read your recovery steps for DNS while you watch without helping. Note where they pause or guess.

**Hint.** Replace vague lines such as change the DNS back with the exact menu path you used.

**What you learn.** Good documentation works for a person who was not there when you built it. That is the whole aim of this guide.

## Exercise 8. Plan the firewall on paper

Draw the hub, firewall, switch, access point and server. Label each connection and write the address each device will have. Then mark what stops working if each one is switched off.

**Hint.** Use the address table in chapter 18. Keep the drawing with your setup record and compare it with the real build later.

**What you learn.** Planning exposes missing hardware and weak points before you spend money.

## After the exercises

Choose the one you found hardest and write it up as a dated note in your repository. Include what confused you. Revisit it in a month and see whether you can do it from memory. Progress that you can show is more convincing than a long list of tools.
