# WhoIsCam 🛡️🎥

**Turn any $25 RTSP camera into a local Face + Back-View Outfit Recognition & Two-Way Voice Door Concierge.**  
*100% Local Inference • No Coral TPU • No GPU • No Frigate Required • Runs on Raspberry Pi 5 & Mini PCs*

[![Home Assistant Add-on](https://img.shields.io/badge/Home%20Assistant-Add--on-41BDF5?logo=homeassistant&logoColor=white)](#installation-home-assistant-os)
[![Docker Ready](https://img.shields.io/badge/Docker-amd64%20%7C%20arm64-2496ED?logo=docker&logoColor=white)](#installation-standalone-docker)
[![Website](https://img.shields.io/badge/Website-WhoIsCam-1f6feb)](https://gunerii55-ui.github.io/)
[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fgunerii55-ui%2FWhoIsCam%2Fmain%2Fblueprints%2Fwhoiscam_exit_concierge.yaml)

![WhoIsCam Camera Studio — Tapo C222 Mirror Mask & Exit Arrow](https://gunerii55-ui.github.io/whoiscam-demo.gif)

---

### 18-Second Raspberry Pi 5 Demo (YouTube Shorts)

[![Watch WhoIsCam Back-View ReID on YouTube Shorts](https://img.youtube.com/vi/VHCPhmMm6TY/hqdefault.jpg)](https://www.youtube.com/shorts/VHCPhmMm6TY)

> **Watch in 18s:** [Face AI fails from behind—so my Pi 5 memorizes your OUTFIT (@LocalHomeStudio)](https://www.youtube.com/shorts/VHCPhmMm6TY)

## Why WhoIsCam?

Most smart home camera setups force a painful choice: pay forever for cloud subscriptions that upload indoor footage to third-party servers, or maintain a heavy 3-container stack (`Frigate` + `Double Take` + `CompreFace` + hardware Coral TPU) that **still fails whenever someone walks toward the door with their back turned to the camera**.

**WhoIsCam solves hallway and entryway reality in one lightweight container:**

1. **Recognizes You Even From Behind (16-Hour Daily Outfit ReID):** When WhoIsCam sees your face (`YuNet + Consensus SFace`), it automatically locks onto your spatial upper/lower outfit signature (`40-D HSV/LAB + height ratio`). Later, when you walk toward the front door with your back turned, it still knows **who** is leaving.
2. **Speaks Only When Needed (Two-Way Voice Concierge + Acoustic DSP):** Leaving the house while the stove is on, your phone was left on the charger, or a family member left an exit note? WhoIsCam speaks directly through your camera's built-in speaker (Tapo, Reolink, ONVIF backchannel via embedded `go2rtc`) using a hardware EQ filter (`250Hz highpass + 3kHz presence + compressor`) that eliminates muddy micro-speaker distortion. Silent during normal indoor movement.
3. **Visual Mirror & Exclusion Masking + Single-Arrow Exit Vector:** Draw ignore boxes over hallway mirrors/TVs and drag one arrow toward your door—works with any camera mounting angle.
4. **Google Photos–Style `WhoIs` Active Learning Queue:** Blurry, motion-smeared, and reflection frames are rejected automatically; clean unknown faces land in a 1-click enrollment queue.
5. **Zero SD-Card Wear (`/dev/shm` RAM Clips):** Event MP4 clips are written directly to a bounded RAM ring buffer (`0 bytes` written to your Raspberry Pi SD card or SSD) and delivered on demand via Web UI or Telegram.

![Standard Face AI vs. WhoIsCam Back-View Outfit Recognition](https://gunerii55-ui.github.io/whoiscam-comparison-hero.png)

---


### 1-Click Home Assistant Blueprint (`blueprints/whoiscam_exit_concierge.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fgunerii55-ui%2FWhoIsCam%2Fmain%2Fblueprints%2Fwhoiscam_exit_concierge.yaml)

Drop-in Home Assistant automation that checks stoves, balcony doors, or smart plugs whenever WhoIsCam detects someone approaching the front exit (including 16h back-view outfit ReID).

## Compatible Cameras & Hardware

| Category | Supported Setup |
| :--- | :--- |
| **Cameras (RTSP / ONVIF)** | TP-Link Tapo (C200, C210, C220, C222, C310, etc.), Reolink, Hikvision, Dahua, Amcrest, and any standard RTSP/ONVIF camera |
| **Two-Way Voice Backchannel** | Cameras supporting ONVIF/Tapo/Reolink two-way audio via embedded `go2rtc` |
| **Compute Hardware** | Raspberry Pi 5 (`arm64`), Raspberry Pi 4, Intel N100 / Mini PCs, Linux x86_64 NAS — **no Coral TPU or GPU required** |
| **Deployment** | Home Assistant OS App (Add-on) with native Ingress sidebar UI, or standalone Docker Compose |

---

## Free vs. Pro

WhoIsCam's core engine runs **100% locally on your own hardware** with zero cloud video uploads.

| Capability | Community (Free Forever) | WhoIsCam Pro |
| :--- | :---: | :---: |
| Local CPU Face Recognition (`YuNet + Consensus SFace`) | ✅ | ✅ |
| Visual Mirror Masking & Exit Vector Canvas | ✅ | ✅ |
| `WhoIs` Active Enrollment Queue & HA Sensor State | ✅ | ✅ |
| Enrolled Cameras | Up to **1** | **Unlimited** |
| Enrolled Person Profiles | Up to **3** | **Unlimited** |
| **16-Hour Back-View Daily Outfit ReID** | ✅ (1 cam) | ✅ (Unlimited) |
| **Two-Way Camera Speaker Exit Reminders & Concierge** | — | ✅ |
| **Child Leaving Alone Instant Video Alert** | — | ✅ |
| **Zero-SD-Wear RAM MP4 Clips & Telegram Delivery** | — | ✅ |

**Get WhoIsCam Pro:** [$49 Lifetime License (100% offline forever)](https://gunerii.gumroad.com/l/whoiscam-pro) • [$4.99/mo Subscription](https://gunerii.gumroad.com/l/whoiscam-monthly) • [Official Website](https://gunerii55-ui.github.io/)

---

## Installation (Home Assistant OS)

[![Open your Home Assistant instance and show the add app repository dialog with a pre-filled URL.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fgunerii55-ui%2Fwhoiscam)

Or add manually in **Settings → Apps (formerly Add-ons) → Install app → ⋮ (Top Right) → Repositories**:
1. Paste:
   ```text
   https://github.com/gunerii55-ui/whoiscam
   ```
2. Install **WhoIsCam**, click **Start**, and enable **Show in sidebar**.

---

## Installation (Standalone Docker)

Works on any Linux Mini PC, NAS, or Raspberry Pi (`amd64` / `arm64`):

```bash
curl -fsSL https://raw.githubusercontent.com/gunerii55-ui/whoiscam/main/docker-compose.yml -o docker-compose.yml
docker compose up -d
```

Open `http://<your-server-ip>:8099` to launch the visual setup wizard.


> **[Pi 5 & Docker Sizing Calculator](https://gunerii55-ui.github.io/calculator.html)** — Estimate Raspberry Pi 5 / Pi 4 / N100 CPU, RAM & `/dev/shm` buffer and generate a matched `docker-compose.yml`.

