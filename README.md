# Veydan Server

This installer sets up your own server for the Veydan messenger apps on a clean Debian 13.
It can install five parts: a relay, a media server, a push server (VPush), a call node and a bridge (VLink).
Nginx stands in front of them and Let's Encrypt gives the certificates.
Everything runs as systemd services.
You can run one server, or join several into one network.

## Requirements

- A clean Debian 13, x86_64, and root.
- A domain you control, with an A record for each name: relay, media and push (for example `relay.example.org`).
- Ports 80 and 443 open.
- For the relay engine vrelay (`RELAY_ENGINE=vrelay`, below): 8 GB of memory or more.
- If you install calls, also: 8443/tcp, 3478 udp+tcp, 3479 udp+tcp and 49152-49999/udp.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/veydanproject/Veydan-Server/main/install.sh | sudo bash
```

The installer asks:

1. Which parts to install: `relay media vpush call bridge`.
2. Your domain, and the short name of each part (`relay`, `media`, `push` become `relay.<domain>` and so on).
3. Where media files live: this server's disk, or an S3 bucket (endpoint, bucket, region, keys).
4. An e-mail for Let's Encrypt.
5. A region, a short word such as `eu` or `us`.

Then it shows the DNS records to add and waits for you.
It checks that every name points to this server before it asks for certificates.
Then it installs, and prints a card: the relay address and its key, the media and push addresses, and the reference of the call node.
The same card is saved in `/opt/veydan/server.txt` (root only).

To use the server in the app, open the link the installer prints ("Link for the app"): the app asks "Add a server?" and adds it.

### What the installer checks

`install.sh` downloads the kit of its version (`veydan-server-<version>.tar.gz`) from the release of that version and runs it.
Before it unpacks anything, it checks the kit against `SHA256SUMS` of the release and against the signature of the Veydan Project, `veydan-server-<version>.tar.gz.sig` beside it.
The signature is made offline, so a release changed on GitHub does not install: a kit without its `.sig`, or with a wrong one, is refused and nothing is unpacked.
The programs it fetches later (the relay, the bridge, the call node, VPush) are checked the same way, each by its own `.sig`.

The key is in `install.sh` and `lib/release.sh`, as `RELEASE_PUBKEY` (Ed25519, hex):

```
a809a6cf0b1ad6759ce497d75a9d1822ccc0cc68fb075e642ca95f33df2f3946
```

To check a kit by hand:

```sh
. lib/release.sh   # in a checkout of this repository
release_verify veydan-server-<version>.tar.gz server <version> veydan-server-<version>.tar.gz.sig && echo signed
```

The signature covers what the installer downloads, not the installer itself: if you do not trust the copy of `install.sh` you got, compare its `RELEASE_PUBKEY` with the one above.

## Without questions

Copy `server.conf.example` to `server.conf`, edit it, put it beside `install.sh`, and run:

```sh
sudo bash install.sh --yes
```

Options:

- `--yes` asks nothing; a missing answer keeps its default.
- `--config <file>` takes the answers from another file.
- `--lang ru` asks the questions in Russian (the `LANG` of the shell is also read).
- `--dry-run` prints what would be done and writes the files to a temporary folder.
- `--add call` adds a component to a server that is already installed.

Your answers are saved in `/opt/veydan/server.conf`.
A rerun reads that file and asks nothing.
The keys are made on the first run when empty, and never change after that.

The main settings (every setting is described in `server.conf.example`):

| Setting | Meaning |
|---|---|
| `BASE_DOMAIN` | Your domain. Short names are completed with it. |
| `COMPONENTS` | What runs here: `relay media vpush call bridge`. |
| `RELAY_HOST`, `MEDIA_HOST`, `VPUSH_HOST` | The names of this server's parts. |
| `SERVER`, `REGION`, `NETWORK` | Short words. Empty: taken from the names. |
| `S3_ENDPOINT`, `S3_BUCKET`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | A shared bucket for media. Empty endpoint: files stay on the disk. |
| `TLS`, `ACME_EMAIL` | `letsencrypt` (needs an e-mail) or `selfsigned` (for tests). |
| `FIREWALL` | `ufw` opens ssh, 80 and 443 and closes the rest; `none` leaves the firewall alone. |
| `ADMIN_PUBKEY` | Your nostr key (npub or hex), shown in the relay's NIP-11 document. Needed for a team or channel server. |
| `ACCESS_MODE` | `open`, `team` or `channel` ("Access modes" below). |
| `RELAY_ENGINE` | `vrelay` (the default) or `strfry` ("The relay engines" below). |
| `RELAY_NAME` | NIP-11 name of the relay. |
| `RELAY_RETENTION_DAYS` | Days the relay keeps messages (gift wraps) and group events. `90` by default, `0` keeps for ever. |
| `RELAY_IP_MAX_CONNECTIONS`, `RELAY_IP_CONNECTS_PER_SEC`, `RELAY_IP_CONNECT_BURST` | The limits of one client address: `20`, `10` and `20`. |
| `RELAY_MAX_CONNECTIONS` | vrelay only: connections at once. Empty: counted from the memory of the machine. |
| `PUSH_GATEWAY` | `veydan` or `off` ("Push" below). |
| `MEDIA_UPLOAD_KEY` | `required` (an upload needs the key of the server) or `open`. |
| `SKIP_DNS_CHECK` | `1`: do not compare DNS with this server's addresses (behind NAT). |

## Several servers

A network is several servers with the same network part of `server.conf`:
`BASE_DOMAIN`, `NETWORK`, `MESH_RELAYS`, `MESH_MEDIA`, `MESH_APP_KEY`, `MESH_PEER_KEY`, `MESH_STATS_KEY` and the `S3_*` settings.
On a server of the network, `veydan-server join-token` prints that part as one key.
On the new server, run the installer, answer `join` and paste the key; or run it with `--join <key>`.
It then asks a short word for the new server and makes its names from it (`beta` → `beta-relay.<domain>`), and adds them to its own `MESH_RELAYS` and `MESH_MEDIA`.
The key holds the keys of the network: give it to nobody else.

The servers that were there before do not learn the new names by themselves.
Add the new names to `MESH_RELAYS` and `MESH_MEDIA` in their `/opt/veydan/server.conf` and run `veydan-server rerun`.

- Every relay of the strfry engine connects to every other relay and syncs with it every few minutes: an event published on one relay reaches all of them.
- With an S3 bucket, every media server serves every file. With files on disks, each server serves what it took and asks the next media server for the rest.
- `MESH_ORIGINS="name=ipv4 ..."` lets the servers talk to each other by real addresses, past a CDN.

After the installer, `veydan-server` is on the server: `show`, `card`, `join-token`, `add <component>`, `status`, `rerun`, `push veydan|off`, `mode`, `invite`, `members`, `media-key required|open`, `upload-key`, `relay-engine strfry|vrelay`, `relay-import`, `relay-cleanup`, `audit`.

## Push

VPush (the component `vpush`) watches the relay of your server and wakes the phones of its users when something arrives for them.
There are two ways to reach a phone; both can be used at once.

**Through the push of the Veydan network** (`PUSH_GATEWAY=veydan`), for the official Veydan apps.
The push server of the Veydan network acts as a gateway: it learns the token of a device, the identity that took the ticket, the address of your server, the times, the sizes and which wakes are calls; it does not learn who wrote, in which chat, or what came.
No Firebase key is needed.
Turn it on at the install, or later with `veydan-server push veydan` (`off` to stop), then `veydan-server rerun`.
A server without `vpush` gets it with `veydan-server add vpush`.
With `off` your relay brings no push to the official apps, and they read it while they run.

**With a key of your own**, for apps built with your own key.
Firebase: set `FCM_APPS="<app id> ..."` in `server.conf` and put `fcm-<app id>.json` (a service account) beside the installer.
APNs: set `APNS_APPS="<bundle id> ..."`, `APNS_KEY_ID` and `APNS_TEAM_ID`, and put `apns-<bundle id>.p8` beside the installer.
With one app in either list, any file of that kind is accepted.

## Calls

The call node is the component `call`. Add it with `COMPONENTS` or `--add call`.
It is reached at the bare IP address of the server, not through nginx.

| Setting | Default | Meaning |
|---|---|---|
| `CALL_PUBLIC_IP` | this server's address | The public IPv4 of the node. |
| `CALL_PORT` | 8443 | Control and TURN/TLS, tcp. Not 80, 443 or 3478. |
| `CALL_SFU_PORT` | 3479 | The SFU, udp and tcp. |
| `CALL_RELAY_PORTS` | 49152-49999 | Media relay range, udp. Above 1023. |

Port 3478 (udp and tcp, STUN/TURN) is fixed.
Open all of these ports in the firewall of your provider.
The node's key is in `/opt/vcall/data/`: it is the node's id, keep it.

## A bridge, and helping the network

A bridge (VLink) is a door into the Veydan network for people whose direct way to it is closed.
It keeps no keys and no data of anyone: it only passes encrypted bytes on.
It needs a server with a public IPv4 address inside the country whose users you want to help, and one free TCP port (443 is best).
No domain and no certificate.

```sh
# a bridge
curl -fsSL https://raw.githubusercontent.com/veydanproject/Veydan-Server/main/install.sh | sudo bash -s -- --bridge
# a bridge and a call node on one server
curl -fsSL https://raw.githubusercontent.com/veydanproject/Veydan-Server/main/install.sh | sudo bash -s -- --volunteer
# a call node alone
curl -fsSL https://raw.githubusercontent.com/veydanproject/Veydan-Server/main/install.sh | sudo bash -s -- --call
```

The installer asks the port of the bridge (Enter keeps 443), whether the bridge is open to anybody or private, and for a call node the public address and a word for its region.
It downloads the programs from their releases (checked by `SHA256SUMS` and the signature), starts them, opens their ports in `ufw` and prints their references:

```
Bridge  203.0.113.7:443#300d0089…
  veydan://vlink/300d0089…?a=203.0.113.7%3A443
```

- **Open** (the default): the bridge and the node tell the registry of the network they exist. The network may hold a new one until it is approved; then it carries traffic. There is nothing more to do.
- **Private**: the bridge is told to nobody. Give its link to the people it is for; they add it in Chat → Settings → Network → Bridges → Add bridge.

Without questions: add `--yes` (port 443, open), or put a `server.conf` beside the installer with `BRIDGE_PORT`, `BRIDGE_PRIVATE`, `BRIDGE_PUBLIC_IP`.
A bridge sees the address of a client and how much it sends, never who writes what to whom; a call node sees the addresses and volumes of a call, never the voice or the picture.
Their keys are in `/opt/vlink/data` and `/opt/vcall/data`: keep them when you move the server.
A bridge beside a relay, media or push on one server cannot have 80 or 443: give it another port, or a server of its own.

The same in docker:

```sh
docker run -d --name vlink --restart=unless-stopped --network=host -v vlink:/data rookbeam/vlink
docker run -d --name vcall --restart=unless-stopped --network=host -v vcall:/data \
  -e VCALL_LISTEN=0.0.0.0:8443 -e VCALL_PUBLIC_IP=<your-ip> -e VCALL_REGISTRY=https://hub.veydan.net/vlink rookbeam/vcall
```

## The card of the server

`veydan-server card` prints one link that adds this server to the app: its relay, the app key, the media server and the call node it has, the push setting and the name of the network.
The link holds the app key: give it to the people who may use the server, and to nobody else.

    veydan://server/<id>?u=<relay>&k=<app key>[&m=<media>][&c=<call node>][&pu=<push server>]&p=veydan|off&n=<network>[&a=team|channel][&inv=<invite>]

`veydan-server card --contact <npub>` prints a link to your contact that carries the server along, for a person who has not got the server yet.
`veydan-server card --invite <code>` puts an invite on the card of a team or channel server.

## Access modes

Who may use the relay of your server is its access mode, `ACCESS_MODE` in `server.conf`:

| Mode | Who reads | Who writes |
|---|---|---|
| `open` | anyone who has the card | anyone who has the card |
| `team` | members | members |
| `channel` | anyone, without the key | members |

You (`ADMIN_PUBKEY`) are always a member and the one who invites; a team or channel server is not installed without it.
The first run of a server of one relay asks the mode, with `team` as the answer.
The mode is per relay: use one relay per server for a team or a channel.

```sh
veydan-server mode team                     # or open, channel; then:
veydan-server rerun
veydan-server invite                        # the card with an invite for one person, valid 7 days
veydan-server invite --uses 20 --days 30 --label sales
veydan-server invite list
veydan-server invite revoke <id>
veydan-server members list
veydan-server members add <npub|hex>
veydan-server members remove <npub|hex>
```

The relay reads a change of the members or the invites at once.
With `MEDIA_UPLOAD_KEY=required` only members upload; downloads of media by their hash stay open in every mode (the hash is inside the encrypted message).

## A private server for a team

A server of your own is a private server beside the Veydan network, not a replacement for it.
Your people keep their Veydan account and add your server to the app from its card.
The app keeps the chats and groups of a private server apart: they live on that server alone, and are marked "Private · <name of the server>".

- **A colleague who is in the Veydan network:** add the server to your own app first, then send them `veydan-server card --contact <your npub>`. They open it, the app asks "Add a server?", and the private chat with you opens; their first message reaches you as a request.
- **A person you already talk to:** in the chat with them, share your contact and choose "Invite to a private chat on <the server>". They press "Add the server" and "Open a private chat".

The staff of a channel who have not got the card can get upload keys for your media from your app, or on the server:

```sh
veydan-server upload-key <label> <pubkey hex> [days]   # a key for one person (30 days by default, 31 at most)
veydan-server upload-key revoke <label> <pubkey hex>
veydan-server upload-key list
```

Bridges and Veydan Cloud do not work with a server of your own.

## The relay engines

The relay has two engines, chosen by `RELAY_ENGINE` in `server.conf`:

- `vrelay` (the default): Veydan's own relay ([Veydan-Relay](https://github.com/veydanproject/Veydan-Relay)). `vrelay serve` holds the clients and `vrelay write` stores the events; both are systemd units in `/opt/vrelay`. The store is Apache Cassandra and the queue NATS with JetStream, run by docker compose on this machine (docker from Debian's own packages; the images pinned by version and digest in `versions.conf`).

- `strfry`: strfry, its read policy vguard in front of it, and the sync between the relays; the engine of the kits before 0.1.11, kept for a server that still runs it (`VGUARD_VERSION` of `versions.conf`, or `bin/vguard` of a kit you build, names its vguard).

vrelay needs a machine of 8 GB of memory or more; the installer stops below that.
Every program of the relay gets a memory limit counted from the machine and the other components of the server.

**Switching:** `veydan-server relay-engine vrelay`, then `veydan-server rerun`.
The installer puts vrelay up beside strfry, checks that it answers, moves the relay site of nginx to it, and only then stops strfry and vguard.
Nothing of strfry is removed: its database stays in `/opt/strfry`.
The members and invites of a team or channel server are copied to vrelay once, so the invites stay good.
vrelay starts empty: `veydan-server relay-import` brings the history of strfry into it (it skips what the store has, so it may run again).

**The way back:** `veydan-server relay-engine strfry`, then `veydan-server rerun`.
strfry and vguard start again with their database; vrelay stops with its data in `/opt/vrelay/data`.
Events written to vrelay meanwhile are not in strfry; to take them back, by hand:

```sh
VRELAY_ENV_FILE=/opt/vrelay/etc/vrelay.env /opt/vrelay/bin/vrelay export > events.jsonl   # while the containers run
runuser -u strfry -- /opt/strfry/bin/strfry --config=/opt/strfry/etc/strfry.conf import < events.jsonl
```

**For good:** `veydan-server relay-cleanup` removes strfry, vguard and their data once vrelay serves (it asks for `yes` first).
After it there is no way back to strfry as it was: `relay-engine strfry` installs it anew, empty.

## Updates

- The kit: run the install command again. It downloads the kit of its version and runs it with the saved `/opt/veydan/server.conf`; `veydan-server rerun` runs the kit already there again.
- strfry, blossom-server, Deno, sqld: change the version (and sha256) in `versions.conf`, then run `install.sh` again.
- VPush, vguard and the call node: `install -m755 <new binary> /opt/<app>/bin/<app> && systemctl restart <app>` (the app is `vpush`, `vguard` or `vcall`).
- vrelay: a new `VRELAY_VERSION` in `versions.conf` (or a new `bin/vrelay` in the kit), then `veydan-server rerun`; Cassandra and NATS: `CASSANDRA_IMAGE_TAG`, `NATS_IMAGE_TAG` (a version and its digest), then `veydan-server rerun`. The clients of the relay reconnect once.
- A bridge or a call node: run the same command again after a new version of this kit.

## What is open to the internet

| Component | Port | Why |
|---|---|---|
| every server | the ports of sshd | the admin |
| relay, media, push | 80/tcp | Let's Encrypt, and the redirect to https |
| relay, media, push | 443/tcp | nginx: the sites, TLS |
| call | `CALL_PORT`/tcp (8443) | the control of the node, TURN over TLS |
| call | 3478/udp+tcp | STUN and TURN |
| call | `CALL_SFU_PORT`/udp+tcp (3479) | the SFU of group calls |
| call | `CALL_RELAY_PORTS`/udp (49152-49999) | the relayed media of TURN |
| bridge | `BRIDGE_PORT`/tcp (443) | VLink |
| vrelay servers that share a store (`RELAY_MESH_WG`) | 51820/udp, from those servers alone | WireGuard between them |

Everything else listens on loopback.
`veydan-server audit`, run at the end of every run of the installer, lists every socket on another address and fails on one that no component of the server opens (beside sshd, DHCP, what ufw lets in, and `AUDIT_ALLOW` of `server.conf`).

Each program runs as its own unprivileged user, and nothing of the store or the queue of vrelay is reachable from outside the machine.
The passwords and keys are made at the install, kept in files readable by their program alone, and never printed.

## Where things live

| Component | Path | Kept on a rerun (a changed template is put beside it as `*.new`) |
|---|---|---|
| Installer | `/opt/veydan` | `server.conf`; the card in `server.txt` |
| Relay, engine strfry | `/opt/strfry` | `etc/strfry.conf`; the database |
| Read policy of strfry | `/opt/vguard` | your lines outside the kit block of `etc/vguard.toml`; the members and invites in `data/`, their secret `etc/access.key` |
| Relay, engine vrelay | `/opt/vrelay` | your lines outside the kit block of `etc/vrelay.env`; the secrets in `etc/secrets/` and `compose/secrets/`; the members and invites in `access/`; the data of Cassandra and NATS in `data/` |
| Media | `/opt/blossom` | `etc/config.yml` |
| Media index | `/opt/libsql` | the data in `data/` |
| Push | `/opt/vpush` | your lines outside the kit block of `etc/vpush.toml`; `etc/secrets/` |
| Calls | `/opt/vcall` | `etc/vcall.env`; `data/` (the key of the node) |
| Bridge | `/opt/vlink` | `data/` (the key of the bridge) |

Back up `/opt/veydan/server.conf`, the secrets and the data folders above.
Media files are kept 14 days since the last download, pictures (`image/jpeg`, at most 2 MiB) 90 days, then removed (the rules under `storage:` of `/opt/blossom/etc/config.yml`).

## Cloudflare

You can put Cloudflare in front of the names. The installer notices it and nginx trusts `CF-Connecting-IP` only from Cloudflare addresses.
Set these in the Cloudflare panel:

| Setting | Value | Why |
|---|---|---|
| SSL/TLS mode | Full (strict) | The server has a real certificate. `Flexible` gives a redirect loop. |
| Always Use HTTPS | off | Otherwise the first certificate is not issued. Nginx redirects to https itself. |
| Network → WebSockets | on | The relay uses websocket. |
| Bot Fight Mode | off | The apps are not browsers and would be blocked. |
| Browser Integrity Check | off | The same. |

Do not turn on "Under Attack" or challenge rules for these names.
If you use `MESH_ORIGINS`, servers of your network talk to each other past Cloudflare.

## Checks

```sh
K=<app key from the card>
curl -s -o /dev/null -w '%{http_code}\n' -H 'Accept: application/nostr+json' https://relay.example.org/            # 401
curl -s -H 'Accept: application/nostr+json' "https://relay.example.org/?key=$K"                                     # NIP-11
curl -s -o /dev/null -w '%{http_code}\n' https://media.example.org/                                                 # 404
curl -s https://push.example.org/healthz
veydan-server status
veydan-server audit
```

## Limits

- There is no uninstall. A component removed from `COMPONENTS` is not removed from the server.
- The database of strfry does not shrink when old events are deleted: the freed pages are used again. Watch the disk in the first week.
- The app key is inside the app, so anyone who has the app can query a relay with it. Message content stays encrypted; messages (gift wraps) are given only to the key that signed in, and group events only by their group. Profiles, follow and relay lists are public, as on any relay.
- Without a shared bucket, a file is lost for the network if its media server is gone.

## Load tests

One server of 8 vCPU and 16 GB holding everything (vrelay, Cassandra, NATS, nginx):

- about 5 000 stored events a second, with every client writing;
- about 25 000 clients online at a normal messaging profile;
- after a restart under 20 000 connected clients, every client back without help.

Two regions sharing one store: no message lost across a 3-minute cut of the link between them.

## Licence

AGPL-3.0-only: see `LICENSE`, `NOTICE.md` and `LICENSE-SUMMARY.md` in this folder.

Developed by Rookbeam Technologies LLC, USA
