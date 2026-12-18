# XLX_dashboard_bot

Dashboard for an XLX reflector using a Telegram bot.

A small daemon that reads the live JSON feed of [xlxd](https://github.com/LX3JL/xlxd) 2.7.2+
and posts the reflector activity to a Telegram chat:

- **Live panel**: one message, edited in place, with the reflector state, who is on air
  (with name and location), the nodes connected to each module (with their protocol), the
  last heard stations and a "Recent activity" log of the latest transmissions and link changes.
- **One message per transmission**: callsign, duration, the node or link it came
  through, the reflector module and the protocol.
- **Link changes**: connections, disconnections, module changes and DPlus nodes whose
  module becomes known.
- **Operator names**: names and locations from a RadioID-based database
  (see [Operator names](#operator-names)).
- **QRZ.com links**: every callsign links to the operator's QRZ.com page.
- **Ignore list**: automatic nodes that connect and disconnect all the time (pingers) can be
  silenced (`XLX_IGNORE_CALLSIGNS`).

The transmission and link messages can be sent to another chat, or to another topic of a
forum group, so the panel is not pushed out of sight
(see [Keeping the panel on screen](#keeping-the-panel-on-screen)).

Only the Python standard library is used.

## How it works

xlxd 2.7.2 introduced an opt-in UDP JSON monitor feed (port 10001, API key,
see [LX3JL/xlxd#281](https://github.com/LX3JL/xlxd/pull/281)). The bot combines two sources:

| Source | Used for |
| --- | --- |
| UDP JSON feed | Real-time events (`onair` / `offair`), node list, last heard list |
| XML status file (`/var/log/xlxd.xml`) | Reflector module of each transmission (including stations coming through a link), protocol of each node |

The feed does not say on which module a station is talking, and the node list does not
carry the protocol. The XML file has both, but xlxd rewrites it only every ~10 s, so the
bot posts each event after the next XML rewrite (12 s at most).

Details worth knowing:

- The feed is silent on link changes: every change re-sends the whole `nodes` list.
  The bot compares each list with the previous one. A disconnection is held for 3 s so a
  module change done as "disconnect + connect" is reported as a single move.
- DPlus (REF) clients do not declare a module when they connect. They are listed under
  "Module not defined" until their first transmission.
- `xlxd.xml` is not well-formed XML (several root elements, tag names with spaces), so it
  is parsed with regular expressions. IP addresses in it are never read into memory
  or published.
- The first `hello` is followed by a `ping` every 30 s, and a new `hello` every 120 s to
  recover from an xlxd restart.

## Requirements

- xlxd 2.7.2 or newer with the JSON feed enabled
- Python 3.8+ (the `sqlite3` module of the standard library is used for the operator names)
- Optional, only to build and refresh the operator database: `php-cli` with the SQLite
  extension, `wget` and `pv`
- A Telegram bot token ([@BotFather](https://t.me/BotFather)) and the id of the chat,
  group or channel where it will post

## Setup

### 1. Enable the feed in xlxd

Edit the `xlxd.ini` that the service really uses (check `ExecStart` in
`systemctl cat xlxd`):

```ini
[JSON]
ENABLE=1
BIND_IP=127.0.0.1
APIKEY=<32 to 256 printable characters, no spaces>
```

Generate a key with `openssl rand -hex 32` and restart xlxd. With the default `BIND_IP`
the feed is only reachable from the same machine. The key and the feed are sent as plain
text, so do not expose them on an untrusted network.

### 2. Install the bot

Clone the repository straight into `/opt` (needs `git`):

```bash
cd /opt
git clone https://github.com/PP5PK/XLX_dashboard_bot.git xlx_dashboard_bot
cp /opt/xlx_dashboard_bot/xlx_dashboard_bot.env.example /etc/xlx_dashboard_bot.env
chmod 600 /etc/xlx_dashboard_bot.env
# edit /etc/xlx_dashboard_bot.env: XLX_JSON_KEY, TG_TOKEN, TG_CHAT_ID
```

The service runs `/opt/xlx_dashboard_bot/xlx_dashboard_bot.py` from the clone, so updating is a `git pull`
(see [Updating](#updating)). The configuration lives in `/etc/xlx_dashboard_bot.env`, outside the
clone, so a pull never touches it.

### 3. Try it without Telegram

```bash
bash -c 'set -a; . /etc/xlx_dashboard_bot.env; set +a; python3 /opt/xlx_dashboard_bot/xlx_dashboard_bot.py --dry-run'
```

It prints the panel and the events to the console instead of sending them.

### 4. Run it as a service

```bash
cp /opt/xlx_dashboard_bot/xlx_dashboard_bot.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now xlx_dashboard_bot
journalctl -u xlx_dashboard_bot -f
```

## Updating

```bash
cd /opt/xlx_dashboard_bot
git pull
systemctl restart xlx_dashboard_bot
```

If `xlx_dashboard_bot.service` changed in the update, copy it again and reload systemd before the
restart:

```bash
cp /opt/xlx_dashboard_bot/xlx_dashboard_bot.service /etc/systemd/system/
systemctl daemon-reload
```

New settings are documented in `xlx_dashboard_bot.env.example`; add the ones you want to
`/etc/xlx_dashboard_bot.env`.

The operator database files in `/var/lib/xlx_dashboard_bot` are copies and a `git pull` does not
touch them. When an update changes `users_db/create_user_db.php`, copy it again and rebuild the
database (see [Operator names](#operator-names)):

```bash
sudo cp /opt/xlx_dashboard_bot/users_db/create_user_db.php /var/lib/xlx_dashboard_bot/
sudo php /var/lib/xlx_dashboard_bot/create_user_db.php
```

## Configuration

All settings are environment variables (see `xlx_dashboard_bot.env.example`).

| Variable | Default | Description |
| --- | --- | --- |
| `XLX_JSON_KEY` | | **Required.** Same value as `APIKEY` in `xlxd.ini` |
| `TG_TOKEN` | | **Required.** Bot token |
| `TG_CHAT_ID` | | **Required.** Chat, group or channel id where the panel is posted |
| `TG_EVENTS_CHAT_ID` | `TG_CHAT_ID` | Chat for the transmission and link messages |
| `TG_PANEL_THREAD_ID` | | Topic of a forum group for the panel (empty or `1` for the General topic) |
| `TG_EVENTS_THREAD_ID` | | Topic of a forum group for the events |
| `XLX_ACTIVITY_LINES` | `5` | Lines of the "Recent activity" block (`0` hides it) |
| `XLX_USERS_DB` | `/var/lib/xlx_dashboard_bot/users.db` | SQLite file with operator names (see [Operator names](#operator-names)); empty disables them. Reloaded automatically when the file is rebuilt |
| `XLX_IGNORE_CALLSIGNS` | | Callsigns whose transmissions and link changes are not reported (comma or space separated, `*` and `?` wildcards), e.g. `W0CHP` for an automatic pinger. They still appear in the panel's station list while connected |
| `XLX_QRZ_LINKS` | `1` | Turn callsigns into links to their [QRZ.com](https://www.qrz.com) page; `0` for plain text |
| `XLX_JSON_HOST` | `127.0.0.1` | Address of the JSON feed |
| `XLX_JSON_PORT` | `10001` | Port of the JSON feed |
| `XLX_XML_PATH` | `/var/log/xlxd.xml` | XML status file written by xlxd |
| `XLX_BOT_STATE` | `/var/lib/xlx_dashboard_bot/state.json` | Stores the id of the panel message |
| `XLX_MIN_TX_SECONDS` | `1` | Ignore transmissions shorter than this |
| `XLX_PANEL_INTERVAL` | `5` | Minimum seconds between edits of the panel |
| `XLX_RESYNC_SECONDS` | `120` | Interval of the full re-subscribe (`hello`) |
| `XLX_PING_SECONDS` | `30` | Keepalive interval |
| `XLX_XML_WAIT_SECONDS` | `12` | Max wait for an XML rewrite before posting an event |
| `XLX_NOTIFY_TX` | `1` | One message per finished transmission |
| `XLX_NOTIFY_LINKS` | `1` | Messages for link changes |
| `XLX_TG_SILENT` | `1` | Send messages without notification sound |

## Keeping the panel on screen

Telegram never moves a message, so every event posted below the panel pushes it further
up. There are two ways to avoid that. The panel also has its own "Recent activity" block,
so it stays useful even when the event messages are somewhere else.

**Two chats.** Create a second group or channel, add the bot and set `TG_EVENTS_CHAT_ID`
to its id. The panel stays alone in the first one.

**Two topics in one group.** Topics only exist in groups (not in channels):

1. In the group, open the group info, tap Edit and turn on **Topics**.
2. Create two topics, for example "Panel" and "Activity". Make the bot an admin of the group.
3. Get the id of each topic: long-press the topic itself, choose *Copy Link* and look at the
   link, `https://t.me/c/1234567890/5`. The last number is the topic id. If you copy the link of
   a message inside the topic instead, it has three numbers (`.../1234567890/5/17`) and the
   topic id is the middle one. The *General* topic is `1`.
4. Set the same `TG_CHAT_ID` for both, `TG_PANEL_THREAD_ID` and `TG_EVENTS_THREAD_ID` to
   the two topic ids, and restart the service. For the General topic leave the id empty or
   use `1`: the bot then leaves the topic out of the request, as Telegram requires.

The chat id of a supergroup is `-100` followed by the number in the link
(`1234567890` becomes `-1001234567890`). The panel message that was already posted before the
change is not moved or deleted: the bot creates a new one in the new place, and you can delete
the old one by hand.

## Operator names

The bot can show who is behind each callsign. The names come from `users_db/`, which was
imported from [APRS_NET](https://github.com/PP5PK/APRS_NET/tree/main/certs):

| File | Purpose |
| --- | --- |
| `users_base.csv` | Callsign list (RadioID format: `RADIO_ID,CALLSIGN,FIRST_NAME,LAST_NAME,CITY,STATE,COUNTRY`). Rows without a `RADIO_ID` are manual entries such as repeaters |
| `create_user_db.php` | Builds the SQLite file `users.db` from the CSV |
| `update_db.sh` | Merges the latest RadioID list into the CSV and rebuilds `users.db` |
| `user_manager.sh` | Interactive manager for the CSV |

The scripts differ from the APRS_NET originals in the folder they work in: `/var/lib/xlx_dashboard_bot`
(the default of `XLX_USERS_DB` is `/var/lib/xlx_dashboard_bot/users.db`). `create_user_db.php` also adds a
`country` column to `users.db`, and its folder can be overridden with `USERS_DB_DIR`.

Setup on the server:

```bash
sudo mkdir -p /var/lib/xlx_dashboard_bot
sudo cp /opt/xlx_dashboard_bot/users_db/* /var/lib/xlx_dashboard_bot/
sudo php /var/lib/xlx_dashboard_bot/create_user_db.php      # builds /var/lib/xlx_dashboard_bot/users.db
sudo /var/lib/xlx_dashboard_bot/update_db.sh                # later: refresh from RadioID (needs wget and pv)
```

Names are added like this:

- **Panel, on air**: `PP5PK, Daniel, Mafra, SC - Brazil, on air · via PP5PK C → module D`.
  When the gateway is another callsign, its name follows it: `via PP5MFA B, Repetidora Mafra`.
- **Panel, stations per module**: the name comes before the callsign and entries are separated by `|`,
  `Tiago, M0SVU B (DCS) | Adriano, PP5AU B (DCS)`.
- **Recent activity and the events topic**: the name follows the callsign,
  `🎙 PP5AU, Adriano · 5 s via PP5AU B → module D`. The gateway's name is only
  shown when it is not the speaker's own station. Link events show the node's name too.
- **Last heard** shows no names.

Callsigns are links to the operator's QRZ.com page everywhere (panel, recent activity and event
messages). When the gateway is the speaker's own station only the speaker's callsign is a link
(`PP5AU, Adriano · 5 s via PP5AU B`); when it is another callsign both are
(`PP5PK, Daniel · 18 s via PP5MFA B, Repetidora Mafra`). Link names such as `XLXBRA` are left as
plain text. Set `XLX_QRZ_LINKS=0` to turn the links off.

The name stored in `users.db` is the `FIRST_NAME` column of the CSV only. Repeaters, clubs and
other entities keep `FIRST_NAME` + `LAST_NAME` (`Repetidora Mafra`); they are recognised by a
keyword in `FIRST_NAME` (see `displayName()` in `create_user_db.php`). Rebuild the database after
changing the CSV or that rule.

Without the database (or for callsigns that are not in it) the bot shows the callsigns only; a
missing file is reported once in the log. Names are shown as they are in the CSV, which has no
accented characters.

## Ignoring automatic nodes

Some callsigns belong to automatic processes that connect and disconnect all the time to test
that the reflector is alive. List them in `XLX_IGNORE_CALLSIGNS` (comma or space separated, `*` and
`?` wildcards work, for example `W0CHP, PY9*`). Their transmissions and link changes are not
posted and never appear in "Recent activity". The nodes are still listed in the panel while they
are connected. Restart the service after changing the list.

## Example panel

```
📡 XLX300 · 11:44:42
🟢 Idle
4 stations · 1 link
Module A (3): Daniel, PP5PK B (DCS) | Dorival, PY2DES B (DPlus) | XLXBRA (link)
Module B (1): XLXBRA (link)
Module C (1): XLXBRA (link)
Module D (3): M7XNM B (DCS) | PU2OIE B (DCS) | XLXBRA (link)

Last heard
11:44:28 PP5PK via PP5PK B → D
11:44:22 PP5PK via XLXBRA (PP5PK A) → D

Recent activity
11:44:41 🔗 M7XNM B connected to module D (DCS)
11:44:38 ℹ️ PY2DES B, Dorival, identified on module A
11:44:33 🔀 PP5PK B, Daniel, moved from module D to A
11:44:28 🎙 PP5PK, Daniel · 2 s via PP5PK B → module D · DCS
11:44:22 🎙 PP5PK, Daniel · 2 s via XLXBRA (PP5PK A) → module D
```

While someone is transmitting, the `🟢 Idle` line becomes:

```
🔴 PP5PK, Daniel, Mafra, SC - Brazil, on air · via PP5MFA B, Repetidora Mafra → module D · DCS
```

In Telegram every callsign in these messages is a QRZ.com link.

## Troubleshooting

- **No data from the feed**: check that something listens on the port
  (`ss -ulnp | grep 10001`), that `ENABLE=1` and the key is valid (32 to 256
  characters), and that you edited the `xlxd.ini` used by the service. xlxd never answers
  a wrong key, so silence can also mean a key mismatch.
- **`URLError` warnings in the log**: the server could not reach `api.telegram.org`.
  The bot retries by itself; only three consecutive failures lose an event. The error
  reason is not logged on purpose, because the request URL contains the bot token.
- **`message thread not found` in the log**: the topic id in `TG_PANEL_THREAD_ID` or
  `TG_EVENTS_THREAD_ID` is wrong. The log line names the chat and the topic that failed. Check the
  id as described in [Keeping the panel on screen](#keeping-the-panel-on-screen).
- **No names in the messages**: check that `XLX_USERS_DB` points to an existing `users.db` (the log
  says "Users database loaded" at startup, or warns that it was not found) and that the
  callsign is in it: `sqlite3 /var/lib/xlx_dashboard_bot/users.db "select * from users where callsign='PP5PK'"`.
- **"module ?" on transmissions through a link**: the bot cannot read the XML file.
  Check `XLX_XML_PATH` and the permissions of the file.

## License

[The Unlicense](LICENSE)
