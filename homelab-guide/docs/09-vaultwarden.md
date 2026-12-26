# 9. Vaultwarden

Vaultwarden is a lightweight, unofficial server that works with Bitwarden apps. It lets you keep your password vault on your own hardware. It is powerful and it carries real responsibility, so read the warnings first.

<img src="../images/09-vault.svg" alt="The phone reaches Vaultwarden through the tailnet and Tailscale Serve" width="520">

## Decide whether you should

If your server dies and you have no backup, your passwords may be gone. If you are not ready to back it up, a hosted password manager is the safer choice. There is no shame in that.

## Install it

1. Install Vaultwarden from the ZimaOS app store.
2. Open the app settings and note the host port and the data folder.
3. Start the app.

A browser may show a message saying that HTTPS is required. That is expected. The web vault needs a secure page.

## Add HTTPS with Tailscale

Make sure chapter 8 is complete and that MagicDNS and HTTPS certificates are on. Open the terminal for the Tailscale app from the ZimaOS dashboard. Run this, replacing 10380 with the host port your own Vaultwarden uses.

```bash
tailscale serve --bg --https=10380 localhost:10380
```

The command prints an address. It starts with https, then your server name, the tailnet name ending in ts.net and the port. Open that exact address.

If the command cannot reach the app, the Tailscale container may not see the server through localhost. Check the app network settings and the community guidance for your version. If Vaultwarden later fails to start because its port is busy, give Serve a different outside port, such as 8443, while keeping the app port on the right.

```bash
tailscale serve --bg --https=8443 localhost:10380
```

## Create your account

Open the secure address and create your account. Choose a long master password made from several unrelated words. Use it nowhere else. Nobody can reset it for you, so plan how you will remember it. A written copy stored somewhere physically safe is reasonable.

Then turn on two-step login and save the recovery code somewhere outside the vault.

## Turn sign-ups off

Once your account exists, stop new registrations. I turned mine off. In the app settings, set the environment variable below, then restart the app.

```text
SIGNUPS_ALLOWED=false
```

If you use the admin page, a saved setting there can override the variable. After restarting, try to register a test account. It should be refused.

The admin page is optional. If you enable it, protect it with a strong token. If you do not need it, leave it off.

## Connect your iPhone

1. Install the Bitwarden app.
2. On the sign-in screen, choose a self-hosted server.
3. Enter your full https address including the port.
4. Sign in and complete two-step login.
5. In iPhone settings, allow Bitwarden to fill passwords.

Keep Tailscale on when you need to sync. The app keeps an encrypted local copy, so you can often still read saved items when the server is unreachable. Do not rely on that as a backup.

## Move your passwords over

Add a few test logins first and check they sync. Then export from your old manager and import into Vaultwarden. An export file is often plain text, so delete it securely once you have confirmed the import. Do not leave it in Downloads or upload it anywhere.

## Back it up

Stop the app, copy its whole data folder to your backup drive and start it again. That folder holds the database and attachments. Also consider an encrypted export from the web vault and keep it offline.

Test the backup at least once by restoring it into a temporary copy of the app or another machine.

## Keep it updated

Password software deserves prompt updates. Check for new versions monthly and read the release notes. Back up before updating.

## If something goes wrong

| Symptom | Check |
| --- | --- |
| HTTPS required message | You opened the plain address |
| Page does not load | Tailscale on, app running and serve status |
| App cannot sign in | The address includes https and the correct port |
| Sync fails away from home | Tailscale connected on the phone |
| Registration still open | Restart and check admin page settings |
