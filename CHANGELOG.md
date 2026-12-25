# BibleCaster Desktop — Release Notes

Official release notes and updates for **BibleCaster Desktop**.

## v1.0.0-beta.6 — 2026-12-25 (BETA)
**BibleCaster 1.0.0-beta.6 - Presentations Theme Studio, Isolated Information Browser & Security Hardening**

Adds separate Scripture vs. Notes/Presentations Theme Studio with Sermon Studio graphics, isolated native Information Browser, localized scripture book references, exact broadcast/email feature deep links, All-Pages Guided Tour v2, and native Tauri capability & updater security hardening.

### What’s New
- Separate Scripture and Notes/Presentations Theme Studio with built-in Sermon Studio default background graphics and granular booth lock controls
- Native isolated multi-webview Information Browser for card adverts and linked ministry resources
- Exact in-app deep linking from Broadcasts & Update Emails straight to Presentations Theme Studio, Output Routing, Audio Sources, AI Settings, and Connection Locks
- All-Pages Guided Tour Hub with Section/Group vs. Per-Button descriptions across every console

### Improvements
- Preserved canonical scripture lookup while rendering localized book names cleanly across all projection outputs
- Eliminated duplicate list pointers on projected sermon slides for uniform Pulpit formatting
- HD video & multi-slide In-App Broadcast showcase modal support

### Bug Fixes
- Fixed missing default graphics in BibleCaster Presentations studio
- Fixed tour card overlap and prevented scroll hijacking inside embedded demo frames

### Security & Reliability
- Restricted Tauri 2 capability grants explicitly to trusted internal webviews (isolating external information-content child webviews from app IPC)
- Enforced HTTPS-only redirect protocol policies (--proto =https --proto-redir =https) and trusted release host allowlists on desktop update downloads

---

## v1.0.0-beta.5 — 2026-12-12 (BETA)
**BibleCaster 1.0.0-beta.2 — Native AudioBridge LAN, NDI® 6 Audio & Live Synced Help**

Receive AudioBridge LAN streams and NDI® 6 audio directly into BibleCaster’s offline AI Mic Input with zero virtual audio drivers, plus built-in IP audio transmission and a cloud-synced Help Center.

### Improvements
- Improved performance
- App stability is increased by at least 30%

---

## v1.0.0-beta.2 — 2026-12-02 (BETA)
**BibleCaster 1.0.0-beta.2 — Native AudioBridge LAN, NDI® 6 Audio & Live Synced Help**

Receive AudioBridge LAN streams and NDI® 6 audio directly into BibleCaster’s offline AI Mic Input with zero virtual audio drivers, plus built-in IP audio transmission and a cloud-synced Help Center.

### What’s New
- Native AudioBridge LAN receiver (UDP 5516 discovery & ABR1 stream with Room PIN encryption) directly inside AI Mic Input
- Native NDI® 6 audio-only receive for pulling speech straight from OBS, vMix, or AudioBridge
- Built-in IP Audio Transmitter in Audio Settings to share local mic or Windows desktop audio across your church LAN
- Offline-first BibleCaster Help Center (F1 / Help menu) with automatic online sync for Admin help updates

### Improvements
- Moved version badges cleanly into the native window titlebar for an uncluttered projection console
- Upgraded audio input to support network-only audio ingest without opening a physical microphone

---

## v1.0.0-beta.1 — 2026-12-01 (BETA)
**BibleCaster Daylight Launch & Sanctuary Sync**

Initial public release of BibleCaster Desktop with BibleCaster Daylight UI, offline Whisper C++ speech verse detection, multi-screen projection, and Church Centre pairing.

### What’s New
- BibleCaster Daylight white & sky-blue theme with responsive studio layout
- Multi-display projector & stage outputs with HiDPI screen identification
- Church Centre 6-digit booth pairing & selective sermon package sync
- Offline Whisper voice-activated Scripture lookup pipeline
- Faster scripture search indexing and instant lower-third transitions
- Unified Sermon Studio Account login flow

---

## v1.0.0 BETA.1 — 2026-11-27 (BETA)
**BibleCaster Daylight Launch & Sanctuary Sync**

Initial public release of BibleCaster Desktop with BibleCaster Daylight UI, offline Whisper C++ speech verse detection, multi-screen projection, and Church Centre pairing.

### What’s New
- BibleCaster Daylight white & sky-blue theme with responsive studio layout
- Multi-display projector & stage outputs with HiDPI screen identification
- Church Centre 6-digit booth pairing & selective sermon package sync
- Offline Whisper voice-activated Scripture lookup pipeline
- Faster scripture search indexing and instant lower-third transitions
- Unified Sermon Studio Account login flow

---

## v1.0.0 beta.1 — 2026-11-27 (BETA)
**BibleCaster Daylight Launch & Sanctuary Sync**

Initial public release of BibleCaster Desktop with BibleCaster Daylight UI, offline Whisper C++ speech verse detection, multi-screen projection, and Church Centre pairing.

### What’s New
- BibleCaster Daylight white & sky-blue theme with responsive studio layout
- Multi-display projector & stage outputs with HiDPI screen identification
- Church Centre 6-digit booth pairing & selective sermon package sync
- Offline Whisper voice-activated Scripture lookup pipeline
- Faster scripture search indexing and instant lower-third transitions
- Unified Sermon Studio Account login flow

---

## v1.0.0 — 2026-11-27 (BETA)
**BibleCaster Daylight Launch & Sanctuary Sync**

Initial public release of BibleCaster Desktop with BibleCaster Daylight UI, offline Whisper C++ speech verse detection, multi-screen projection, and Church Centre pairing.

### What’s New
- BibleCaster Daylight white & sky-blue theme with responsive studio layout
- Multi-display projector & stage outputs with HiDPI screen identification
- Church Centre 6-digit booth pairing & selective sermon package sync
- Offline Whisper voice-activated Scripture lookup pipeline

### Improvements
- Faster scripture search indexing and instant lower-third transitions
- Unified Sermon Studio Account login flow

### Bug Fixes
- Multi-monitor display bounds alignment on scaled Windows displays

### Security & Reliability
- PKCE-hardened OAuth2 desktop sign-in and scoped device refresh tokens

---
