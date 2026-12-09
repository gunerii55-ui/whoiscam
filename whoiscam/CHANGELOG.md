# Changelog

## 0.1.4 (2026-12-09)
- **16-Hour Back-View Outfit ReID is now FREE forever in Community Edition** (1 camera, 3 person profiles) so anyone on a Raspberry Pi or mini PC can test full hallway entry + back-view exit recognition out of the box with no paywall and no Coral TPU.
- Added animated pipeline walkthrough demo (`whoiscam-demo.gif`), Tapo/Reolink/ONVIF compatibility matrix, and full SEO/OpenGraph metadata.

## 0.1.3 (2026-12-03)
- Camera Setup Wizard now automatically populates low-CPU substreams (`stream2` for Tapo, `h264Preview_01_sub` for Reolink) alongside the main stream, cutting Raspberry Pi 5 CPU load during motion polling with zero extra configuration.

## 0.1.2 (2026-12-02)
- Switched Pro commercial licensing to native Gumroad License Verification API (`api.gumroad.com/v2/licenses/verify`) with 3-device household seat tracking, refund/chargeback enforcement, and 100% offline HMAC-sealed Lifetime guarantee.
- Updated official website (`https://gunerii55-ui.github.io/`) with one-step Gumroad overlay checkout (`gumroad.js`) and bumped static cache-busting assets to `v0.1.2`.

## 0.1.1 (2026-12-01)
- UniFi/Linear minimalist redesign with single-row sticky glass header, custom drag-and-drop photo dropzones, face avatars, and synchronized darkened spotlight walkthrough tour.
- Auto browser language detection (`en`/`tr`) with zero-flash English default and full TR/EN parity.
- Tapo & Reolink brand setup wizard, in-place Camera Edit (`PATCH` zones / password-preserving `PUT`), and zero plaintext RTSP password leaks.
- 10-second `ntfy.sh` / Webhook push notifications + Test Alert button + granular Notification Rules (Stranger, Child/Protected Alone Exit, Family Activity).
- Inline MP4 Event Clip modal player, date/camera/search history filter, `Protected / Elderly` role, `Stranger` voice warning target, 3/7/30-day retention & clear data, native delete confirmation dialogs, and Free tier expanded to **3 Person Profiles** + 100% offline lifetime Pro guarantee.

## 0.1.0 (2026-11-26)
- Initial release of WhoIsCam Home Assistant Add-on & Standalone Docker Engine.
- Local CPU-only YuNet + Consensus SFace 128-D face recognition (zero Coral TPU or GPU required).
- 40-D Spatial HSV/LAB 16-hour Daily Outfit Re-Identification (recognizes family members walking away with their back turned).
- Interactive Canvas Zone Editor: visual Door ROI, Mirror/Reflection Exclusion masks, and arbitrary-angle Exit Direction vector.
- Active `WhoIs` Review Queue with strict blur, eye-geometry, and dominance filtering.
- Zero-SD-Wear `/dev/shm` RAM FIFO MP4 event clip recorder.
- Two-Way Camera Speaker Concierge with mandatory hardware acoustic EQ (`highpass + presence boost + compressor`) for crystal-clear intercom speech on small camera speakers.
