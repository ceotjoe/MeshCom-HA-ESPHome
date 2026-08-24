# CLAUDE.md

Guidance for Claude Code working in this repo.

## What this is

A single ESPHome YAML (`meshcom-display.yaml`) driving a standalone display
that cycles through the last 10 MeshCom messages across all groups. It talks
directly to MQTT — no Home Assistant API/frontend dependency at runtime.
Companion project to [MeshCom-HA](https://github.com/ceotjoe/MeshCom-HA)
(the Home Assistant integration that publishes messages to MQTT); when
changing anything about the message JSON shape or topic structure, check
that repo's `coordinator.py` (`MeshComMessage.to_public_dict()`) and README
for what's actually being published, rather than assuming.

## Confirmed hardware (don't re-guess these)

Board: ESP32-2432S028R "Cheap Yellow Display". These were wrong on the
first several attempts and only confirmed by the user compiling on real
hardware — do not revert to the more commonly-assumed values without new
evidence:

| Setting | Value | Not |
|---|---|---|
| `display.model` | `ST7789V` | ILI9341/ILI9342 (the common assumption for this board family) |
| `display.rotation` | `90` | 0 (this only looked right with the wrong model above) |
| `display.color_order` | `BGR` | RGB (default) - without this, colors render with red/blue swapped |

Other CYD units/revisions may differ. See the "Hardware notes" table in
README.md for the fallback values to try if someone reports something
looks wrong on a different unit.

## Verification constraints

**There is no ESPHome toolchain in this environment.** Claude cannot run
`esphome compile`/`esphome run` here. What Claude *can* do after any edit:

- Parse the YAML with a custom PyYAML loader that stubs `!secret` (see
  pattern used throughout this session — `SecretLoader.add_constructor`).
- Count `{`/`}` and `(`/`)` in each `lambda:` block to catch gross
  mismatches.
- Reason through the C++ by hand.

None of that catches real compile errors (wrong type names, wrong API
signatures, etc.) or runtime behavior. **When the user reports an actual
`esphome compile` error or a runtime log line, treat that as ground truth
over any earlier assumption** — several fixes in this repo's history exist
specifically because a static-analysis guess turned out wrong once
compiled/run on real hardware (e.g. `Font*` isn't a valid bare type, must
be `esphome::display::BaseFont*`; the display model/rotation/color-order
table above). Don't keep guessing blind when the user can paste a real
error or log — ask for it.

## Known constraints / open issues

- **MQTT retained-message burst on connect.** Every device (re)connect
  triggers delivery of every retained message under `meshcom/+/+` at once,
  in broker delivery order (not chronological). The buffer logic handles
  this correctly now (sorts by the message's actual ISO 8601 timestamp,
  dedupes by `msg_id`), but the burst itself has caused real problems:
  - `[W][mqtt.idf:094]: Dropped N inbound MQTT events` - the ESP-IDF MQTT
    client's internal event queue overflowing during a heavy burst. A fix
    was attempted via `esp32.framework.sdkconfig_options`
    (`CONFIG_MQTT_EVENT_QUEUE_SIZE` etc., per
    [esphome/esphome#16675](https://github.com/esphome/esphome/issues/16675))
    but drops persisted afterward - the sdkconfig values may not be taking
    effect under `framework: type: arduino`, or the real bottleneck is
    processing time (see below) rather than queue depth. Unresolved.
  - The actual root cause of "wrong/old messages after reboot" turned out
    to be on the **Home Assistant side**: `deque(maxlen=...)` silently
    drops its oldest entry on capacity without any hook, so retained MQTT
    topics for capacity-evicted messages were never cleared - fixed in
    MeshCom-HA v0.5.11. If this display still shows stale-looking history
    after that fix + a broker cleanup (see MeshCom-HA's README), the queue
    drop issue above may be the next thing to chase.
  - Lowering **Max buffered messages** in the MeshCom-HA integration
    options toward what this display actually uses (10) directly shrinks
    burst size/severity - the display never uses more than 10 regardless
    of what's configured there.
- Display component operations were logged taking 150-240ms per redraw at
  times (`[W][component:421]: display took a long time for an operation`).
  Word-wrap is cached (only recomputed when the displayed message index
  changes) and forced redraws are rate-limited to one per 300ms, but this
  hasn't been fully profiled - if reboots or sluggishness persist, this is
  worth revisiting before assuming it's fully resolved.
- No emoji rendering (Roboto has no emoji glyphs at all) - shows as `?`.
  Weather-bulletin messages routinely contain them. See the comment above
  `sanitize_text` for the considered alternatives (hand-drawn icons for a
  known set vs. text-tag substitution) if this comes up again.
- `api: reboot_timeout: 0s` is intentional, not an oversight - this device
  exposes no entities to Home Assistant, so nothing was ever satisfying the
  default 15-minute "no API client" reboot, causing a very regular-looking
  "random" reboot. Don't re-enable the default without understanding why.

## Style

- Every hardware-specific or non-obvious value has an inline comment
  explaining *why*, and whether it's confirmed-on-hardware or still a
  best-effort guess. Keep doing this - it's what let the eviction bug and
  the display-model mixup get diagnosed from log/photo evidence instead of
  more guessing.
- Prefer fixing the actual root cause (often traced back into MeshCom-HA's
  Python code) over papering over a symptom in this YAML alone, when the
  bug is really upstream.
