# MeshCom Display (ESPHome)

An ESPHome config for a small standalone display that cycles through the
last 10 MeshCom messages across all groups, pulled from the
[MeshCom-HA](https://github.com/ceotjoe/MeshCom-HA) Home Assistant
integration's MQTT bridge. No Home Assistant frontend or API involved at
runtime — the device just subscribes to MQTT directly.

Built for and tested on the **ESP32-2432S028R "Cheap Yellow Display"**
(2.8" touchscreen, ~$10–15, common in the ESPHome community).

---

## Prerequisites

1. [MeshCom-HA](https://github.com/ceotjoe/MeshCom-HA) installed and
   configured in Home Assistant, with **Publish messages to MQTT** enabled
   in its options (Settings → Devices & Services → MeshCom → Configure).
   This device reads from that MQTT bridge — see that repo's README for the
   `<mqtt_topic_prefix>/<dst>/<msg_id>` topic structure and JSON payload
   shape.
2. An MQTT broker Home Assistant is already using (e.g. the Mosquitto
   add-on), reachable from this device's network.
3. [ESPHome](https://esphome.io/) (CLI or the Home Assistant add-on/dashboard).

## Setup

1. Add a `secrets.yaml` alongside `meshcom-display.yaml` with:
   ```yaml
   wifi_ssid: "..."
   wifi_password: "..."
   mqtt_broker: "192.168.x.x"     # your MQTT broker's LAN IP - not core-mosquitto,
                                   # which only resolves inside HA's own Docker network
   mqtt_username: "..."
   mqtt_password: "..."
   ```
2. Edit the `substitutions.my_callsign` value near the top of
   `meshcom-display.yaml` to your own callsign (uppercase, matching **My
   Call** in the MeshCom-HA integration exactly) — messages addressed
   directly to you get a distinct "Direct" badge instead of a group color.
3. If you're subscribing to a specific group's topic anywhere (the
   `text_sensor: mqtt_subscribe` is on the wildcard `meshcom/+/+` by
   default, covering all groups), adjust as needed.
4. `esphome run meshcom-display.yaml` (or upload via the ESPHome dashboard).

## Hardware notes

The display settings below are **confirmed on the specific CYD unit this
was developed against** — other units/revisions of the same board can and
do vary (there are at least a couple of known panel/controller variants
sold under the same "ESP32-2432S028R" name):

| Setting | Value | Notes |
|---|---|---|
| `display.model` | `ST7789V` | Confirmed via testing - not ILI9341/ILI9342, despite those being the common assumption for this board family. |
| `display.rotation` | `90` | Landscape, matching the board's physical orientation. |
| `display.color_order` | `BGR` | Without this, colors render with red/blue swapped (e.g. a fixed yellow shows as blue). |
| `display.invert_colors` | `false` | |

If you're on a different CYD revision and something looks wrong (wrong
colors, sideways/upside-down content, blank screen), start by trying the
other common values for these four settings — `ILI9341`/`ILI9342` for
`model`, `0`/`180`/`270` for `rotation`, `RGB` for `color_order`, `true` for
`invert_colors` — before touching anything else in the file.

## What it does

- Subscribes to `meshcom/+/+` (all groups) and keeps a rolling buffer of the
  **last 10 messages**, sorted by their actual timestamp (not MQTT arrival
  order — retained-message redelivery on every reconnect/HA restart is
  *not* chronological) and deduplicated by `msg_id`.
- Cycles through the buffer automatically every 4s; jumps straight to a new
  message the instant it arrives (pausing the auto-cycle for a few seconds
  so it isn't immediately cycled away from), with a brief colored flash on
  the screen edge.
- Each group gets a color from a fixed 7-color palette (hashed from the
  group name) so different groups stay visually distinguishable; a message
  addressed directly to your own callsign gets a fixed "Direct" badge/color
  instead.
- Word-wraps message text, shows sender, group badge, timestamp (UTC), a
  connectivity indicator, and a position-in-buffer dot row.
- Supports German umlauts and a handful of other Latin diacritics; anything
  else outside that set (mainly emoji in weather-bulletin messages) shows as
  `?` rather than a blank glyph or log spam.

## Known limitations

- No emoji rendering — Roboto has no emoji glyphs at all, so these show as
  `?`. See the comment above the `sanitize_text` lambda if you want to
  swap in hand-drawn icons for specific common ones instead.
- Only a few MeshCom group codes (`10`, `262`, `*`) get a friendly label in
  the badge; anything else shows the raw group code. See `group_label` in
  the lambda, and the [full group list](https://icssw.org/en/meshcom-grc-gruppen/).
- `logger: level: DEBUG` is fairly verbose; drop to `INFO` once you're not
  actively debugging.

## Related

- [MeshCom-HA](https://github.com/ceotjoe/MeshCom-HA) — the Home Assistant
  integration this depends on: MQTT bridge, message/entity docs, and the
  bundled Lovelace cards this display mirrors on a small screen.
