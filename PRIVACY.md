# BeaconDesk privacy statement

BeaconDesk is a self-hosted remote desktop app. It connects only to the BeaconDesk
servers its owner runs: the ID/relay server and the BeaconDesk account server, reached
over a private Tailscale network.

- **No third-party cloud.** BeaconDesk does not use RustDesk's public servers or any
  other outside service for connections, accounts, or updates.
- **What the account server stores:** your sign-in details, the list of your devices
  (ID, name, operating system, online status), your address book, and logs of remote
  sessions, file transfers and security alarms (which devices, when, and for file
  transfers the file paths).
- **Screen, keyboard, file and clipboard data** pass between your own devices, end-to-end
  encrypted, either directly or through your own relay server. They are not recorded.
- **Google sign-in** (if enabled) only gives the account server your email address and name.

BeaconDesk is a modified version of [RustDesk](https://github.com/rustdesk/rustdesk),
licensed under the GNU AGPL-3.0. This repository is its complete source code.
