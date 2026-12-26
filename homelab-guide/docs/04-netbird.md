# 4. NetBird

NetBird was my first tool for reaching the server remotely. This chapter explains what it does and how to set it up on TrueNAS. If you are going straight to Tailscale, read the first section and move on.

<img src="../images/04-netbird.svg" alt="Four steps to join a NetBird network" width="520">

## What NetBird does

NetBird creates a private network between your devices using WireGuard. You install a client on each device and sign them into the same account. They can then talk to each other from different places, usually without opening any router ports.

The service you sign into coordinates the devices. Your files travel through encrypted connections between them. Some people host their own NetBird management server, but that adds a lot of moving parts. A beginner should start with the hosted service.

## Peers, keys and policies

Each device on the network is a **peer**. A **setup key** lets a device without a normal login screen join your network. Servers use these. **Access policies** decide which peers may talk to which.

A setup key is as sensitive as a password. Anyone holding a reusable one may be able to add a device to your network. Never put a key in a screenshot, a public repository or a chat.

## Create the account and key

1. Create a NetBird account on the official site.
2. Turn on two-step verification with your sign-in provider.
3. Open the setup keys area in the dashboard.
4. Create a key for the server.
5. Make it single use if possible and give it a clear name.
6. Copy it straight into the app settings. Do not save it in a plain text file.

## Install the app on TrueNAS

1. Make sure apps have a storage pool selected.
2. Open the catalogue and search for NetBird.
3. Choose install.
4. Paste in the setup key.
5. Leave the other settings at their defaults unless the official instructions say otherwise.
6. Save and wait for the app to report that it is running.

Field names change between app versions, so follow the help text on the install screen.

## Add a second device

Install the NetBird client on your phone or laptop and sign in with the same account. Both devices should now appear in the dashboard. Each has a private NetBird address.

## Test it properly

A test on home WiFi proves very little, because your devices can already reach each other locally. Turn WiFi off on the phone and use mobile data. Then open the TrueNAS web page using the server's NetBird address. If it loads, remote access works.

## When it does not work

| Symptom | What to check |
| --- | --- |
| App will not start | The logs, the setup key and whether the key has expired |
| Server missing from dashboard | Internet access on the server and the correct date and time |
| Both show online but no page | Access policies and the address you typed |
| Works at home only | Whether the client is connected on the phone |
| Local network devices unreachable | Network routes, which need separate setup |

Note the difference in the last row. Installing NetBird inside an app may give access to that server without giving access to everything else at home. Reaching other devices needs a routing peer and a matching route. This is one of the places where a simple idea turns complicated.

## Keeping it tidy

Remove old peers when you stop using a device. Revoke keys you no longer need. If you move away from NetBird, uninstall the app, delete the peer and delete the key. Running two overlay networks on the same machine can make troubleshooting harder, so pick one once you have decided.

## What this stage teaches

Even if you later switch, you have now learned what a private overlay network is, why keys matter and why you should test from outside your house. All three apply directly to Tailscale in chapter 8.
