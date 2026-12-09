# Changelog

## 0.1.13

The programs of the kit offer the hybrid post-quantum key exchange `X25519MLKEM768` first in their own TLS, and agree on X25519 with a peer of an older version.
`versions.conf` names their signed releases: vrelay 0.1.2 (`VRELAY_VERSION`, and `rookbeam/vrelay` 0.1.2 in the compose files of the relay), vcall 0.1.6 (`VCALL_VERSION`), vpush 0.8.2 (`VPUSH_VERSION`) and VLink 0.4.3 (`VLINK_VERSION`).
nginx is left to choose the key exchange itself: the OpenSSL 3.5 of Debian 13 already agrees on `X25519MLKEM768` with a client that offers it.
Nothing the kit does changed.

## 0.1.12

Pictures are kept 90 days: the media server keeps a file uploaded as `image/jpeg` (avatars, pictures of groups, covers of channels) 90 days since its last download, every other file 14 days as before.
The rule of the pictures stands before the catch-all under `storage:` of `/opt/blossom/etc/config.yml`; a server run by Veydan Cloud gets it from `rules.yml` with the rules of the plans, which may now keep the files of an account shorter than the free 14 days too, by rules of their own type (`application/x-veydan-brief`) that govern only the files the app of such an account uploads as that.
nginx refuses an upload to the media site that says `image/jpeg` and is larger than 2 MiB (413), or states no `Content-Length` (411), so no other file is kept as long as a picture.
A server installed before keeps its `config.yml`: a rerun puts the new one beside it as `config.yml.new`, to merge by hand; on a server run by Veydan Cloud the agent puts the rules into it without a rerun, and the first rerun there still leaves one `config.yml.new`, which differs from `config.yml` only in its comments: delete it.
Install this version on every media server before Veydan Cloud 0.4.0 sends the rule of the pictures, so that the guard of nginx is in place when it arrives.

## 0.1.11

The documents of the kit say how to install and run it, and no more: the README is shorter, and the comments of the scripts and templates no longer cite design papers or the runs of tests.
The compose files of the relay name `rookbeam/vrelay` 0.1.1 and `VRELAY_VERSION` of `versions.conf` its signed release, the version that counts the backdating of gift wraps in the term of keeping and refuses an event already past its term.
vrelay is the engine of the relay unless `server.conf` says `RELAY_ENGINE=strfry`: the default was strfry. A server that runs strfry says so in its `server.conf` since the switch of engines was added, so nothing changes there; a new server gets vrelay. `VGUARD_VERSION` is empty: no server of ours runs strfry since vrelay, which carries the read policy itself, and the kit no longer needs a release of Veydan-Guard to be published. A server still on strfry keeps the vguard it has, or names a release there.
Nothing the kit does changed.

The licence: the kit is free and open-source software under the GNU Affero General Public License, version 3 (`AGPL-3.0-only`), like every part of Veydan since this version. `LICENSE` is the text, `NOTICE.md` holds the copyright, the additional terms (the name and the logos stay with Veydan Project) and the commercial licence. The versions before this one stay under the PolyForm Perimeter License 1.0.1.

## 0.1.10

The relay has a second engine, vrelay (Veydan-Relay), chosen by `RELAY_ENGINE=strfry|vrelay` in `server.conf`; `strfry` stays the default.
With `vrelay`, `vrelay serve` and `vrelay write` run as units of the machine (`/opt/vrelay`), with Apache Cassandra and NATS with JetStream beside them in docker compose.
Docker comes from Debian 13's own packages; the images are pinned by version and digest (`CASSANDRA_IMAGE_TAG`, `NATS_IMAGE_TAG` of `versions.conf`).
vrelay needs 8 GB of memory (the installer stops below); every program of the relay gets a memory limit counted from the machine and the other components of the server, and `RELAY_CASSANDRA_HEAP_MB` sets the heap of Cassandra.
The binary comes from `bin/vrelay` of the kit, or from the release of Veydan-Relay named by `VRELAY_VERSION` (0.1.0), checked by its signature.
nginx stays in front of either engine.
`veydan-server relay-engine strfry|vrelay` sets the engine: a rerun puts the new one up beside the old one, moves nginx to it once it answers, then stops the old one, whose files and data stay for the way back.
A fresh server of vrelay has nothing of strfry or vguard.
`veydan-server relay-import` pours the history of strfry into vrelay, on its own, never in a run; `veydan-server relay-cleanup [--yes]` removes strfry and vguard for good on a server of vrelay.
vrelay keeps the members and invites of a team or channel server itself, in vguard's formats: a server switched from strfry keeps the invites vguard made.
The store and the queue of vrelay are reachable from this machine alone and by the programs that need them; each program runs as a user of its own, and the passwords are made at the install and never printed.
Servers of vrelay in several regions can share one store (`RELAY_MESH_WG` and the settings beside it in `server.conf.example`), everything between them over WireGuard.

The limits of the relay come from `server.conf`: `RELAY_IP_MAX_CONNECTIONS` (20), `RELAY_IP_CONNECTS_PER_SEC` (10), `RELAY_IP_CONNECT_BURST` (20), and with vrelay `RELAY_MAX_CONNECTIONS` (empty: counted from the memory of the machine).
nginx has 32 768 connections a worker (it had Debian's 768), `NGINX_WORKER_CONNECTIONS` to change it.

`veydan-server audit` lists every socket that listens on an address other than loopback and fails on one no component of the server opens (`AUDIT_ALLOW` of `server.conf` for a program of your own), and on a secret open to others.
Every run of the installer ends with it, and fails on a finding after everything is in place.
The README has a table of what is open to the internet.

Push to iPhones: `APNS_APPS="<app id> ..."` in `server.conf`, with `APNS_KEY_ID` and `APNS_TEAM_ID` of the Apple developer account and `apns-<app id>.p8` beside the installer (or any `.p8`, when `APNS_APPS` names one app).
Without the two ids the installer warns and serves no iOS app.
VPush delivers through APNs from Veydan-Push 0.7.0 and rings an iPhone for a call from 0.8.0 (`VPUSH_VERSION=0.8.0`).

nginx and njs come from nginx.org, not from Debian: nginx before 1.30.7 has a vulnerability, and Debian 13 ships 1.26.3.
The installer adds nginx.org's repository (its signing key checked by its fingerprint) and installs the newest `nginx` it offers with the `nginx-module-njs` built for it; it stops, changing nothing, when that nginx is older than 1.30.7.
A server with Debian's nginx is switched over: the sites and certificates stay, and `/etc/nginx/nginx.conf` is the kit's, in Debian's layout (the one there before is kept once as `nginx.conf.before-veydan`).
nginx takes a new config only once `nginx -t` passes; when it refuses, the files are put back and the running nginx keeps the config it had.

The relay sites of nginx log no line that carries the key of a request.

## 0.1.9

A server with a relay has an access mode, `ACCESS_MODE`: `open` (anyone who has the card uses it, as before), `team` (the owner and the people invited) or `channel` (anyone reads without the key, members write).
The first run of a server of one relay asks it, with `team`, and asks the owner's nostr key (`ADMIN_PUBKEY`), who is always a member; a server of a network of several relays, one that joins a network, and a server installed before the setting stay `open`.
Membership lives in the vguard of the relay (`[access]` of `vguard.toml`: the members in `/opt/vguard/data/members.txt`, the invites in `data/invites.json`, their secret in `/opt/vguard/etc/access.key`, made once and kept); an `open` server writes no `[access]` at all.
vguard writes the two lists itself, so on a team or channel server `/opt/vguard/data` is `0770 root:vguard` (`0750` otherwise), its unit may write there (`ReadWritePaths`), and `systemctl reload vguard` makes it read them again (`veydan-server` does it after every change).
Team and channel need a vguard that takes `[access]`, 0.7.0 or later: the kit stops, naming `VGUARD_VERSION`, when the vguard at hand refuses it, so a team server never comes up open.
vguard comes from its own release, Veydan-Guard (`VGUARD_VERSION=0.7.0`, `vguard-linux-<arch>` signed as `vguard`); releases 0.4.0–0.5.1 rode with Veydan-Push.
The programs of the releases: VCall 0.1.4, VPush 0.6.0 (without vguard), vguard 0.7.0, VLink 0.4.0 for a bridge — all built on Veydan Common.
The first run of a team server makes the first invite (one person, 7 days) and prints the card that carries it.

The relay site serves the API of vguard under `/.well-known/veydan-access/` without a key (join by an invite, the members, the invites).
A channel server's relay answers without the app key, since a link to a channel carries none; vguard lets anyone read and members write.
On a team or channel server with `MEDIA_UPLOAD_KEY=required`, the app key alone no longer uploads: nginx asks vguard whether the signer of the upload is a member (`auth_request`); the peer key and an upload key pass as before, and a download by the hash stays open.
`GET /.well-known/veydan-media` says `"access":"team"` or `"channel"`.

`veydan-server mode open|team|channel` changes the mode (then `veydan-server rerun`); `veydan-server invite [--uses N] [--days D] [--label L]` prints the card with the invite, `invite list` and `invite revoke <id>` show and end them; `veydan-server members list|add|remove <npub|hex>` keeps the list; `veydan-server card --invite <code>` puts a code on the card.
The card of a team or channel server says so (`&a=team`, `&a=channel`) and carries an invite as `&inv=<code>`; the card of an open server is as it was.

## 0.1.8

Upload keys for the media of a private server (`MEDIA_UPLOAD_KEY=required`): the owner's app gives the staff of a channel a key of their own, `vu1.…`, made with the app key, that lets one person upload (`PUT`/`HEAD /upload`) and delete (`DELETE /<sha256>`) on this host and nothing else, for at most 31 days; the upload must be signed by that person's nostr key, and the key never opens the relay.
The owner's app ends the keys of a person with `POST /.well-known/veydan-media/revoke` (the app key only); on the server, `veydan-server upload-key <label> <pubkey> [days]` makes one, `veydan-server upload-key revoke <label> <pubkey>` ends them and `veydan-server upload-key list` shows the revoked.
`GET /.well-known/veydan-media` tells the app what an upload needs: `{"v":1,"upload":"key","scoped":1}` or `{"v":1,"upload":"open"}`.
The check runs in nginx (`templates/njs/upload.js`); the revocations live in `/opt/veydan/media-keys`.

The relay may use at most 60 % of the memory of the machine (`MemoryMax` of `strfry.service`): a client that asked for more than it read made strfry hold gigabytes for it, and the kernel then killed processes of the whole server; now only the relay is restarted.

The programs of the releases: VCall 0.1.3, VPush and vguard 0.5.1 (tokio 1.54.1, RUSTSEC-2026-0386), VLink 0.3.5 for a bridge (it was still 0.3.2); in their images the agent of the project's monitoring is on unless `VEYDAN_AGENT=off`.

## 0.1.7

A server with media that is still `open` says so at every run of the installer and on `veydan-server card`; `veydan-server media-key required|open` changes the setting (then `veydan-server rerun`), and the check now refuses everything but a download, the list, the index and the CORS preflight, whatever the case of the path.

The card of a server with `vpush` carries its push server as `pu=https://<VPUSH_HOST>`, so an app that adds the server can register for pushes through the gateway.

`PUSH_GATEWAY=veydan` now does what it says: VPush of the server wakes the phones of the official Veydan apps (`VEYDAN_PUSH_APPS` of `versions.conf`) through the push of the Veydan network, the gateway (`VEYDAN_PUSH_GATEWAY`, the push server the app's manifest names for the region default), with no Firebase key.
The phone registers with a ticket the gateway gave it and a key of its own for pushes; every push is sealed to that key with the key of the server (`/opt/vpush/data/gateway.key`, made by vpush at its first start), and the gateway sees the ticket, the size and the time.
Apps with Firebase keys of their own are pushed to directly, as before, and both ways can be used at once; with `off` nothing changed.
`veydan` chosen at the first run brings `vpush` along when it is not among the components (the summary says so), and the card says how phones are woken: through the push of the Veydan network, or, with `off`, the sentence of before.
`veydan-server push` says that the setting reaches vpush at the next run of the kit (`veydan-server rerun`).
It needs Veydan-Push 0.5.0 (`VPUSH_VERSION`): the kit stops with a message when `PUSH_GATEWAY=veydan` meets an older one, and a run, `veydan-server push veydan` or `veydan-server card` of a server set to the gateway without `vpush` says `veydan-server add vpush`.
With this, a team can use the server as a private server in the Veydan apps: the app adds it from its card, keeps separate chats and groups on it, and wakes phones through the gateway; "A private server for a team" in the README walks it through.

## 0.1.6

The push server of a network comes from the release of Veydan-Push 0.4.0 too (`VPUSH_VERSION`), so `vpush` can be chosen at the install.

A server with a relay has a new setting, `PUSH_GATEWAY` (`veydan` or `off`): the installer asks whether to wake phones through the push of the Veydan network, and `veydan-server push veydan|off` changes it later.
For now it is only stored and shown on the card of the server.

The media server takes an upload only with the key of the server (`?key=` or `X-API-Key`, the app key or the peer key), as the relay does; before, anyone with a nostr key could upload.
Downloads and the list stay open. The app takes the key from the card of the server.
The check is a setting, `MEDIA_UPLOAD_KEY`: `required` for a new install, `open` for a server installed before the setting existed (it keeps its old behaviour until you set it).

`veydan-server card` prints the link that adds this server to the app (`--contact <npub>`: a link to a contact that carries the server along); the installer prints it at the end of a run.
The card names this server's own relay and media server, not the first relay of the network it belongs to.

`veydan-server rerun` no longer breaks the kit: run through its own link, it made the link point to itself, and then `show`, `add`, `join-token` and `rerun` all failed.

A relay is never put up without its read policy: vguard comes from the release of Veydan-Push 0.4.0 (`VGUARD_VERSION` in `versions.conf`), checked by its signature, unless the kit brings its own.
When there is no vguard to install, the installer stops before it changes anything and says so; it no longer puts up a relay that gives every gift wrap and group event to anyone with the app key.
A bridge, a call node and a volunteer's server have no relay and are not affected.

## 0.1.5

The node of calls is VCall 0.1.1: it names the registry of the Veydan network by its own address; nothing of the node or of its protocol changed.

## 0.1.4

The installer checks the signature of the Veydan Project on what it downloads: the kit (`<kit>.sig` beside its archive) and every program taken from a release (`<file>.sig`), against the release key it carries; a file without a signature or with a wrong one is not installed.
The bridge is VLink 0.3.2: it closes a client that holds a slot without a stream, and turns away a hub the root revoked.

A HEAD request for a blob this media server does not hold now reaches the bucket of the network signed as a HEAD: a missing blob answers 404 and a present one 200 with its length (it was 403 for both, since the signature was made for a GET).
The media server takes its retention rules from `/opt/blossom/etc/rules.yml` when the file is there (a server run by Veydan Cloud: the agent lays it by the plans, so the files of paid accounts are kept longer); without it, every file is kept 14 days since its last download, as before.
A server updated with this kit puts `config.yml.new` beside its `config.yml` once, since the template changed: only comments, and the rules come in the same place.

The relay keeps gift wraps (kind 1059) and group events (kind 9) for `RELAY_RETENTION_DAYS` (90 by default; 0 keeps for ever); a timer `strfry-retention.timer` runs `strfry delete` once a day.
Other kinds stay, as before. A server updated with this kit starts deleting at its next night; set `RELAY_RETENTION_DAYS=0` first to keep everything.

The relays of a network talk to each other through a local upstream of nginx that checks the certificate of the peer and holds the peer key.
The key is no longer in the address strfry connects to, nor in its journal; after updating every relay, change `MESH_PEER_KEY`.
The relay has a read policy: vguard, between nginx and strfry, gives gift wraps only to the key that signed in and events of groups only by their group, and refuses a request with no filter worth the name.
The other relays of the network and push servers come with the peer key and read everything, as before.
vguard comes as a binary of the kit or from the release named in `versions.conf`; without it the relay is put up as before, with a warning.
vguard also reads the groups the owner of a Veydan Cloud network closed on its relays (`/opt/vguard/data/denied-groups.txt`, laid by the agent): it answers no question for their events and takes no event of them.
A vguard that does not know the file yet is left without the line, with a warning, and closes no group.

## 0.1.3

`--volunteer`: a bridge and a call node for the Veydan network on one server, by one command, without a domain.
The call node of a volunteer reports to the registry of the network by itself, as a bridge does.
`--call`: the call node alone, the same way.
The same command, run again, updates a program that came from a release: it stayed as first installed before.

## 0.1.2

The bridge is VLink 0.3.0: it reports straight to the registry of its network and carries no built-in address of another bridge.
A network may hold a new bridge until its owner approves it; the card of an open bridge says so.

## 0.1.1

The first release of the kit with its archive: one installer that asks what it needs and puts up a relay, a media server, a push server, a node of calls or a bridge on Debian 13.
A server joins a network by a key printed on any server of it.
A bridge alone goes up by one command, without a domain or a certificate.
Every media server keeps its own index and serves every file of the network from the shared bucket.

## 0.1.0

The sources of the kit; its archive was not attached to this release, so the installer of this version cannot download it. Use 0.1.1.
