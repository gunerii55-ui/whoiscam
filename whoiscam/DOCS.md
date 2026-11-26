# WhoIsCam — Configuration & Quickstart Guide

WhoIsCam turns ordinary budget RTSP/ONVIF IP cameras (Tapo C200/C210/C222, Reolink, Amcrest, Dahua, Hikvision) into a **100% local, Coral-TPU-free Identity & Two-Way Voice Door Concierge**.

## 3-Minute Setup

1. Start the **WhoIsCam** add-on and click **Open Web UI** (or click **WhoIsCam** in your Home Assistant sidebar).
2. **Add Camera:** Paste your camera's RTSP stream URL (e.g., `rtsp://user:pass@192.168.1.20:554/stream1`).
3. **Draw Zones Visually:**
   - **Door / Threshold Box (Green):** Where people enter or exit.
   - **Mirror / Ignore Box (Gray):** Mask hallway mirrors, TV screens, or OSD timestamps so reflections never cause false alerts.
   - **Exit Arrow (Amber):** Drag a single arrow showing which walking direction means *"Leaving Home"*.
4. **Train via WhoIs Queue:** Walk past the camera once, open the **WhoIs Queue** tab, and assign your name with one click. WhoIsCam automatically learns your face **and** refreshes your daily outfit signature so it recognizes you even from behind!

## Home Assistant Entities Published Automatically

For each camera `<slug>`, WhoIsCam updates native Home Assistant state via the Supervisor API:
- `sensor.whoiscam_<slug>_last_person` — Name of the recognized person (`Stranger` or `Uncertain` when unmatched), plus attributes: `direction` (`entry` / `exit`), `confidence`, `method` (`sface` / `reid_appearance`), `clip_id`, and `updated_at`.

## Triggering Instant Analysis from a Door Contact Sensor

For sub-second exit reminders when your physical door contact sensor opens, add a Home Assistant `rest_command` or webhook automation calling:
`POST http://<host>:8099/api/events/trigger` with `{"camera_id": "<id>", "event_type": "door_open"}`.
