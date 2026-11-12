# Project Jarvis: homestead sensor rollout plan

**Drafted:** 2026-11-12, for the Friday 2026-11-13 delivery
**Scope:** 14 incoming devices (13 to Hubitat, 1 standalone CO alarm) and how they feed the
existing Jarvis services (`core/`, `home/`, `perimeter/`, `jarvis/`, `events.db`, Discord).

This document keeps to the ai_engine repo's "publishable by design" rule. It contains no
address, LAN addresses, people's or pets' names. Site values go in `.env`.

### How this fits the existing roadmap

| Existing roadmap task | What this plan does |
|---|---|
| 19. Bedroom temperature sensors | Section 2 (room sensors into `zone_telemetry`) and rule 3.1 |
| 21. Leak sensors | Rule 3.3. Alerts on the hub; Jarvis mirrors them and watches battery |
| 13. Indoor humidity: verify, then warn | Rule 3.2. Swaps the "cheap hygrometer" step for a side-by-side calibration of the new sensors |
| 17. Catch up after downtime | The poll in Section 2 reuses Maker API `devices/<id>/events` backfill |
| 28. Comfort curve and fire recommendations | Rule 3.4 detects fires from PM2.5 plus den temperature |
| 18. Presence from phones on Wi-Fi | Rule 3.5 uses phone presence to confirm mmWave |

New tasks proposed here: **36** (event push endpoint), **37** (device registry and health),
**38** (air quality), **39** (mmWave presence). Their write-ups are at the end, in the roadmap's format.

---

## 0. Corrections to the hand-off brief

1. **Leave the model out of the name.** `zone_room_type_model` breaks the day a sensor is
   replaced. The model goes in the Hubitat *Device Name* field and the Jarvis registry, not
   the label.
2. **The CO alarm goes outside the bedrooms, not by the boiler.** With one UL 2034 unit,
   NFPA 720 puts it outside the sleeping area. The basement/boiler unit comes with next week's
   smoke/CO set. Keep it 15 ft or more from the boiler and fireplaces, as Heiman's manual says.
3. **The problem is router placement, not router count.** The hub is itself a router. Nine end
   devices on two routers is fine. What matters is that both routers (the mmWave sensors) sit on
   the main floor, while the three most important devices (the leak sensors) are in the basement.
   Section 4 covers this.
4. **The CO2 sensor already reports temperature and humidity in its room.** The four
   `SNZB-02P` go to the other rooms.
5. **The AirGuards read warm.** Their electronics heat up, so their temperature is used only
   after an offset from the calibration (Section 4, step 11). They are not a source for
   `min_room_f` until then.
6. **Matter needs a C-8 or C-8 Pro hub.** A C-7 can't do Matter. Check the hub model before
   Friday (open question 1).
7. **Use Maker API push, not MQTT or WebSocket.** Jarvis already authenticates to Maker API,
   and the rule is no new packages or brokers without the owner's OK. Section 2 explains why.

---

## 1. Naming convention and room map

### Convention

| Layer | Format | Example |
|---|---|---|
| Jarvis slug (DB, `.env`, alerts) | `<floor>_<room>_<function>[_<target>][_<n>]`, lowercase snake | `b_utility_leak_boiler` |
| Hubitat **Label** | The slug in title case, with spaces | `B Utility Leak Boiler` |
| Hubitat **Device Name** | Leave as the model (default) | `SONOFF SNZB-05P` |
| Hubitat **Room** | The room part of the slug | `Utility` |

- **floor:** `b` (basement), `1`, `2`. The digit first makes the Hubitat device list sort by floor.
- **function:** `th` temperature/humidity · `leak` · `pm` particulates · `co2` · `presence` ·
  `co` (standalone only, never on the hub) · `rpt` repeater plug.
- **target:** only where the room alone doesn't say it (`leak_boiler`, `leak_sink`).
- Jarvis keys on the **Hubitat device ID**, which never changes. The slug comes from `.env`:
  `HUBITAT_DEVICES=123:b_utility_leak_boiler,124:1_den_pm,...`.
  `/health` warns when a Hubitat label stops matching its slug, so a rename in the hub UI gets noticed.

### Room map (my best guess; confirm the rooms marked ⚠)

| # | Device | Slug / Hubitat label | Placement and reasoning |
|---|---|---|---|
| 1 | SAWF-07P PM2.5/PM10 (Matter, USB-C) | `1_den_pm` | Between kitchen and den fireplace, 1.5 m up, at least 1 m from the stove (keeps grease off the optics) |
| 2 | SAWF-08P CO2 (Matter, USB-C) | `2_primary_co2` ⚠ | **Primary bedroom.** A closed door and 8 hours of sleep give the highest CO2 in the house. After a month, try a week in the office to compare |
| 3 | SNZB-02P | `2_bedroom2_th` ⚠ | Inside wall, 1.2–1.5 m up, away from vents and sun |
| 4 | SNZB-02P | `2_bedroom3_th` ⚠ | Same (or guest room / a far room the heat pump struggles to reach) |
| 5 | SNZB-02P | `1_office_th` | Desk side, **not** near the 3080's exhaust |
| 6 | SNZB-02P | `1_living_th` | Living room. Gives a second main-floor reading next to the heat pump thermostat |
| 7 | SNZB-02WD (IP65, LCD) | `b_utility_th` | Basement near boiler, water heater and sump. Covers mold risk, freeze risk and boiler firing. The LCD helps when you're down there |
| 8 | SNZB-02WD (IP65, LCD) | `2_bath_th` ⚠ | Main or primary bathroom, high on the wall away from the shower spray |
| 9 | SNZB-05P leak | `b_utility_leak_boiler` | Floor at the lowest point between the boiler and water heater. If they're within cable reach, run the probe cable to cover both ⚠ |
| 10 | SNZB-05P leak | `1_kitchen_leak_sink` | Back of the sink base, under the dishwasher supply/drain joint |
| 11 | SNZB-05P leak | `b_utility_leak_sump` ⚠ | Beside the sump pit, about 2 cm above the normal high-water line, so it fires on overflow but not on normal cycling. Use the laundry instead if the sump is already alarmed |
| 12 | SNZB-06P24 mmWave (USB-C, **router**) | `1_den_presence` | Wall-mounted 1.5–2 m up, aimed at the seating, not the fireplace. Hot air movement and the fire can cause false readings |
| 13 | SNZB-06P24 mmWave (USB-C, **router**) | `1_office_presence` | Aimed at the desk chair, not the doorway |
| 14 | Heiman C1-R CO | *(not on the hub)* | Hallway outside the bedrooms. Standalone life-safety. Interconnects with next week's smoke/CO hub only |
| + | *Recommended:* Zigbee repeater plug | `b_utility_rpt` | Basement outlet halfway between the stairs and the leak sensors. Any Zigbee 3.0 plug that repeats will do. Section 4 has the test that decides if it's needed |

---

## 2. Hubitat → Jarvis ingestion

### Design: push for speed, poll for completeness

```
 Zigbee / Matter devices
        │
   Hubitat hub ── hub-local rules (leak → phone push, siren)      ← safety layer, works with PC off
        │
        ├── Maker API "POST device events to URL" ──►  core_api  POST /hubitat/event   (≈1 s)
        │                                                  │
        └── Maker API GET /devices/all  ◄── home poller every 5 min (and on startup)
            Maker API GET /devices/<id>/events ◄── backfill after downtime (task 17)
                                                           │
                                                      events.db
                                     zone_telemetry · env_readings · device_health
                                                           │
                                     rules (home/) ──► notify.post_family / Discord / heat_source
```

**Why push plus poll.** Push gets a leak or CO2 change into Jarvis in about a second, but it's
fire-and-forget: if the PC is rebooting, the event is lost. The 5-minute poll and the task 17
backfill fill that gap, and they're also how Jarvis notices a sensor that has gone quiet. Every
row gets a `source` column (`push`/`poll`/`backfill`), the same as task 17 plans.

**Why not the alternatives.**
- *MQTT:* needs a Mosquitto broker on Windows, a community MQTT app on the hub, and a new Python
  package. That's three more parts that can break, for no gain at this scale.
- *`/eventsocket` WebSocket:* undocumented, and it needs a long-lived client with reconnect logic.
- *Poll only:* a minimum 5-minute delay on a leak mirror, and too slow for PM and CO2 spikes.

### Securing the push endpoint
Maker API's POST carries no authentication. To compensate:
- Windows Firewall inbound rule: the endpoint's port, from the hub's IP only (`HUBITAT_HOST` in `.env`).
- `core_api` rejects any other source IP, and checks a random `?k=<HUBITAT_PUSH_KEY>` that is set
  only in the Maker API URL field and `.env`.
- The endpoint returns 200 immediately and queues the work, so Hubitat never retries into a slow handler.

### Payload and schema
Maker API posts `{"content": {"name","value","displayName","deviceId","descriptionText","unit","type","data"}}`.
Jarvis looks up `deviceId` in `HUBITAT_DEVICES`. **Unknown IDs are logged once and dropped**, which
keeps the Hubitat dashboard and stray devices out of the DB.

| Table | Columns | Retention (`core/db_maintenance.py`) |
|---|---|---|
| `zone_telemetry` *(existing)* | add rows for room sensors: `temp_f`, `humidity`, `mode`/`setpoint_f` = null (as task 19 plans) | existing rule |
| `env_readings` *(new)* | `ts, slug, attr, value_num, value_text, source` | raw 90 days; hourly min/mean/max rollup kept forever |
| `device_registry` *(new)* | `hub_id, slug, room, floor, kind, model, power(battery/usb), zigbee_role, installed_at, retired_at` | forever |
| `device_health` *(new)* | `slug, last_seen, battery_pct, last_battery_change, offline_since` | current row only; changes logged to `env_readings` |
| `alerts` *(existing, if present; else new)* | `ts, rule, slug, severity, message, resolved_at` | 1 year |

**Write throttling.** The PM sensor refreshes every 2 s, the CO2 every 5 s, and the mmWave
chatters. Store a reading only when it moves past a deadband *or* 15 minutes have passed since
the last stored one:

| attr | deadband |
|---|---|
| temperature | 0.3 °F |
| humidity | 2 %RH |
| pm25 / pm10 | 3 µg/m³, or 10 % above 50 |
| carbonDioxide | 30 ppm |
| illuminance | 20 % |
| water, presence, battery | every change |

Rules run on every event, including ones that aren't stored, so the throttle never delays an alert.

### Alert severities

| Severity | Examples | Channel | Repeat |
|---|---|---|---|
| **P0 life/property** | leak wet; basement < 40 °F | **Hubitat phone push first (works with the PC off)**, Jarvis mirror to Discord with a mention | Hub repeats every 5 min until dry; Jarvis posts "dry" when it clears |
| **P1 act today** | basement RH > 70 % for 24 h; sensor silent; battery < 20 %; basement < 45 °F; PM2.5 > 150 | Discord family webhook | once per 12 h per rule/device |
| **P2 nudge** | CO2 ventilation; cooking/fire PM; room spread; bathroom fan not clearing | Discord, held for quiet hours (22:00–07:00) | once per 3 h; overnight ones go in the morning summary |
| **Log only** | presence, boiler-firing inference, fire detected | `events.db` and the weekly report | n/a |

All thresholds become `.env` keys with neutral defaults in code, the repo's usual pattern.

---

## 3. Automation and alert rules

### 3.1 Room temperature spread and heat-source awareness (finishes task 19)
- **Floor:** add every `*_th` slug except bathrooms and the basement to `min_room_f`
  (`heat_source.py`), and select the same devices in the hub failsafe Groovy app. The existing
  63 °F floor then covers every bedroom, not two rooms.
- **Spread:** `spread = max − min` over living-space rooms (bedrooms, office, living, den).
  When `spread > ROOM_SPREAD_F` (default 4 °F) for 45 min **and** the heat pump is in Heat and
  running, start the existing **fan stir** (`HVAC_FAN_STIR_ENABLED`). If it's still over 6 °F
  an hour after the stir, send a P2 naming the cold room. While `HEAT_SOURCE_MODE=shadow`, also
  log "boiler zone would help: <room>" to `heat_source_log`, which is evidence for task 29.
- **Falling behind:** a living-space room drops ≥ 0.5 °F/h for 2 h with the heat pump running.
  Feed it into the existing `hvac_forecast` falling-behind logic as a per-room signal.
- **Boiler-firing inference (log only):** `b_utility_th` rises ≥ 2 °F in 20 min while a CT100
  zone is calling. This cross-checks the call-hours used by the oil tank estimate (task 14).
- **Freeze:** `b_utility_th` < 45 °F is P1. Below 40 °F is P0, and the **hub** also sends it,
  because it's about property.

### 3.2 Humidity, dew point and mold risk (finishes task 13)
Use the task 13 dew point (Magnus) and window-condensation model unchanged, with the new
sensors and per-sensor offsets from Friday's calibration (`HUMIDITY_OFFSETS`, `TEMP_OFFSETS`).

| Space | Rule | Severity |
|---|---|---|
| Basement | RH > 60 % for 6 h → "run the dehumidifier / check the French drain" | P2 |
| Basement | RH > 70 % for 24 h → mold risk | P1 |
| Basement | dew point within 2 °F of air temperature → condensation on cold pipes and walls | P1 |
| Bathroom | a spike (+15 %RH in 10 min) that hasn't fallen below 65 % within 45 min → "exhaust fan isn't clearing it" | P2 |
| Bathroom | 24 h mean > 60 % | P1 (weekly report) |
| Living space | RH < 25 % for 12 h (wood fires dry the air) → humidifier nudge | P2 |
| Living space | task 13 window-condensation risk for 2 h | P2, max once a day |

### 3.3 Leaks (finishes task 21)
- **On the hub (primary):** Rule Machine or the Notifications app: *any `*_leak*` wet → push to
  the Hubitat app on every phone, repeat every 5 min until dry; on dry, send "cleared".* Add a
  siren or chime if one is ever added. This works with the PC off.
- **Jarvis (mirror):** a push event `water=wet` posts to Discord **at once, with no cooldown and
  no quiet hours**: *"🚨 Water at <target> (<slug>) — <time>"*. On dry it posts how long it was wet.
- **Health:** battery < 20 % is P1. More than 24 h without a check-in is P1 (`HUBITAT_LEAK_SENSORS`,
  as task 21 already says). The poll also catches a `wet` the push missed.
- **Later:** a Z-Wave or Zigbee shutoff valve on the main supply would let the hub close it.
  It's a worthwhile addition, but not in this order.

### 3.4 Particulates and CO2 (new task 38)
**PM2.5 (`1_den_pm`).** These are EPA's 2024 breakpoints: 0–9 good, 9.1–35.4 moderate, 35.5–55.4 unhealthy for sensitive groups.
- **Spike:** PM2.5 > 35 µg/m³ for 5 min, or 3× the 24 h median. Then classify the cause:
  - **Fire:** den temperature rose ≥ 3 °F in the last 45 min, or `/fire` is active. Send *"Smoke
    from the fireplace: check the damper and draft."* If the range hood or a bath fan is also on,
    add *"Exhaust fans can pull smoke back down the chimney; crack a window."*
  - **Cooking:** neither of the above, and the time is 06:00–09:00 or 16:00–20:00 → *"Cooking
    particulates: turn on the range hood."*
  - Otherwise: generic "air quality dropped".
- PM2.5 > 150 for 2 min is P1. That is for comfort and health. It **doesn't stand in for a
  smoke alarm**; the UL devices do that job.
- **Fire detection (log only):** the den-temperature-plus-PM pattern writes `fire_on` and
  `fire_off` events. This gives task 28 real fire nights instead of relying on `/fire` taps.

**CO2 (`2_primary_co2`).**
- More than 1000 ppm for 20 min while awake → P2 *"Bedroom CO2 is high: open the door or run
  the fan."* More than 1400 ppm → a stronger message.
- **Overnight:** no messages. The morning summary gets *"Bedroom CO2 peaked at 1,650 ppm around
  04:00; 3 h over 1,000."* That's useful without waking anyone.
- **Optional action (`CO2_FAN_ENABLED`, default off):** over 1200 ppm overnight, run the heat
  pump fan in Circulate for 20 min using the fan-stir code path. The setpoint isn't touched, so
  the owner's 1 °F limit isn't affected.
- **NDIR calibration:** automatic baseline calibration assumes the room sees outdoor air
  (~420 ppm) every few days. A closed bedroom in winter may not, so the readings drift up. Do the
  forced calibration on Friday (Section 4, step 11), then check the weekly minimum: a minimum
  that creeps upward means it needs recalibrating.

### 3.5 Presence without pet false positives (new task 39)
**Be realistic:** 24 GHz radar measures movement and breathing. It can't reliably tell a dog
lying on the couch from a person, and no setting fixes that. So the design rule is: **mmWave can
*keep* a room occupied, but can't *make* it occupied** for anything that matters.

- **Occupancy starts** only on a human signal:
  - a phone on Wi-Fi (task 18) *and* motion in that room;
  - PC keyboard/mouse activity (office);
  - a Blink "person" classification in den/office (when indoor motion is on);
  - a manual switch or button, once the Z-Wave switches arrive.
- **Occupancy holds** while mmWave reports presence. This is where radar is strong: someone
  sitting still for an hour doesn't time out like PIR.
- **Occupancy ends** after mmWave reports clear for `PRESENCE_CLEAR_MIN` (default 10).
- **Pet gate:** a presence onset within 2 min of a Blink cat or dog classification in that room,
  with no person class, is logged as `pet_presence` and ignored. The pet-ID pipeline from task 11
  makes this cheap.
- **Tuning (kkossev mmWave driver via HPM):**
  - cap the detection distance at the far wall, so the hallway isn't counted;
  - use the zone settings to exclude the pet bed or the dog's usual spot, if the model supports it;
  - drop "motion" sensitivity a step, keep "presence" sensitivity at default;
  - for the den, exclude the fireplace zone.
- **Never use mmWave for** away mode, arming, setbacks or anything security-related. Phones
  (task 18) own those.
- **First uses (low stakes):**
  - office occupied → hold heavy GPU/LLM batch jobs (camera replay, task 26) until it's empty;
  - den occupied after 17:00 on a cold forecast → task 28 fire recommendation;
  - lux readings → log, for future lighting once the Z-Wave switches are in.

---

## 4. Friday rollout checklist

### Thursday night (prep, about 45 min)
1. **Power:** 4 × quality USB-C 5 V ≥ 1 A wall adapters (2 AirGuards, 2 mmWave). Use no PC USB
   ports or shared hubs, because the routers must stay on 24/7.
2. **Basement repeater:** order one Zigbee 3.0 repeating plug now if the hub is upstairs. It's
   cheap insurance for the three most important sensors. Return it if Saturday's check says it
   isn't needed.
3. **Hub:** back up the hub (Settings → Backup), then update the platform.
4. **Hub security:** turn on **Hub Login Security** (open roadmap task 6). The Maker API token
   keeps working. Check `/health` → `hvac.connected` afterwards.
5. **Zigbee channel:** Settings → Zigbee Details. Note the channel and compare it with the
   router's 2.4 GHz Wi-Fi channel. Use Zigbee 25 if Wi-Fi is on 1 or 6, and 15 if Wi-Fi is on 11.
   Change it **now**: with no Zigbee devices paired yet, it costs nothing. After Friday it means
   re-pairing.
6. **Drivers:** install through HPM before Friday:
   - the `kkossev` Tuya/Sonoff mmWave driver (for SNZB-06P24);
   - a Sonoff temperature/humidity driver with configurable reporting (for 02P/02WD, in case
     the built-in one hides attributes).
7. **Matter:** pick the phone ecosystem you'll commission with (Google Home or Apple Home).
   Make sure a 2.4 GHz SSID exists, client/AP isolation is off, and IPv6 and mDNS aren't blocked
   between the Wi-Fi and the hub's LAN.

### Friday
8. **Unbox and label.** Put a masking-tape label with its slug on each device. Fill in a sheet
   with: slug, model, Zigbee IEEE/MAC, Hubitat device ID (later), install time.
9. **Routers first.**
   1. Plug both `SNZB-06P24` in at their final spots, plus the repeater plug if you have it.
   2. Add Device → Zigbee. Pair one at a time, holding the button about 5 s until the LED blinks.
   3. Set the label, room and driver, then click **Configure**.
   4. Let the mesh settle for **20 minutes** before going on.
10. **Battery devices, in place, near to far.** Pair each at its final spot, starting closest to a
    router and ending with the basement leak sensors. For each one:
    1. pair it;
    2. set the label, room and driver;
    3. **Configure**, with a button press to wake it;
    4. watch for temperature/humidity/battery (or `water=dry`) within 2 minutes;
    5. move on.

    Nine devices take about 30 minutes.
11. **Matter AirGuards.**
    1. Power each one, commission it in the phone app, then use *Share / multi-admin → pairing code*.
    2. Hubitat: Add Device → Matter, and enter the code.
    3. Check that the device page shows PM2.5, PM10 (or CO2), temperature and humidity.
       **If the PM or CO2 attribute is missing,** stop there and note the driver and firmware.
       That's a known risk (open question 6), and they can stay in the phone app until it's solved.
    4. **CO2 forced calibration:** 15 min by an open window or outdoors, then follow Sonoff's
       calibration step if it offers one.
12. **Heiman C1-R.** Pull the battery tab, press test (it should sound loud), and mount it in the
    hallway outside the bedrooms. Write the activation date on it. Don't pair it to Hubitat.
13. **Hub leak rule.** Build it (Section 3.3), then **test each leak sensor with a wet paper
    towel**. The phone push should arrive within 10 s and repeat; drying it should send
    "cleared". *Don't go on until all three pass.*
14. **Maker API.**
    1. Add all 13 hub devices to the existing Maker API app.
    2. Set *"URL to send device events to by POST"* to `http://<pc>:<port>/hubitat/event?k=<key>`.
    3. Add the Windows Firewall rule.
    4. Check: `GET /devices/all` lists every new label.
15. **Jarvis.**
    1. Run the `.bat` that adds `HUBITAT_DEVICES` and `HUBITAT_LEAK_SENSORS` to `.env`.
    2. Restart `core_api` and `home` with the existing scripts.
    3. `/health` should show all 13 slugs with `last_seen` under 10 min.
16. **End-to-end tests.** Each should be in `events.db` and, where noted, in Discord.

    | Test | Expected |
    |---|---|
    | Hold a `*_th` sensor in your hand for 2 min | temperature rises in `zone_telemetry` (`source=push`) |
    | Breathe on the CO2 sensor | 1000 ppm or more, and a P2 (if outside quiet hours) |
    | Strike a match 1 m from the PM sensor, then blow it out | PM spike event (it may classify as "generic") |
    | Wet a leak probe | hub push, plus a Discord P0 within seconds; "dry" when it clears |
    | Walk into the den and sit still for 5 min | presence stays on, no dropouts |
    | Pull the PC's network for 10 min, then reconnect | the poll and backfill fill the gap, rows marked `poll`/`backfill` |
17. **Mesh health, at least 2 h after the last pairing (or Saturday morning).**
    1. Open `http://<hub>/hub/zigbee/getChildAndRouteInfo`, or Settings → Zigbee Details → route table.
    2. Every basement device should route through the repeater or a mmWave router with
       LQI ≥ about 150. Under about 100 means it's weak.
    3. If a leak sensor is weak or has missed a check-in: add or move the repeater plug, then pull
       that sensor's battery for 10 s so it rejoins through the better parent.
    4. Keep a screenshot as a baseline.

### Saturday (follow-up)
18. **Calibration.** Gather all 6 battery temperature/humidity sensors and the 2 AirGuards in one spot,
    away from vents and sun, for 2 h. Compute each one's offset from the median and write them
    to `TEMP_OFFSETS` and `HUMIDITY_OFFSETS`. That's task 13 step 1 without a separate
    hygrometer. Return them to their spots. Any that look orphaned after an hour get a 10 s
    battery pull.
19. **24 h review.** Check for staleness alerts, battery readings and false presence events.
    Check the den presence log against the times you know the dog was alone in there.

### Next week
20. The smoke/CO set arrives. Interconnect it with the C-1R as its manual describes, keeping it
    separate from Hubitat. If that hub offers a **local** read-only integration, it may later
    mirror alarms to Discord. It must never be in the alarm path.

---

## 5. Open questions (for you or Gemini)

1. **Hubitat:** model (C-7, C-8 or C-8 Pro), and which floor it's on. Matter needs a C-8 or
   newer, and the floor decides whether the basement repeater is essential.
2. **Floor plan:**
   - How many floors? Is the primary bedroom upstairs?
   - How many bedrooms and bathrooms are there?
   - Which rooms have the two fireplaces?
   - Where are the laundry and sump?
   - Are the boiler and water heater within about 1 m of each other?
3. **Pets:** how many cats and dogs, the dog's size, and do they nap in the den or office?
4. **Matter commissioning:** which phone ecosystem do you use (Google or Apple)?
5. **Next week's smoke/CO hub:** which model? That decides the interconnect and any read-only mirror.
6. **AirGuard firmware:** does Hubitat's generic Matter driver expose PM2.5, PM10 and CO2 for
   these models, or are there forum reports of missing clusters? If Gemini has seen order or
   support emails from Sonoff, the firmware version helps.
7. **Actuators:** is there a basement dehumidifier, and are the bathroom fans on smart switches?
   Each one turns a nudge into an automatic action.

---

## 6. Roadmap task write-ups (for `FEATURE_ROADMAP.md` in ai_engine)

### 36. Hubitat event push endpoint (M)
- **Goal:** sensor changes arrive in about 1 s instead of on the next poll.
- **Where:** `core/api` (new route `POST /hubitat/event`); new `core/hubitat_events.py` (parse,
  look up the slug, deadband, dispatch).
- **Steps:**
  1. Accept only from `HUBITAT_HOST` with `HUBITAT_PUSH_KEY`.
  2. Return 200 and enqueue.
  3. Drop unknown device IDs, logged once.
  4. Apply the deadband table.
  5. Hand every event, stored or not, to the rule dispatcher.
- **Done when:** a wet leak test reaches Discord in under 5 s. Tests cover a bad source or key,
  an unknown device, the deadband, and the 15-min keep-alive write.
- **Needs:** task 37; a firewall rule (owner `.bat`); restart of `core_api`.

### 37. Device registry and health (M)
- **Goal:** one place that knows every sensor, its room and whether it's alive.
- **Where:** new `core/devices.py`; tables `device_registry` and `device_health` (with `Retention`
  rules); `/health` section `devices`.
- **Steps:**
  1. Load `HUBITAT_DEVICES`.
  2. On every push or poll, update `last_seen` and `battery`.
  3. Set a staleness threshold per kind: `th` 3 h, `leak` 24 h, USB devices 30 min.
  4. Battery < 20 % is P1.
  5. Warn when a hub label doesn't match its slug.
- **Done when:** unplugging a mmWave produces one P1 after 30 min and a recovery message.

### 38. Air quality (M)
- **Goal:** turn PM and CO2 into the cooking, fire and ventilation nudges in rule 3.4, plus fire detection.
- **Where:** new `home/air_quality.py`; morning summary and weekly report lines.
- **Done when:** tests cover the spike classifier (fire vs cooking vs generic), the quiet-hours
  hold, and the overnight CO2 summary.

### 39. mmWave presence (M, after 18)
- **Goal:** room occupancy that holds on mmWave but starts only on human signals (rule 3.5).
- **Where:** new `home/room_occupancy.py`; uses Blink classifications from `perimeter/` through
  the status file (not by import, per the layout rule).
- **Done when:** a week of logs shows no occupancy that started from a pet-only event.
