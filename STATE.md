# STATE.md - Home Assistant Instance Snapshot

Point-in-time inventory of this Home Assistant instance. Not auto-loaded into context — read this file only when you need a quick orientation, and never trust it over a live MCP query. Counts and lists here can drift the moment someone adds/renames/removes something through the UI; if you're about to act on an entity/automation, verify it exists via `ha_search` / `ha_get_state` / `ha_get_entity` first.

> **Maintenance:** After making changes to the HA setup (automations, helpers, integrations, areas, etc.), update this file to reflect the current state.

## Overview

- **Entities:** 554
- **Devices:** ~118
- **Integrations:** ~38
- **Areas:** 14
- **Automations:** 68

## Areas/Rooms

### House
- Living Room
- Kitchen
- Dining Room
- Bedroom
- Bathroom
- Toilet
- Study
- Entry
- Hallway
- Spare Room
- Backyard
- Man Cave

### Garage/External
- Garage
- Front Yard

### Disabled Hue Group Entities

All 16 known Hue group entities have been disabled (registry-level, `disabled_by: user`): `light.kitchen`, `light.living_room`, `light.living_room_2`, `light.dining_room`, `light.bathroom`, `light.hallway`, `light.man_cave`, `light.entry`, `light.study`, `light.toilet`, `light.garage`, `light.zone_hallway`, `light.zone_kitchen`, `light.zone_living_area`, `light.backyard`, `light.front_yard`. See "Hue Groups" in `GOTCHAS.md` for the policy. Automations that previously targeted these groups were rewired to target the individual member lights directly. The hallway Room device's sibling entities `binary_sensor.hallway_motion` and `sensor.hallway_illuminance` (bundled alongside `light.hallway` on the same Hue Room virtual device, unused by any automation) were also disabled for the same reason — the real hallway motion/illuminance sensing comes from the standalone `binary_sensor.hallway_sensor_1_motion` device instead.

## Key Integrations

| Integration | Devices | Purpose |
|-------------|---------|---------|
| Philips Hue | 65 | Lighting (bulbs, light strips, motion sensors) |
| Google Cast | 9 | Media/speakers, TTS announcements |
| Unifi Protect | 5 | Security cameras, smart detection |
| IKEA Dirigera | 2 hubs | Door/window sensors, smart plugs (Man Cave hub: `01KHQ3FME5ERP02BKGF5M6KTHV`; Garage hub: `01KA77PTGFNGJ8PZWGQMSA2821`) |
| Sensibo | 3 | Climate control (AC units) |
| OpenGarage | 2 | Garage door control |
| Mobile App | - | Presence detection, notifications |
| Meater | - | Cooking probe |
| LIFX | - | Additional smart lighting |
| SolarEdge | - | Solar energy monitoring |
| Watchman | - | Automation entity/action validation |
| Google Calendar | - | Calendar integration |
| Spotify | - | Music playback control; entity `media_player.spotify_1123932196` |

### Remote Access (since 2026-12-16)

- **Path:** Cloudflare → Cloudflare Tunnel (cloudflared on the k8s cluster) → k8s Service → `192.168.1.99:8123`. Managed in the ops-homelab repo (issue #32).
- **Trusted proxies:** the k8s nodes `192.168.1.101`–`.103` (set in the HA UI); `ip_ban_enabled` with `login_attempts_threshold: 5`.
- **URLs:** external is the primary user's `home.` subdomain; internal is `http://192.168.1.99:8123`.
- **Home Assistant Link (Nabu Casa):** subscription removed, logged out. Remote UI, Google Assistant, cloud STT/TTS and cloud backups no longer work.
- **Backups:** daily automatic backups to local + Cloudflare R2 (`home-assistant-backups`), all apps included, encrypted. R2 keeps 7, local keeps 3. A full restore of an R2 backup was tested on 2026-12-16.
- **Apps:** ESPHome Device Builder, Network UPS Tools, Home Assistant MCP Server (`81f33d0f_ha_mcp`, port 9583), File editor.

## Automation Categories

### Room (32 automations)
Automations scoped to a single room, named by trigger:
- **Garage:** Open, Close, Override On/Off (push notifications → `/house-state`), Scanned, Auto disable override when doors close, Left Doors Open Too Long (push notification → `/house-state`), No Motion With Override Enabled (push notification → `/house-state`)
- **Man Cave:** Open, Scanned, Temperature Check (push notification with AC action buttons → `/house-state`), AC Prompt Response (push notification → `/house-state`), Sim Rig On, Sim Rig Off, Do Not Disturb Auto Off (turns `input_boolean.man_cave_do_not_disturb` off when man cave mode turns off or after 1 hour)
- **Kitchen:** Motion, Light Bar On With No Motion, Light Bar Turned Off
- **Living Room:** TV On, TV Off, TV CEC Off
- **Dining Room:** Coffee Machine On, Coffee Machine Off, Coffee machine left on Reminder, Coffee Machine ready, Turn off coffee machine via Notification
- **Front Yard:** Motion Lights
- **Backyard:** Motion Lights, Motion: Turn on kitchen when man cave is on
- **Front Door:** Holiday Lights On, Holiday Lights Off, Holiday Timer Started
- **Entry:** Motion
- **Hallway:** Motion Lights

> Note: `Garage override: On` / `Garage override: Off` use the prefix "Garage override:" rather than "Garage:" — flagged in ISSUES.md.

### Routine (8 automations)
Time-based or scheduled whole-house behaviors:
- `Routine: Morning` - Wake time triggers (lights, coffee machine, dehumidifier)
- `Routine: Dusk` - Sunset outdoor lights
- `Routine: Bedtime` - Nightly turn-off routine
- `Routine: Outdoor Lights Off` - 11 PM outdoor lights off
- `Routine: Holiday Lights` - Random light simulation for occupancy while away
- `Routine: Holiday Lights Off` - Turn off simulation lights at bedtime
- `Routine: Man Cave Dusk Adjust` - Adjust man cave lights to evening color temp at sunset
- `Routine: Update Available` (`automation.alert_update_available`) - Weekly digest of available HA updates (Monday 7am, or on leaving home on Monday)

### Mode (9 automations)
State toggles affecting multiple systems:
- `Mode: Driving On` / `Mode: Driving Off` - In-car mode with lighting changes
- `Mode: Movie On` - Cinema lighting scene
- `Mode: Entertainment On` - Dining entertainment scene
- `Mode: Entertainment Arm` (`automation.mode_entertainment_arm`) - Arms/prepares entertainment mode
- `Mode: Holiday On` - Vacation mode with security checks, garage closure, AC/coffee shutdown; push notifications (security warning, garage failure, confirmation) → `/house-state`
- `Mode: Holiday Off` - Welcome home scene with climate control; push notification → `/house-state`
- `Mode: Man Cave On` / `Mode: Man Cave Off` - Man cave active state toggle

### Presence (9 automations)
Triggered by people's location:
- `Presence: Everyone Left` - Away mode activation; push notification → `/house-state`
- `Presence: AC Off Response` (`automation.presence_ac_off_response`) - Handles notification action response to turn off AC when away mode activates
- `Presence: Someone Arrives` - Away mode deactivation; push notification → `/house-state`
- `Presence: Ben Arrives Android Auto` - Garage door auto-open; push notification → `/house-state`
- `Presence: Carol Leaves Castle Hill` - Push notification → `/map`
- `Presence: Carol at Driveway` - TTS announcement
- `Presence: Both at Sydney Airport` - Holiday mode prompt with action buttons → `/house-state`
- `Presence: Both at Changi Airport` - Holiday mode auto-enable
- `Presence: Arrival Lights` - Turn on lights when arriving home after dusk

### Alert (8 automations)
Notifications, warnings, reminders:
- `Alert: Doorbell Ring` - TTS + chime
- `Alert: Battery Low` - Low battery notifications (blueprint-managed)
- `Alert: Shopping List Reminder` - Shopping zone notification
- `Alert: Meater 20min Remaining` - Cooking timer TTS to Man Cave + Kitchen speakers
- `Alert: Meater Cook Started` - Notification when a Meater cook begins
- `Alert: Meater Estimated Time Available` - Notification once Meater estimates a finish time
- `Alert: Holiday Door Opened` - Push notification when doors open while on holiday → `/house-state`
- `Alert: Holiday Light On` - Push notification when lights turn on unexpectedly while on holiday → `/house-state`

> Note: Garage and coffee machine alerts were renamed to use room prefixes (Garage:/Dining Room:) and are now listed under Room automations.
>
> Note: Man Cave On/Off automations are in Mode category (`Mode: Man Cave On` / `Mode: Man Cave Off`). Room count reflects this.
>
> Note: All push notifications to `notify.mobile_app_ben_s_pixel_pro` include `clickAction: "/house-state"` unless otherwise noted above.

### System (2 automations)
HA internals:
- `System: Set Theme` - Startup theme configuration
- `System: IKEA Hub Auto-Restart` - Automatic restart of the IKEA Dirigera hub(s)

> Categorized total: 32+8+9+9+8+2 = 68 live automations.

## Helpers & Toggles

### Input Booleans (Modes)
- `input_boolean.holiday_mode` - Away/vacation mode
- `input_boolean.holiday_lights_active` - Tracks when holiday lights automation is controlling lights
- `input_boolean.using_garage_override` - Manual garage control
- `input_boolean.man_cave` - Man cave active state
- `input_boolean.man_cave_do_not_disturb` - Silences announcements on the man cave speaker (filtered in `script.announce_speaker`; direct-TTS automations check it). Auto-off after 1 hour or when man cave mode turns off
- `input_boolean.driving_mode` - In-car mode
- `input_boolean.away_mode` - Away from home
- `input_boolean.bed_time` - Bedtime mode active
- `input_boolean.entertainment_mode` - Entertainment mode active
- `input_boolean.ben_s_ipad_in_use` - Tracks whether the iPad is in use

### Light Groups
- `light.kitchen_lights` - Groups the 4 kitchen downlights; used on dashboard cards needing single-entity whole-room control (replaces the disabled `light.kitchen` Hue group)
- `light.living_room_lights` - Groups `light.living_room_main`/`light.living_room_lamp`; same purpose (replaces the disabled `light.living_room` Hue group)

### Input Numbers
- Speaker volumes (per room/device)
- Outdoor brightness levels
- Temperature comfort thresholds

### Input Texts
- `input_text.announcement_state` - Serialised JSON of speaker state before TTS announcements (vol, playing, content_id, content_type). Written by `script.announce_speaker` for reliable volume/playback restore.

### Input DateTimes
- `input_datetime.wake_time` - Morning routine trigger (friendly name: "Time: Wake Time")
- `input_datetime.bed_time` - Bedtime routine trigger (friendly name: "Time: Bedtime")
- `input_datetime.bed_time_today` - Today's dynamic bed time override

## Sensors

### Motion Sensors (11 total)
- **Hue Motion Sensors:** Kitchen, Man Cave, Outdoor areas
- **IKEA:** `binary_sensor.kitchen_motion` → "Kitchen Motion Sensor" (IKEA Dirigera)
- **Camera-based:** Unifi Protect smart detection (driveway, front door)
- **Entry Porch:** `binary_sensor.outdoor_sensor_motion` → "Entry Porch Sensor Motion" (previously "Landing sensor")

### Door/Window Sensors
- Kitchen door sensor (IKEA)
- Front door sensor (IKEA)

### Temperature & Illuminance
- Kitchen
- Man Cave
- Outdoor areas

### Smart Detection (Unifi Cameras)
- Person detection
- Vehicle detection
- Animal detection
- Smoke detection
- CO detection

## Dashboards

| Title | URL Path | Purpose |
|-------|----------|---------|
| House | `/house-state` | Primary dashboard — used as `clickAction` in all mobile notifications |
| Map | `/map` | Person/device location tracking |

House views: Home, Living, Kitchen (`/house-state/kitchen`: area card, kitchen lights, light bar, Meater probe), People, Security, Garage, Man Cave, Utilities.

## Key Devices

- **Main TV:** `media_player.living_room_tv_2_2` ("Living Room Sony TV", Sony BRAVIA 4K AE2) — used by `Living Room: TV On`/`Off`. State `unavailable` reflects the TV being powered off, not a missing/broken entity. The Sony goes `unavailable` → `off` on its own many times a day while in standby, so a real power-on is `off` → `idle`/`playing`; `Living Room: TV On` triggers on `media_player.turned_on`, which skips the standby changes.
- **Soundbar:** `media_player.living_room_sound_bar` ("Living Room Sound Bar Media Player", Bose Soundbar 700 via the Bose integration) — the TV On automation turns it on, resets `select.living_room_sound_bar_cec_settings` to `cec_active` (the Bose app's "Default"/on CEC setting; the other options are unlabelled `option2`–`option7`), and switches its source to `TV`; `Living Room: TV CEC Off` sets CEC to `cec_inactive` after a real TV power-off. The Sony's Cast entity also shows `off` when an app closes with the TV still on, so a real power-off is recognised by `off` followed by `unavailable` (~6s later). The soundbar's old Google Cast device ("Living Room", `media_player.living_room`) is disabled (`disabled_by: user`) as no longer in use; don't re-enable it.
