# sip-server

[![ci](https://github.com/tidewire/sip-server/actions/workflows/ci.yml/badge.svg)](https://github.com/tidewire/sip-server/actions/workflows/ci.yml)

SIP server based on Kamailio with PostgreSQL provisioning, rtpengine media relay, an Asterisk media server for announcements, voicemail and the echo test, and a web admin UI. This repository holds the `docker compose` stack; every image has its own repository and is published to the GitHub Container Registry.

| Service / container | Image | Repository | Description |
|---|---|---|---|
| `kamailio` | `ghcr.io/tidewire/kamailio` | [tidewire/kamailio](https://github.com/tidewire/kamailio) | Kamailio 6.1.6 built from source, configuration in `config/` |
| `rtpengine` | `ghcr.io/tidewire/rtpengine` | [tidewire/rtpengine](https://github.com/tidewire/rtpengine) | rtpengine (sipwise) built from source, relays RTP of trunk calls |
| `postgres` | `ghcr.io/tidewire/postgres` | [tidewire/postgres](https://github.com/tidewire/postgres) | PostgreSQL 18 with the schema in `init/` |
| `admin` | `ghcr.io/tidewire/admin` | [tidewire/admin](https://github.com/tidewire/admin) | web UI for the database and kamailio RPC |
| `media` | `ghcr.io/tidewire/media` | [tidewire/media](https://github.com/tidewire/media) | Asterisk: announcements, voicemail and the `*43` echo test, only reachable by kamailio (SIP on 127.0.0.1:5080) |

Persistent data lives in named docker volumes only: `sip-server_pgdata` (database), `sip-server_voicemail` (voicemail messages and greetings), `sip-server_kamailio-run` (RPC sockets shared by kamailio and admin) and `sip-server_kamailio-tls` (TLS certificate of kamailio, written by admin). Configuration and SQL scripts are baked into the images, there are no bind mounts.

Start order: postgres (healthy) → admin (healthy) → kamailio, which also waits for rtpengine (healthy). Admin is healthy when the database is reachable and the TLS certificate is written.

### Health
Every image has a docker `HEALTHCHECK`, `docker compose ps` shows `healthy` / `unhealthy`:

| Container | Check |
|---|---|
| `rtpengine` | ng `ping` on `127.0.0.1:22222` answered with `pong` |
| `media` | SIP OPTIONS to asterisk on `127.0.0.1:5080` answered with 200 |
| `postgres` | `pg_isready` |
| `kamailio` | SIP OPTIONS on `127.0.0.1:5060` answered with 200 (kamailio.cfg answers them before request logging) |
| `admin` | `GET /healthz`: database reachable, TLS certificate written |

Checks run every 2 s during the first 30 s after start, then every 30 s. Last results: `docker inspect --format '{{json .State.Health}}' kamailio`. Health orders the start (`depends_on: condition: service_healthy`) and shows problems; docker does not restart an unhealthy container.

### TLS certificate
The certificate and private key of kamailio (TLS on port 5061) are stored in the database, setting `tls_certificate` (PKCS#12, base64). Admin creates a self-signed certificate (CN = setting `realm`) when there is none and writes it as PEM into the volume `kamailio-tls`, kamailio reads it on start. To use your own certificate (PEM with certificate, chain and key):

```sh
openssl pkcs12 -export -in certs/kamailio.pem -passout pass: | base64 | tr -d '\n'
```

Paste the output as value of `tls_certificate` in admin (table `settings`), save and restart kamailio. A `compose.override.yml` that mounts `certs/kamailio.pem` into kamailio (earlier versions) is obsolete: remove it after the import.

### Post-quantum readiness
The key exchange of TLS and DTLS can be hybrid (X25519MLKEM768, [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024)): recorded traffic then stays secret even if a quantum computer breaks the classical part later. Two settings in admin (table `settings`) control it:

| Setting | Applies to | A change is used |
|---|---|---|
| `tls_pqc` | SIP over TLS of kamailio (5061), phones and TLS trunks | after a kamailio restart |
| `dtls_pqc` | DTLS-SRTP of rtpengine (trunk calls) and media (voicemail, announcements, `*43`) | by the next call |

Values: `prefer` (default: hybrid when the other side supports it, otherwise classical), `require` (hybrid only: devices without ML-KEM and TLS / DTLS 1.3 cannot register or have no audio) and `off` (classical only).

* **SDES** has no key exchange of its own: the SRTP key is sent in the SIP message and is as safe as every SIP connection on the way. Use it only over TLS; on UDP/TCP 5060 it is readable by anyone on the path. The SIP message log of admin hides the keys.
* **Internal calls** use direct media: DTLS-SRTP is negotiated between the phones, `dtls_pqc` has no effect.
* **Certificates** stay classical (RSA / ECDSA). They matter only during the handshake, so recorded traffic is not at risk.
* Check a connection: `docker compose exec kamailio kamcmd tls.list` (field `group`), DTLS calls in `docker compose logs rtpengine` ("DTLS-SRTP successfully negotiated using ... key exchange ..."), or `openssl s_client -connect <host>:5061` with OpenSSL 3.5 or later.

An existing database needs the two rows once (without them `prefer` is used, but admin has no card to change it):

```sql
INSERT INTO settings (key, format, value) VALUES ('tls_pqc', 'text', 'prefer'), ('dtls_pqc', 'text', 'prefer') ON CONFLICT (key) DO NOTHING;
```

## Requirements
*  docker
*  docker compose v2

## Usage
###### start
`docker compose up -d`

###### update to the latest images
`docker compose pull && docker compose up -d`

###### stop / start
`docker compose stop` / `docker compose start`

###### remove all containers and images (`-v` also deletes the database volume)
`docker compose down --rmi all`

###### pin a version
Set `IMAGE_TAG` in `.env`, e.g. `IMAGE_TAG=sha-1234567`. `IMAGE_REGISTRY` (default `ghcr.io/tidewire`) selects another registry or fork.

###### upgrade PostgreSQL to a new major version
A new major version cannot read the old data volume: dump the database, start on an empty volume, restore. The init scripts create the schema first, so dump with `--clean`, which drops and recreates every object.

```sh
docker compose exec -T postgres pg_dump -U kamailio -d kamailio --clean --if-exists > kamailio.sql
docker compose down
# keep the old data until the upgrade is checked
docker volume create sip-server_pgdata-old
docker run --rm -v sip-server_pgdata:/from -v sip-server_pgdata-old:/to alpine cp -a /from/. /to/
docker volume rm sip-server_pgdata
docker compose pull && docker compose up -d postgres
docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U kamailio -d kamailio < kamailio.sql
docker compose up -d
```

PostgreSQL 18 keeps its data in `/var/lib/postgresql/18/docker`, so the volume is mounted at `/var/lib/postgresql`.

###### build the images locally
Clone the image repositories next to this one:

```sh
for r in sip-server kamailio rtpengine postgres admin media; do git clone https://github.com/tidewire/$r; done
cd sip-server
docker compose -f docker-compose.yml -f compose.build.yml build
docker compose -f docker-compose.yml -f compose.build.yml up -d
```

Apply a change of one image, e.g. `../kamailio/config/kamailio.cfg`: `docker compose -f docker-compose.yml -f compose.build.yml up -d --build kamailio`

Versions can be overridden with build args, e.g. `--build-arg KAMAILIO_VERSION=6.1.6 kamailio` or `--build-arg RTPENGINE_VERSION=mr26.3.1.8 rtpengine`.

## CI
* every image repository builds its image on push and pull requests and runs a smoke test (kamailio config check, `rtpengine --version`, `asterisk -V`, ...). Pushes to `main` publish `ghcr.io/tidewire/<image>` with the tags `latest`, `sha-<commit>` and, for kamailio and rtpengine, the version from the Dockerfile (e.g. `6.1.6`, `mr26.3.1.8`). A git tag `v<version>` publishes `<version>`.
* this repository validates the compose files.

## Environment variables
* `PUBLIC_IP=1.2.3.4` required, LAN address of the host for phones (SIP and SDP of internal legs, rtpengine interface `lan`)
* `EXTERNAL_IP` default=`PUBLIC_IP`, public address written into the SDP towards trunks (rtpengine interface `wan`). Set it when the host is behind NAT and forward UDP 49000-49999 (rtpengine) to the host.
* `DB_PASSWORD` required, password of the PostgreSQL user `kamailio` (keep it URL safe, it is part of `DBURL`)
* `SIP_REALM` default=kamailio, digest realm for user authentication. It is stored as setting `realm` when the database is created.
* `ADMIN_LISTEN` default=0.0.0.0:8080, address of the admin web UI

Copy `.env.example` to `.env` next to `docker-compose.yml` and adjust it.

## Media relay (rtpengine)
Internal calls use direct media between the phones. Trunk calls are relayed by rtpengine (userspace forwarding, RTP ports 49000-49999), controlled by kamailio over the ng protocol on `127.0.0.1:22222`. It has two logical interfaces on `PUBLIC_IP`:
* `lan`: advertises `PUBLIC_IP`, used towards phones and LAN trunks
* `wan`: advertises `EXTERNAL_IP`, used towards trunks on the internet

SRTP on trunk calls: by default the trunk gets plain RTP and rtpengine does SRTP towards the phone, if the phone offers it (outgoing calls; incoming calls use what the trunk offers). Set `trunks.srtp = true` for a trunk that wants SRTP: the offer of the phone is then passed on to it.

Active calls: `docker compose exec kamailio kamcmd rtpengine.show all`

## Users, groups and trunks
Users and trunks live in a PostgreSQL database (service `postgres`). The schema in `init/` of [tidewire/postgres](https://github.com/tidewire/postgres) is loaded when the data volume is created for the first time. Updates for existing databases are in the [postgres](https://github.com/tidewire/postgres) repository (`migrations/`), apply them with e.g.

`docker compose exec -T postgres psql -U kamailio kamailio < ../postgres/migrations/009-media.sql`

Settings (table `settings`) are rows of `key`, `format` (`text`, `number`, `boolean`, `pem`, `base64`, `pkcs12`) and `value`: `realm`, `lan_contact` (contact address of LAN trunk registrations), `max_contacts`, `voicemail_number`, `voicemail_timeout`, `tls_certificate`, `tls_pqc` and `dtls_pqc` (see [Post-quantum readiness](#post-quantum-readiness)). Migration `010-settings-kv.sql` replaces the old one-row table and does not copy its values: pass `-v realm=... -v lan_contact=<PUBLIC_IP>:5060` and set the other settings again afterwards.

* Only users in table `subscribers` can register or place calls (digest authentication, plain text `password`).
* Parallel registrations per user: setting `max_contacts` (default 1), overridden per user by `subscribers.max_contacts` (NULL = global value). Read on every REGISTER, no reload needed.
  * `1`: the last registration wins, older devices of the user are removed and no longer receive calls
  * `N > 1`: up to N devices stay registered and all of them ring in parallel; a new device beyond N replaces the oldest registration
* Device type: a registration whose User-Agent contains `Desk_Phone_IP` is a `Unify` phone, all others are `Generic`. The type is kept per registered device and recorded in `subscribers.device_type` (type of the last registration).
* Registration times (unix time, NULL = never), shown read-only in admin: kamailio writes `subscribers.reg_last` (last successful REGISTER of any device of the user) and `subscribers.reg_expires` (when the last of its registrations expires, NULL after the last unregistration). For trunks with `register = true`, admin copies the state of kamailio's trunk registrations (`uac.reg_dump`, every 10 s) to `trunks.reg_last` and `trunks.reg_expires`; `reg_last` is the time admin saw the new registration, up to 10 s late. A `reg_expires` in the past means: not registered.
  * Call messages sent to a Unify phone (INVITE, 180, 183, 200, re-INVITE, UPDATE, ACK, BYE, ...) get `X-Siemens-Call-Type: ST-secure` when the SDP carries secure media (SDES `a=crypto`, DTLS `a=fingerprint`, ZRTP `a=zrtp-hash`, MIKEY, `RTP/SAVP(F)`), otherwise `ST-insecure`. A refused media line (port 0) does not count. It describes the leg of the phone: trunk calls with SRTP between phone and rtpengine are `ST-secure`, also when the trunk side is plain RTP. An existing `X-Siemens-Call-Type` header is left unchanged.
* Every user has one fixed trunk for outgoing calls (`subscribers.trunk_id`, set with `kam_user_trunk`). There is no fallback: a user without a trunk, or whose trunk is disabled, cannot call out (403, announcement "no trunk").
* Groups are rows of table `groups` (`id`, `name`, `trunk_id`). A user belongs to the groups listed in `subscribers.groups` (array of `groups.id`, unknown ids are rejected, a deleted group is removed from all users). `groups.trunk_id` is the trunk whose incoming calls ring the group, see [Incoming calls](#incoming-calls).
* Dialled numbers are handled in this order:
  1. the voicemail number (setting `voicemail_number`) (default `*86`): own voicemail box, see [Voicemail and announcements](#voicemail-and-announcements)
  2. feature codes starting with `*` or `#`, never sent to a trunk:
     * `*43` echo test (service `media`, extension `echo`): explanation prompt, then your own audio is echoed until `#` or hangup, then a closing prompt
     * all others: announcement "feature not available" (501, see [Error replies and Reason headers](#error-replies-and-reason-headers))
  3. internal numbers: the extension (`username`) or the `number` of a local user. Not registered, not answered, busy or declined: voicemail of the user
  4. everything else leaves through the caller's trunk
* Media: internal calls use direct media between the phones, trunk calls are relayed by rtpengine
* Trunk calls:
  * From = trunk account (`from_user`, falls back to `auth_username`)
  * P-Asserted-Identity = number of the user
  * number normalization: strip `strip` leading digits, then prepend `prefix`
* Trunk types:
  * registration + digest: `register = true` with `auth_username` / `auth_password`
  * digest on INVITE only: `register = false` with `auth_username` / `auth_password`
  * IP based: no credentials, set `from_user` for the caller ID
* Trunk options: `send_pai` (send P-Asserted-Identity, default true), `lan` (trunk is on the LAN: kamailio uses its LAN address `PUBLIC_IP` instead of `EXTERNAL_IP` in Contact, Record-Route, SDP and registration), `srtp` (default false: the trunk always gets plain RTP, see [Media relay](#media-relay-rtpengine))
* Keepalive, see [Keepalive](#keepalive): `keepalive_mode` and `keepalive_interval` per user (all its registered devices) and per trunk

### Keepalive
Kamailio sends keepalives to every registered device of a user and to every enabled trunk (outbound proxy, else the domain). They keep NAT bindings and connections open and find devices and trunks that are gone. `keepalive_mode` (subscribers and trunks) picks the method by transport, every `keepalive_interval` seconds (10 to 3600, default 60):

| `keepalive_mode` | UDP | TCP / TLS |
|---|---|---|
| `auto` (default) | SIP OPTIONS | TCP keepalive (`SO_KEEPALIVE`) of the connection, idle time = interval, then 3 probes 10 s apart |
| `options` | SIP OPTIONS | SIP OPTIONS over the connection |
| `crlf` | SIP OPTIONS | double-CRLF ping ([RFC 5626](https://www.rfc-editor.org/rfc/rfc5626#section-4.4.1)) over the connection |
| `off` | – | – (TCP keepalive switched off on the connection) |

* Any reply received for an OPTIONS counts (also 401, 404, 405 ...), a timeout or a local error (no DNS entry, connection refused) does not. 3 unanswered OPTIONS in a row, or a closed TCP/TLS connection (`tcp`, `crlf`: checked every interval):
  * device: it is unregistered (`subscribers.reg_expires` is updated), calls go to voicemail instead of ringing a dead device
  * trunk: it is marked down (`trunks.keepalive_up = false`, admin shows "unreachable") and outgoing calls get the announcement "unreachable" at once (503, cause 38). Kamailio keeps sending keepalives, the next reply marks it up again. `keepalive_up` is NULL (unknown) after a kamailio start and for trunks without keepalive, `keepalive_changed` is the time of the last change.
* CRLF pings of the devices themselves are answered by kamailio (RFC 5626 pong). The pong to kamailio's own CRLF ping cannot be seen by the script, so `crlf` finds a dead device by its closed connection only.
* Devices: read at every REGISTER, a changed mode or interval applies at the next registration of the device. The source address of the REGISTER is stored as `received`: calls and keepalives go there, over the connection of the registration.
* Trunks: kamailio reads them from view `keepalive_trunks` (htable `katrunk`). Admin reloads it after every trunk save; after changes in SQL run `docker compose exec kamailio kamcmd htable.reload katrunk`.

Open a database shell:

`docker compose exec postgres psql -U kamailio kamailio`

```sql
-- user with SIP username, phone number and password
SELECT kam_add_user('1001', '+4930111111', 'secret');

-- trunk
INSERT INTO trunks (name, domain, proxy, auth_username, auth_password, register, strip, prefix)
VALUES ('provider', 'sip.provider.example', NULL, '4930111111', 'trunk-secret', true, 1, '+49');

-- trunk of the user for outgoing calls
SELECT kam_user_trunk('1001', 'provider');

-- optional: allow 3 parallel registrations for this user (all devices ring)
UPDATE subscribers SET max_contacts = 3 WHERE username = '1001';

-- optional: keepalive with SIP OPTIONS every 30 s on every transport
UPDATE subscribers SET keepalive_mode = 'options', keepalive_interval = 30 WHERE username = '1001';

-- groups of the user (group is created if missing)
SELECT kam_user_to_group('1001', 'office');
-- or set all groups of a user by id
UPDATE subscribers SET groups = '{1,2}' WHERE username = '1001';
```

### Incoming calls
Incoming calls of a trunk ring all registered members of the groups assigned to the trunk (`groups.trunk_id`) in parallel.

* An INVITE without credentials is accepted as trunk call when its source address is in `trunks.inbound_src` (list of networks) and at least one group is assigned to the trunk. Everything else must authenticate as a user.
* If several trunks match, the one whose `auth_username` equals the called user wins (registered trunks call `sip:<auth_username>@kamailio`).
* A group has at most one trunk, a trunk can serve several groups: the members of all of them ring (each user once) for `trunks.ring_timeout` seconds (default 60). Nobody answers or nobody registered: `480 Temporarily Unavailable` to the trunk (Q.850 cause 19 / 20).
* Since the change from `group_trunk` / `trunk.inbound_group_id` to `groups.trunk_id` there is no migration: an existing database has to be recreated.

```sql
-- calls from the trunk are accepted from 192.168.0.1 only
SELECT kam_trunk_inbound('provider', '{192.168.0.1/32}');
-- they ring group 'office' (group is created if missing, NULL as trunk removes the assignment)
SELECT kam_group_trunk('office', 'provider');
SELECT kam_user_to_group('1001', 'office');
SELECT kam_user_to_group('1002', 'office');
-- optional: ring time in seconds
UPDATE trunks SET ring_timeout = 30 WHERE name = 'provider';
```

For trunks on the internet use the provider networks as `inbound_src` (e.g. 1&1: `'{212.227.0.0/16,82.144.32.0/19}'`) and restrict the UDP 5060 port forwarding to them as well.

See `examples/example-data.sql` in [tidewire/postgres](https://github.com/tidewire/postgres) for all trunk types. After changing trunks with `register = true`, reload the registrations:

`docker compose exec kamailio kamcmd uac.reg_reload`

`docker compose exec kamailio kamcmd uac.reg_dump` shows their state.

## Voicemail and announcements
Service `media` (Asterisk 22, [tidewire/media](https://github.com/tidewire/media)) plays announcements, hosts the voicemail boxes and runs the `*43` echo test. Only kamailio talks to it (SIP on `127.0.0.1:5080`), RTP flows directly between the phones and `PUBLIC_IP`:47000-47999. It reads the boxes from the database (views `vm_mailbox`, `ps_endpoints`, `ps_aors`), the messages are stored in the volume `sip-server_voicemail`.

Media: Opus, G.722, A-law, µ-law and G.729 (in this order, Asterisk's order decides), as plain RTP or SRTP. Kamailio checks the phone's SDP and adds `X-Media-Crypto: sdes` (`a=crypto`, also optional SRTP on `RTP/AVP`), `X-Media-Crypto: dtls` (`a=fingerprint` on `UDP/TLS/RTP/SAVP`) or `X-Media-Crypto: dtls-avp` (optional DTLS-SRTP, `a=fingerprint` on `RTP/AVP`, e.g. Unify CP700). With setting `dtls_pqc` = `off` or `require` the DTLS values end in `-classic` or `-pqc`. This header selects the Asterisk endpoint `kamailio-<value>`, and Asterisk generates a self-signed DTLS certificate itself. ICE/WebRTC is not supported. The prompts are included as G.722, A-law, µ-law, G.729 and sln16 (16 kHz linear) files, so only Opus calls are transcoded: they are encoded from sln16 because there are no official Opus prompts. G.729 is pass-through only (no G.729 codec is built): announcements work, but voicemail needs one of the other codecs.

Voicemail: every user in `subscribers` has a box (context `default`, mailbox = `username`).
* Internal calls go to the callee's voicemail when the callee is not registered (immediately), does not answer within setting `voicemail_timeout` seconds (default 20), or replies busy / declined (486, 600, 603: busy greeting). Read on every call, no reload needed.
* Dialling setting `voicemail_number` (default `*86`, can also be a plain number like `8000`) opens the caller's own box. It asks for the PIN `subscribers.vm_pin` (default `0000`); a PIN changed in the voicemail menu is written back to `subscribers.vm_pin`.
* Messages shorter than 2 seconds are discarded (`minsecs` in `config/voicemail.conf` of media), e.g. when the caller hangs up at the beep.
* Message waiting indication: asterisk sends `NOTIFY message-summary` for `sip:<user>@127.0.0.1`, kamailio forwards it to all registered devices of the user (unsolicited MWI). Phones that `SUBSCRIBE` to `message-summary` (to their own AoR or the voicemail number) get a subscription for their own box. Unsolicited MWI for users added while `media` is running starts after `docker compose exec media asterisk -rx "module reload res_pjsip_mwi.so"` (or a restart of `media`).
* Incoming trunk calls do not go to voicemail (a trunk rings a group, see [Incoming calls](#incoming-calls)).

```sql
-- voicemail number and ring time before voicemail
UPDATE settings SET value = '8000' WHERE key = 'voicemail_number';
UPDATE settings SET value = '25' WHERE key = 'voicemail_timeout';
-- PIN of a user
UPDATE subscribers SET vm_pin = '4711' WHERE username = '1001';
```

Announcements are played in early media (183), so the call is never answered. They use the English prompts of `asterisk-sounds-en`, and the error reply that follows is set by kamailio. See [Error replies and Reason headers](#error-replies-and-reason-headers).

Voicemail boxes: `docker compose exec media asterisk -rx "voicemail show users for default"`

## Error replies and Reason headers
Kamailio decides why a call fails, so it also sets the SIP error reply and the `Reason: Q.850;cause=<n>;text="<text>"` header ([RFC 3326](https://www.rfc-editor.org/rfc/rfc3326)). Causes follow the Q.850 → SIP mapping of [RFC 3398](https://www.rfc-editor.org/rfc/rfc3398).

* Only replies to INVITE get a Reason header. Replies to REGISTER, SUBSCRIBE, NOTIFY etc. carry only the code.
* Announcements: Asterisk plays the prompt and ends with an error. Kamailio drops that reply, including Asterisk's own Reason, and sends its own code and Reason instead.
* Busy, declined or unanswered trunk calls are passed to the phone with the provider's reply. Kamailio adds a Reason header only if the provider did not send one.

| Case | Announcement (prompt) | Reply to the phone | Reason |
|---|---|---|---|
| unknown / not implemented feature code (`*xx`, `#xx`) | `ann-feature` (`feature-not-avail-line`) | 501 Not Implemented | `Q.850;cause=69;text="Feature not available"` |
| no trunk assigned to the caller (number cannot be dialled) | `ann-notrunk` (`cannot-complete-as-dialed`) | 403 Forbidden | `Q.850;cause=57;text="No trunk available"` |
| trunk replies 404 or 604 (number unknown) | `ann-unknown` (`ss-noservice`) | 404 Not Found | `Q.850;cause=1;text="Unallocated number"` |
| trunk replies 484 (number incomplete) | `ann-incomplete` (`cannot-complete-as-dialed`) | 484 Address Incomplete | `Q.850;cause=28;text="Invalid number format"` |
| trunk replies 5xx (provider error) | `ann-failed` (`cannot-complete-temp-error`) | 503 Service Unavailable | `Q.850;cause=34;text="No circuit available"` |
| trunk does not reply at all (not reachable) | `ann-unreachable` (`cannot-complete-network-error`) | 503 Service Unavailable | `Q.850;cause=38;text="Network out of order"` |
| trunk marked down by the [keepalive](#keepalive) (not tried) | `ann-unreachable` (`cannot-complete-network-error`) | 503 Service Unavailable | `Q.850;cause=38;text="Network out of order"` |
| trunk replies 486 / 600 (busy) | – | unchanged | provider's, else `Q.850;cause=17;text="User busy"` |
| trunk replies 603 (declined) | – | unchanged | provider's, else `Q.850;cause=21;text="Call rejected"` |
| trunk replies 480 / 408 (not answered) | – | unchanged | provider's, else `Q.850;cause=19;text="No answer from user"` |
| internal user not registered (INVITE: voicemail instead) | – | 480 Temporarily Unavailable | `Q.850;cause=20;text="Subscriber absent"` |
| internal user's device does not support the method | – | 405 Method Not Allowed | `Q.850;cause=79;text="Service not implemented"` |
| incoming trunk call, no group member registered | – | 480 Temporarily Unavailable (to the trunk) | `Q.850;cause=20;text="Subscriber absent"` |
| incoming trunk call, nobody answers | – | 480 Temporarily Unavailable (to the trunk) | `Q.850;cause=19;text="No answer from user"` |
| no user part in the request URI | – | 484 Address Incomplete | `Q.850;cause=28;text="Invalid number format"` |
| wrong password / unknown user | – | 403 Forbidden | `Q.850;cause=21;text="Call rejected"` |
| Max-Forwards exceeded (routing loop) | – | 483 Too Many Hops | `Q.850;cause=25;text="Exchange routing error"` |

Not changed: a cancelled call (487), replies within a dialog, and calls answered by voicemail or the echo test (they end with BYE).

Where to change it:
* `config/kamailio.cfg` of [tidewire/kamailio](https://github.com/tidewire/kamailio): a failure sets `$var(code)`, `$var(phrase)`, `$var(cause)` and `$var(ctext)`, then calls `route(FAIL)`. That route adds the Reason header and sends the reply. Announcements call `route(ANNOUNCE)` first, which keeps those values for `failure_route[MANAGE_FAILURE]`. The Reason headers added to trunk replies are in `onreply_route[MANAGE_REPLY]`.
* `config/extensions.conf` of [tidewire/media](https://github.com/tidewire/media): prompt of each `ann-<name>` extension. Its `CAUSE` only matches the table, because kamailio replaces the reply.

## Admin web UI
Service `admin` (Go, [tidewire/admin](https://github.com/tidewire/admin)) serves a web UI on `http://<host>:8080` (`ADMIN_LISTEN`):
* **Logging**: live log of every SIP message kamailio sends or receives (siptrace mirrors them as HEPv3 to admin on `127.0.0.1:9060`, `SIPLOG_HEP`), the last 10 minutes kept in memory; a click shows the whole message
* cards for subscribers, trunks, groups and settings with an overlay to add, edit and delete a row; registration times are shown read-only
* in expert mode a spreadsheet-like editor for all tables of the database: edit cells in place, add/delete rows, booleans as checkbox, foreign keys as dropdown. Changes are highlighted and written in one transaction on **Save** (Ctrl+S), a failing constraint writes nothing.
* **Reload registrations** (`uac.reg_reload`), **Restart kamailio** and an RPC console (e.g. `uac.reg_dump`, `ul.dump`)

It talks to kamailio through the jsonrpcs socket in the shared volume `kamailio-run`. Restart terminates kamailio via RPC (`core.kill`), the restart policy of the container starts it again. Optionally mount `/var/run/docker.sock` into `admin` (see `docker-compose.yml`) to restart through the docker API and show the container state; this gives the admin container root access to the host.

**There is no authentication.** Only expose it in a trusted network, e.g. `ADMIN_LISTEN=192.168.21.12:8080` or `127.0.0.1:8080`.
