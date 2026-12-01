# ESP32 Face-Tracking Turret

A tiny 3D-printed pan-tilt "robot eye" that streams live video over Wi-Fi and turns to keep a face centered in frame.

![Turret powered on next to the ESP32 dev board on a breadboard](images/turret-powered-on.webp)

An **ESP32-CAM** streams MJPEG video to your browser and runs face detection on the frames. It sends the face's offset from center over **ESP-NOW** to an **ESP32-WROOM**, which drives two **SG90 servos** (pan + tilt) to re-center it.

Part security camera, part robotics demo, part "why is my desk staring at me?"

📖 **Full build guide:** [ESP32 Turret: Face Tracking + Live Wi-Fi Stream on Instructables](https://www.instructables.com/ESP32-Turret-Face-Tracking-Live-Wi-Fi-Stream/): 

**13,610 views · 103 favorites ·⭐ Featured**

## On Instructables

![Instructables header showing 13,610 views, 103 favorites, 8 comments and a Featured badge](images/instructables-stats-2026-11-30.png)

| 👁️ Views | ❤️ Favorites | 💬 Comments | Status |
|---|---|---|---|
| **13,610** | **103** | **8** | ⭐ Featured |

- Published December 30, 2025, in Circuits → Cameras
- Entered in the **Make it Spin** Engineering Student Contest

<sub>Snapshot taken November 30, 2026. Live numbers are on the [Instructables page](https://www.instructables.com/ESP32-Turret-Face-Tracking-Live-Wi-Fi-Stream/).</sub>

## Why I Built It

I built this for the Autodesk Instructables **"Make it Spin!"** contest as an experiment in combining embedded control, computer vision, mechanical design, and wireless video streaming. The turret's whole job is spinning: sweeping left and right while streaming video like a tiny Wi-Fi periscope.

## What It Does

- Streams live camera video to any browser over Wi-Fi
- Detects a face and computes its offset from the center of the frame
- Sends that offset wirelessly (ESP-NOW) to a second ESP32
- Drives a two-axis pan/tilt mechanism with proportional control and smoothing
- Mirrors the pan axis so it tracks correctly when facing you

## How It Works

```
┌──────────────────────┐   ESP-NOW (ex, ey, found)   ┌──────────────────────┐
│ ESP32-CAM            │ ──────────────────────────▶ │ ESP32-WROOM          │
│ • MJPEG stream (web) │          ~20 Hz             │ • P-control + smooth │
│ • Face detection     │                             │ • PWM → 2× SG90      │
└──────────────────────┘                             └──────────────────────┘
          │
          ▼
   Browser: http://<CAM-IP>/
```

1. The ESP32-CAM captures frames at QQVGA (160×120) for speed and runs face detection a few times per second.
2. It computes the face's error from the image center: `ex = faceX − centerX`, `ey = faceY − centerY`, and zeroes out tiny errors with a deadband to cut jitter.
3. It sends `ex`, `ey`, and `found` to the WROOM over ESP-NOW at 20 Hz.
4. The WROOM moves each servo toward `angle − Kp × error`, then smooths the motion so it looks robotic instead of twitchy.

## Build

| Fusion 360 design | Assembled turret |
|---|---|
| ![Fusion 360 render of the pan-tilt mount](images/fusion360-render.webp) | ![Assembled turret wired to a breadboard](images/turret-assembled.webp) |

The mount is modular and mostly press-fit:

- The pan SG90 sits in the base, with its double horn locked into the base for the pan axis
- A second SG90 rides on the pan platform for tilt
- The camera mount attaches to the tilt servo's single horn
- The ESP32-CAM slides into its mount with no screws

I designed it in **Autodesk Fusion 360** around reference CAD models of the SG90 and ESP32-CAM from Autodesk's community library, so the electronics fit without hot glue.

### 3D Printing

STL files are in [`hardware/stl/`](hardware/stl):

| File | Part |
|---|---|
| `base.stl` | Base with pan servo pocket |
| `pan-platform.stl` | Pan platform that holds the tilt servo |
| `tilt-platform.stl` | Tilt bracket / ESP32-CAM mount |

Recommended settings (PLA, Ultimaker Cura):

- 0.2 mm layer height
- 15-25% infill
- Supports only where needed (I used three)

### Assembly

1. Install the pan SG90 into the base.
2. Attach the pan platform to the pan servo.
3. Install the tilt SG90 into the tilt bracket.
4. Attach the camera mount to the tilt servo's single horn.
5. Slide the ESP32-CAM into the camera mount.
6. Check that the camera can tilt through its full range without hitting the frame.
7. Route the wires back to the breadboard (tape helps keep them out of the way).

> **Tip:** Before powering anything, gently rotate both axes through their full range by hand to make sure nothing binds.

## Hardware

| Qty | Part |
|---|---|
| 1 | ESP32-CAM (AI Thinker) + MB programmer board |
| 1 | ESP32 dev board (ESP32-WROOM) |
| 2 | SG90 9g micro servos (+ the screws that come with them) |
| 2 | Micro-USB cables |
| 8 | Jumper wires |
| — | Breadboard, PLA filament |

## Wiring

> **Power rules:** SG90s need **5 V**. ESP32 logic is **3.3 V**. **All grounds must be common.**

| From | To |
|---|---|
| Servo red (both) | 5 V supply |
| Servo brown/black (both) | GND (shared with the ESP32) |
| Pan servo signal | ESP32-WROOM **GPIO 25** |
| Tilt servo signal | ESP32-WROOM **GPIO 26** |
| ESP32-CAM | Powered from its MB board (USB) or a 5 V input |

## Software

| Sketch | Board | Arduino core |
|---|---|---|
| [`src/esp32-cam-sender`](src/esp32-cam-sender/esp32-cam-sender.ino) | AI Thinker ESP32-CAM | **esp32 by Espressif 1.0.6** |
| [`src/esp32-wroom-turret`](src/esp32-wroom-turret/esp32-wroom-turret.ino) | Your ESP32-WROOM dev board | **esp32 by Espressif 3.x** |

The two sketches need **different** ESP32 core versions. The camera sketch uses the legacy `fd_forward.h` face detector, which was removed after 1.0.6. The turret sketch uses the core 3.x `ledcAttach` and ESP-NOW callback APIs. Switch versions in **Tools → Board → Boards Manager** between uploads.

### Setup

1. **Flash the turret (WROOM)** with core 3.x. Set `ssid` and `password` first. Open the Serial Monitor (115200 baud) and copy the `WROOM MAC:` it prints.
2. **Flash the camera (ESP32-CAM)** with core 1.0.6. Set `ssid`, `password`, and paste the WROOM's MAC into `receiverMac[]`.
3. Put both boards on the **same 2.4 GHz hotspot**. This keeps them on the same Wi-Fi channel, which ESP-NOW needs.
4. Open the ESP32-CAM's Serial Monitor. You should see:
   ```
   IP: 192.168.x.x
   Wi-Fi Channel: N
   ```
5. Go to `http://<CAM-IP>/` in a browser to see the stream and live tracking status.

| URL | What you get |
|---|---|
| `http://<CAM-IP>/` | Live video + tracking status |
| `http://<CAM-IP>/stream` | Raw MJPEG stream |
| `http://<CAM-IP>/status` | JSON: `found`, `ex`, `ey`, rates, Wi-Fi channel (handy for debugging) |

> Face detection runs inside the stream handler, so the turret only tracks while a browser has the stream open.

### Tuning

| Setting | Sketch | Default | Effect |
|---|---|---|---|
| `Kp` | turret | `0.06` | Higher = faster response, lower = calmer |
| `smooth` | turret | `0.35` | 0-1, higher = snappier motion |
| `deadband` | both | `6` px | Ignore small errors to reduce jitter |
| `invertTilt` | turret | `false` | Flip if tilt moves the wrong way |
| `JPEG_QUALITY_NUM` | camera | `22` | Lower = fewer compression artifacts (18-28 is a good range) |
| `DETECT_EVERY_MS` | camera | `250` | Face detection interval (200-400) |
| `SEND_EVERY_MS` | camera | `50` | ESP-NOW send interval (20 Hz) |

## Troubleshooting

**The turret doesn't move at all**
- Check servo power: SG90s need a real 5 V supply with enough current.
- Check common ground: servo GND and ESP32 GND must be connected.
- Make sure both boards are on the same hotspot (same channel).
- Make sure `receiverMac[]` in the camera sketch matches the WROOM's MAC.

**The stream works, but `found` stays 0**
- Add more light.
- Move closer to the camera.
- Lower `JPEG_QUALITY_NUM` (try `18`).
- Confirm `mtmn_config.min_face = 40;` is set (important at QQVGA).

**It tracks but jitters**
- Increase `deadband` to `10`.
- Reduce `Kp` to `0.04`.
- Increase `smooth` to `0.45`.

## Repository Layout

```
.
├── hardware/stl/            # 3D-printable parts
├── images/                  # Photos and CAD render
└── src/
    ├── esp32-cam-sender/    # Camera: stream + face detection + ESP-NOW sender
    └── esp32-wroom-turret/  # Turret: ESP-NOW receiver + servo control
```

## Next Version Ideas

- "Search mode" that scans until it finds a face
- Battery power for fully wireless operation
- Better cable routing
- PID control for smoother motion
- A "privacy mode" switch

## What I Learned

- Embedded camera streaming
- Servo control
- Mechanical iteration
- Integration of software, electronics, and CAD
- Designing 3D-printed parts around real hardware

## License

© 2025-2026 gcorica. All rights reserved.

This repository is shared for viewing only. No license is granted to copy, modify, or redistribute the code, CAD files, or images without permission.
