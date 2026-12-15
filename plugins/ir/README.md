# IR remote

A universal IR remote on the TV, with the TV's own IR receiver and emitter: a library of named codes, a live log of
everything the receiver hears (decoded with 219 IRP protocols), about 292,000 devices from four remote databases as
virtual remotes, **your own remotes** laid out on a grid, each of them also **an app on a phone**, and sending either
from the TV or from the Samsung smart remote's own IR LED. A Control center card "IR remote" lists the first seven
codes; OK on a row sends that code from the TV.

Source, tests and the tools that build the data: https://github.com/sSpeaker/vetro-ir

## My remotes

Remotes made from the saved codes, on the Shard's page: New, then Edit. Each button is placed on its own on a grid of 2
to 8 columns: click an empty cell to add one, drag it to move it, drag its corner to resize it (up to the full width and
6 rows high). Every move snaps to the grid, and a button never overlaps another. A button has its own code, label or
symbol (drawn as an icon, the same on every phone), shape (rounded, square, round, pill) and colour, and sends from the
TV or from the smart remote. "Add all saved codes" fills the free cells. Up to 20 remotes of 150 buttons.

## A remote as an app on a phone

Every remote also has its own page, shown under it in Edit:
`http://<tv>:8099/plugins/ir/api/r/<id>?k=<key>`. It is drawn like a physical remote: a rounded body, raised keys that
sink when pressed with a short vibration, an IR window that blinks on every send, and an OLED black page in the dark
theme. `k` is the remote's own secret (20 hex digits, made when it is saved): without it the page and its keys answer
403, so another web page cannot press them. Vetro refuses requests from a sandboxed page there (origin "null"), so a key
loads `r/<id>/press.js?k=<key>&b=<button>` as a script, which carries no Origin.

To put it on a phone's home screen:

- **iPhone / iPad (Safari):** Share, then Add to Home Screen. It opens full screen with its own icon, over plain
  `http://<tv>:8099` too.
- **Android (Chrome):** Menu, then Add to Home screen. Over `http://<tv>:8099` this is a shortcut that opens in the
  browser. To install it as an app (full screen, no address bar) Chrome needs:
  1. **HTTPS**: a reverse proxy with a certificate in front of the TV, for example `https://vetro.example.home`;
  2. that proxy sends Vetro what it accepts: `Host: <tv ip>:8099`, and the browser's own `Origin` rewritten to
     `http://<tv ip>:8099` (Vetro refuses other hosts and origins);
  3. Vetro's sandbox removed for these pages only: `proxy_hide_header Content-Security-Policy` on
     `/plugins/ir/api/r/`, so Chrome can read the page's manifest. Every other Shard page keeps the sandbox.

  Then Menu, Install app. The phone has to reach the proxy's name (home Wi-Fi and its DNS).

An nginx example (tested with Nginx Proxy Manager):

```nginx
set $vetro_origin $http_origin;
if ($http_origin = "https://vetro.example.home") { set $vetro_origin "http://192.168.1.50:8099"; }
location / {
  proxy_pass http://192.168.1.50:8099;
  proxy_http_version 1.1;
  proxy_set_header Host 192.168.1.50:8099;
  proxy_set_header Origin $vetro_origin;
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection $http_connection;
}
location ^~ /plugins/ir/api/r/ {
  proxy_pass http://192.168.1.50:8099;
  proxy_set_header Host 192.168.1.50:8099;
  proxy_hide_header Content-Security-Policy;
}
```

## Permissions

`exec`: the IR devices (`/dev/lirc0`, `/dev/lirc1`) and the Bluetooth service that reaches the smart remote are for
root only.

## Commands it runs

| Command | Why |
| --- | --- |
| `dotnet irtool.dll send <hz> <duty> <timings>` (in the Shard's `bin/` folder) | send a code from the TV's IR emitter (`/dev/lirc0`) |
| `dotnet irtool.dll learn ...` | wait for the next code the TV's receiver hears |
| `systemd-run --unit=vetro-ir-monitor --collect -p Nice=-15 ... dotnet irtool.dll monitor <folder>` | read the TV's IR receiver (`/dev/lirc1`) while the page is open; appends frames to `rx.log` in the Shard's folder and stops by itself 20 s after the page stops asking |
| `gdbus call --system --dest org.projectx.bt_product ... service_request_product 1 <request> ...` | the TV's Bluetooth service: read the paired smart remote's address (0x1079) and connection state (0x107f), load the library's codes into the remote's universal-remote memory and press a key there (0x1071). Only when you press Remote |

Every command goes through `echo <base64> | base64 -d | sh` (quotes do not survive the way to Vetro's root agent),
with a 10 second timeout (8 for `gdbus`).

`irtool.dll` is built from [`helpers/ir/Program.cs`](../../helpers/ir/Program.cs) (.NET SDK 8.0.100,
`node scripts/build-ir-helper.cjs --check`) and carried in the bundle as `irtool.dll.gz.b64`. DLL SHA-256:
`c65a79c9bf6491529e49317d52a0a60bde0f7a3ceaa10a98624133e660dec8d3`, pinned in `index.js` and checked before the DLL is
written out. It runs as root with the TV's own `dotnet` and only opens `/dev/lirc0`, `/dev/lirc1` and the Shard's
folder; it refuses to run anywhere but on 32-bit ARM.

## Network

HTTPS GET only; nothing about the user, the TV or the network is sent.

| Host | What |
| --- | --- |
| `raw.githubusercontent.com/sSpeaker/vetro-ir/main/data/` | the data packs, once: the Harmony model list and device types, the Xiaomi code sets and the "which devices send this code" index (about 10 MB, gzip; each SHA-256 is pinned in `data-packs.json` and checked before it is unpacked) |
| `raw.githubusercontent.com` (`pickysysadmin/logitech-harmony-ir-archive`, `Lucaslhm/Flipper-IRDB`, `probonopd/irdb`) | a database's lists and a remote, when you open them |
| `api.github.com` | the file lists of Flipper-IRDB and irdb |
| an IR sniffer on your network (optional) | if you enter its address on the page, its log is read while the page is open |

## Data it keeps

- `ctx.config`: the code library, My remotes (layout, labels, the code of each button, each remote's secret key), the
  optional sniffer address and which code sets are loaded into the smart remote.
- `.data-ir` beside the Shard folder (kept across updates, about 100 MB with the data packs): the data packs,
  downloaded lists and remotes, and `rx.log` while the receiver runs.

## Databases

Logitech Harmony IR archive (CC0 by its author; the data came from Logitech's servers), Flipper-IRDB (CC0),
irdb (Contains/accesses irdb by Simon Peter and contributors, used under permission. For licensing details and for
information on how to contribute to the database, see https://github.com/probonopd/irdb) and the Xiaomi Mi Remote
database as decrypted by [ysard/mi_remote_database](https://github.com/ysard/mi_remote_database).

## Tested

Samsung S93 (Tizen 9, firmware T-PTMCDEUC-2220.4), Vetro 0.7.5, its SolarCell remote (firmware E1371440):

- sent from the TV and read back by the TV's receiver: NEC1, Sony12, RC5, RC6, JVC, Samsung36, Denon, Sharp,
  Mitsubishi; an IRremoteESP8266 sniffer decoded the TV's NEC, Samsung, LG, JVC, Panasonic and Sony codes the same;
- a soundbar remote (Samsung36) received, also with the screen off;
- sent from the smart remote's IR LED (codes loaded over Bluetooth): a Samsung36 and an NEC code, read back by the
  TV's receiver;
- data packs downloaded and checked; database browsing, model search and Find on a log row in the dashboard;
- My remotes: a remote laid out, moved, resized and used in the dashboard; its phone page at 390 px in dark and light
  theme, keys sent from the TV and from the smart remote; on an Android phone over `http://`; installable over HTTPS
  behind Nginx Proxy Manager (Chrome reports no installability errors);
- again on Vetro 0.7.6 (send and echo, receiver, data packs, databases, Find, the smart remote's state, phone pages, the
  page in the dashboard).

Not tried: other TV models or remotes. The Control center card was not checked on the TV.
