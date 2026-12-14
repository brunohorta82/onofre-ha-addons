# OnOfre add-ons for Home Assistant

🇵🇹 [Versão em português](README.md)

[![Add to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fbrunohorta82%2Fonofre-ha-addons)

| Add-on | What for |
|---|---|
| [**OnOfre CloudIO Link**](cloudio_link/) | Remote access to your Home Assistant through CloudIO, without Nabu Casa, HA Link or opening router ports. |

## OnOfre CloudIO Link

### What it is

It connects your Home Assistant to [CloudIO](https://cloudio.bhonofre.pt) through a secure outbound tunnel. You get:

- **Your own remote address**, `https://<house-id>.casa.bhonofre.pt`, with a valid HTTPS certificate, for the browser
  and the official Home Assistant Companion app.
- **Control from the OnOfre apps** (iOS and Android) and the CloudIO panel.
- **Alexa** with your Home Assistant devices, through the CloudIO bridge.

It replaces Nabu Casa (Home Assistant Cloud) or HA Link for remote access. No static IP, dynamic DNS, port forwarding
or certificates; it works behind any router, CGNAT or mobile network.

<p align="center">
  <img src="docs/img/ingress-emparelhar.png" width="380" alt="Add-on page with the code and QR">
  <img src="docs/img/ingress-manual-en.png" width="380" alt="Add-on page asking for the configuration.yaml lines">
</p>

### Requirements

- **Home Assistant OS** or **Supervised**. Container (Docker) and Core installs have no add-ons, so they cannot use it.
- 64-bit hardware: **aarch64** (Raspberry Pi 4/5, HA Green/Yellow…) or **amd64**.
- An OnOfre / CloudIO account (the same as the OnOfre apps).

### 1. Add the repository

Click the button above, or: **Settings › Add-ons › Add-on Store › ⋮ › Repositories**, paste
`https://github.com/brunohorta82/onofre-ha-addons`, **Add**, **Close**. (This is not HACS.)

### 2. Install and start

Open **OnOfre CloudIO Link** in the store › **Install** (the first build takes a minute or two) › enable **Start on boot**
and **Show in sidebar** › **Start** › **Open web UI**. Nothing to configure.

### 3. Pair with the code or QR

The add-on shows an **8-character code** and a **QR** (also in a notification and the log). In the **OnOfre app**:
**Integrations › Home Assistant › Connect** and scan the QR or type the code; or in the **CloudIO panel**:
<https://cloudio.bhonofre.pt/panel/#home-assistant/ligar>. Codes last **10 minutes**; a new one appears by itself.

### 4. Authorize CloudIO in Home Assistant

The app shows **Authorize**: it opens **your** Home Assistant login through your remote address; sign in as usual and
you are back in the app, **Online**. CloudIO never sees your password; it gets a token it refreshes on its own.

### 5. The configuration.yaml change (once)

Home Assistant only accepts proxied requests from trusted proxies; otherwise the remote address answers **400: Bad
Request**. Needed lines:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 172.30.32.0/23
```

- **No `http:` block yet:** the add-on backs up the file (`configuration.cloudio-link-<date>.bak`), appends the lines,
  runs a configuration check (restoring the backup on error) and asks for **one restart** (button **Restart Home
  Assistant** on the add-on page, or Settings › System › Restart).
- **`http:` block already there** (own SSL, another proxy…): the add-on **does not touch it** and shows the exact lines
  to add (page, notification, log). Add `use_x_forwarded_for` and the `172.30.32.0/23` entry to your existing block,
  then restart.
- Home Assistant served over HTTPS (`ssl_certificate`) is detected automatically.

### House address, Alexa, unpairing

- Address: `https://<house-id>.casa.bhonofre.pt` (add-on page and app). Put it as the **External URL** in the Companion
  app. It survives re-pairing on the same account.
- Alexa: enable the **OnOfre** skill, sign in with your OnOfre account, discover devices.
- **Unpair** on the add-on page removes the local credentials. **Access › Revoke remote access** in the OnOfre app cuts
  the tunnel server-side within seconds; **Revoke authorization** removes CloudIO's Home Assistant token (also under
  Profile › Security › Refresh tokens in Home Assistant).

### Troubleshooting

- **Tunnel down:** check the add-on is running and its log; Home Assistant needs outbound 443. Tap **Try again** in
  the app or restart the add-on. If access was revoked, a new code is already on the add-on page.
- **Authorization expired:** tap **Authorize again** in the app.
- **400: Bad Request:** the configuration.yaml change or the restart is missing; make sure `172.30.32.0/23` is in
  `trusted_proxies`.
- **Code expired / rejected:** codes last 10 minutes and work once; use the current one or **Get another code**.
- Set `log_level: debug` for more detail.

### Privacy and security

Your Home Assistant and its data stay at home; CloudIO only forwards the encrypted connection. Logins are always your
own Home Assistant's. Nothing is opened on your router. Credentials live in the add-on's `/data` (mode 600). Each house
has its own tunnel token; revoking cuts it at once. configuration.yaml is only edited when there is no `http:` block,
with a backup and a config check. Open source.

### Backups (5 GB)

Each house gets **5 GB** of WebDAV backup space at `https://backups.casa.bhonofre.pt`. Per-house credentials are not
created automatically at pairing yet; ask OnOfre support for now.

### Options

| Option | Default | |
|---|---|---|
| `cloudio_url` | `https://cloudio.bhonofre.pt` | CloudIO server. Changing it drops the pairing. |
| `log_level` | `info` | Log detail. |

License: [MIT](LICENSE).
