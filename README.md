# SafeCapture

**A programmable privacy layer for camera glasses.**

Describe in plain English what your camera should never capture. Test it. Then wear it.

> Built at XR Hack 2026 by Isha Seta, Ananth Narasimhan, and Anu Srinivasan. **Winning demo — live on Mentra Live glasses.**

---

## Inspiration

Camera glasses went mainstream faster than the rules around them. Meta sold more than seven million smart glasses in 2025, and IDC forecasts display-less glasses will reach 13.6 million units in 2026, growing to 27.3 million by 2030.

The people in front of those cameras never agreed to be filmed — and they know it:

- **72%** of Americans worry about being secretly recorded by camera-equipped wearables in public; only **20%** are confident they could recognize smart glasses
- Only **4%** of owners say they always tell nearby people when they are recording
- Two Harvard students built **I-XRAY** on Ray-Ban Meta glasses — automatically going from face, to name, to phone number, to home address

The world is reacting with bans:

- MSC Cruises and Royal Caribbean restrict smart glasses in public areas, restrooms, youth areas, and casinos
- Philadelphia's First Judicial District banned all smart glasses with recording capabilities from courthouses (effective 30 March 2026)
- In the UK, Soho House clubs, ATG Theatres, and JD Wetherspoon have banned filming with smart glasses

**Banning the device throws away everything good about it** — hands-free help for a nurse, a technician, a blind user. Warning lights don't work either, since only one in five people can recognize the glasses. We wanted the camera itself to respect people, so the glasses can stay on.

---

## The Insight: Everyone Wants Different Rules

Every person we showed this to wanted something different:

- A **vlogger** livestreaming their day wants bystanders and licence plates gone
- A **doctor** wants documents, X-rays and children's faces gone
- A **streamer** wants a drink brand they dislike covered up
- A **business owner** wants every face and screen blurred, except staff who opt in

The answer isn't one more fixed filter. It's a **programmable privacy layer**: one engine, with every rule written in plain English.

> *"Blur faces, but let people who show two peace signs unblur, so they can consent to be photographed."*

That sentence becomes a live profile on the glasses in about a second.

---

## What It Does

SafeCapture sits between the camera and everything after it — your screen, your recording, your livestream.

### Private by default
- Every face is blurred the moment it appears
- **Fail-closed**: lost objects stay blurred; the whole frame blurs during fast camera motion

### Consent by gesture
- ✌️✌️ and you're seen; 👎👎 and you disappear again
- Consent lives only in RAM for the session and is wiped on exit — only consenting people's face fingerprints are kept

### Rules anyone can write
- **Wearers** talk to their glasses: *"also blur screens"*, *"make it stronger"*, *"go back to default"* — a friendly voice confirms each change
- **Business owners** type a policy into the dashboard: *"Blur every face and every screen; staff show a thumbs-up to be seen"* — they see exactly what changed, field by field
- **Developers and AI agents** use the same five MCP tools: `list_capabilities`, `save_profile`, `test_profile`, `activate_profile`, `get_profile`

### Test before you trust
- One click (or one MCP call) runs a profile against synthetic moving-camera footage: slow pans, whip pans, zooms, and a 50-face crowd — no real person's video needed
- Results come back in plain English: *"Tested on 3 moving-camera clips (660 frames): nobody was wrongly unblurred, and a face was briefly not fully covered in 1.8% of frames, mostly during fast camera motion"*

---

## Architecture — Mentra Live (Winning Demo)

```
Claude / any MCP client · web dashboard · voice on the glasses · typing
                        │
                  MCP tools (one interface)
                        │
  profiles/*.yaml  (validated, tested, hot-reloaded in ~1 s)
                        │
  detect → track → consent memory → fail-closed blur   (privacy_filter/live.py)
                        │
  in: Mentra Live (USB), webcam, any stream    out: screen, recording
```

### Pipeline detail

```
Capture thread       reads every frame, stamps arrival time
         │
Perception thread    runs faces + hands concurrently on the newest frame
  ├─ FaceEngine      InsightFace buffalo_l
  │    ├─ SCRFD      face detection (aspect-preserving input, multiples of 32)
  │    └─ ArcFace    face embeddings — lazy, only for faces needing identity
  ├─ HandEngine      MediaPipe Gesture Recognizer — ✌️✌️ / 👎👎
  └─ ScreenDetector  YOLOv8n ONNX (COCO) — tv · laptop · cell phone
                     (only loaded when profile lists `screens`)
         │
Tracker + Consent    stable track IDs · IoU match · fail-closed hold
                     ✌️✌️ → consent in RAM · 👎👎 → revoke · wiped on exit
         │
Timeline buffer      `buffer_s` lookahead → smooth fail-closed blur
                     unperceived frames interpolated
         │
Render               pixelate · feather edges · debug panel
         │
Screen / Recording (H.264 VideoToolbox) / RTMP out
```

### Component table

| Component | Technology |
|---|---|
| Face detection | InsightFace SCRFD (`buffalo_l` det_model) |
| Face identity | InsightFace ArcFace (`buffalo_l` recognition) |
| Gesture consent | MediaPipe Gesture Recognizer |
| Screen / object blur | YOLOv8n ONNX — COCO (tv, laptop, cell phone) |
| Rules engine | YAML profiles, validated and hot-reloaded in ~1 s |
| MCP interface | 5 tools: `list_capabilities`, `save_profile`, `test_profile`, `activate_profile`, `get_profile` |
| Voice (glasses) | Glasses mic → local Whisper → Claude + MCP → live profile switch in ~1 s |
| Dashboard | `gui/` — profiles, plain-English rule editor, test results, start/stop, record & photo |
| Evaluation | Synthetic moving-camera clips scored for missed faces and false unblurs |
| Recording | Hardware H.264 (VideoToolbox) straight to disk, ~45 MB/min |

---

## Real Scenarios

- **Hospitals** — a nurse wears AI glasses for hands-free guidance; patient faces, charts and monitors are removed before anything is saved
- **Field work** — a technician's site-walk footage becomes an inspection report without customers' screens, whiteboards, or employees in it
- **Public life** — a creator streams a city walk, and every passer-by is blurred unless they flash ✌️✌️
- **Families and schools** — a parent records a school event while other children's faces stay protected
- **Venues** — a club, theatre, or cruise line could require a SafeCapture policy instead of a ban

---

## Quick Start (macOS, Apple Silicon)

Requires Python 3.12, ffmpeg, and Claude Code (for the plain-English and voice paths).

```bash
# 1. Set up environment
python3.12 -m venv .venv
.venv/bin/pip install opencv-python mediapipe onnxruntime insightface \
    pyyaml "mcp>=2" faster-whisper sounddevice pytest

# 2. Run synthetic evaluation (confirms everything works, no camera needed)
.venv/bin/python -m eval synth

# 3. Register the MCP server with Claude
claude mcp add privacy-filter -- "$PWD/.venv/bin/python" -m privacy_filter.mcp_server

# 4. Launch — dashboard + glasses view + voice tool
./start.sh
```

- `./demo.sh [usb|webcam|glasses|clip]` — runs just the glasses view (picks "Mentra Camera" by name)
- `.venv/bin/python -m pytest -q tests` — unit tests
- `.venv/bin/python -m eval.live_eval` — score the live pipeline on synthetic clips

See `DEMO.md` for the full demo flow and Q&A, `SETUP.md` for a one-command Mac setup, `VISION.md` for where this goes.

---

## Accomplishments

- **Test before you trust** — any rule runs on synthetic footage in seconds, with zero people wrongly unblurred in every test run, explained in plain English
- **Anyone can write a privacy rule** — a spoken sentence, a typed sentence, or one MCP call becomes a live tested rule on the glasses in about a second
- **Glasses to screen in ~1 second** at a steady 30 fps
- **Crowd-proof** — a 50-face synthetic crowd went from leaking on every frame to leaking on 2–3 frames
- **One engine, four ways in** — Claude, any MCP client, the dashboard, and voice — all through the same five tools

---

## What's Next

- **New detectors as new rules** — licence plates, documents, X-rays, brand logos: anyone can write them
- **Fleet-wide policies** — an organisation pushes one profile to every pair of glasses it manages
- **More devices** — Ray-Ban Meta, headsets, webcams, and livestream servers, all with the same profile
- **3D object persistence** — track objects in AR world space across frames
- **Pixel-precise masking** — relay-side Otsu masking already prototyped; promotes from box-level to contour-level blur
- **WebRTC streaming** — replace MJPEG with WebRTC for sub-100 ms latency

---

## Third-Party Model Licenses

- `models/yolov8n.onnx`: Ultralytics YOLOv8 — **AGPL-3.0**
- `models/gesture_recognizer.task`: Google MediaPipe — Apache-2.0
- InsightFace `buffalo_l` (SCRFD + ArcFace): downloaded on first run — **non-commercial research use** (not bundled)
- faster-whisper `base.en`: downloaded on first run — MIT

---

## Quest 3 Prototype

A parallel Unity prototype was built for **Meta Quest 3** using on-device ML (Unity Sentis) and the same relay server. It is preserved on the [`Production/SafeCapture_V1_Quest`](../../tree/Production/SafeCapture_V1_Quest) branch.

| Layer | Technology |
|---|---|
| Engine | Unity 6000.0.55 + Meta XR SDK |
| On-device inference | Unity Sentis — YOLOv8n ONNX (80 COCO classes) |
| Cloud verification | Meta SAM 3.1 open-vocabulary detection |
| Voice ASR | Meta Muse `muse-voice-transcribe-1.0` via relay |
| Voice NLP | On-device parser — 7 mask verbs, 7 unmask verbs, greedy COCO label match |
| Streaming | MJPEG over HTTP |
| Privacy encoding | Pre-encode pixelation on `NativeArray<byte>` before JPEG |

The relay server in `relay/` is shared between both platforms — it handles Meta SAM 3.1 detection and Muse voice transcription for the Quest prototype.

---

## License

MIT License — Copyright (c) 2026 Isha Seta, Ananth Narasimhan, and Anu Srinivasan. See [LICENSE](LICENSE).

---

## Sources

- [Meta sold seven million smart glasses — Heise](https://www.heise.de)
- [Smart glasses forecast 2026–2030 — IDC](https://www.idc.com)
- [Security.org: 2026 Smart Glasses Market Report](https://www.security.org)
- [ConsumerAffairs: survey on secret recording](https://www.consumeraffairs.com)
- [I-XRAY facial recognition on Meta glasses — 404 Media](https://404media.co)
- [Royal Caribbean smart glasses ban](https://www.royalcaribbeanblog.com)
- [Philadelphia courthouse ban](https://www.courts.phila.gov)
- [UK venues ban Meta glasses — The Guardian via Freevacy](https://freevacy.com)
- [Smart glasses and healthcare privacy — Becker's](https://www.beckershospitalreview.com)
