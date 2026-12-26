# 7. Apps and Uptime Kuma

Once ZimaOS was running with my data on it, the next step was connecting apps. This chapter explains how to add apps safely and uses Uptime Kuma as the first example.

<img src="../images/07-current.svg" alt="A home network with a server, a PC and a phone behind a Virgin Media hub" width="640">

## Before installing any app

Ask four questions.

1. What problem does it solve for me?
2. Where will it keep its data?
3. Which port will it use?
4. How will I back it up?

It is tempting to install twenty apps in one evening. Add them one at a time. When something breaks you will know what changed.

## Installing from the app store

Open the app store on the dashboard, search for the app and choose install. When it finishes, an icon appears. Open it and complete the first setup screen. Many apps let anyone who reaches that screen create the first admin account, so finish it straight away.

The app settings show the port mappings and folders. Take note of them in your setup record. Some stores list more than one version of an app from different publishers. Read the description and prefer an official or well-maintained entry.

## Updating

Update apps through ZimaOS unless the app documentation says otherwise. Containers often cannot update themselves from inside their own web page. Before a large update, back up the app folder. After it, open the app and confirm it still works.

## Uptime Kuma

Uptime Kuma checks whether things are reachable and records the result. It gives you a simple page showing what is up and what is down.

### Set it up

1. Install Uptime Kuma from the app store.
2. Open it and create the admin account.
3. Choose to add a new monitor.
4. Pick a monitor type.
5. Give it a clear name, enter the address and save.

### Useful monitors

| Monitor | Type | Target |
| --- | --- | --- |
| Router | Ping | The router address |
| ZimaOS dashboard | HTTP | The server address |
| AdGuard Home page | HTTP | Server address and web port |
| DNS answers | DNS | Ask your server to resolve a known website |
| Vaultwarden | HTTP | Its address and port |
| Internet | Ping | A well-known public resolver |

The DNS monitor is the most useful one after you add AdGuard Home, because a web page can load while DNS itself is broken.

### Sensible settings

A check every 60 seconds is enough at home. Allow a few retries before an alert so that one dropped packet does not wake you. If you add notifications, choose a method that does not depend entirely on the server you are monitoring.

### Its limits

Uptime Kuma runs on the server. If the whole server is off, it cannot tell you. It is excellent for spotting a single stopped app or a network problem. It is not a full safety net.

## Organising the dashboard

Keep names consistent and remove apps you tried and did not keep. An unused app still takes space, may still listen on a port and may still need security updates. When you remove one, decide whether to keep its data folder.

## Watching resources

Look at processor, memory and storage use after each new app. If the server becomes slow, check which app grew. Logs are another common cause of a full system drive, so check free space monthly.

## Ideas for later

A media server is a natural next app, for films and videos you own. Video conversion can be demanding, so check what your processor supports. Add it only when the basics are stable and backed up.
