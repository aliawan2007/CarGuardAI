# 🚗 CarGuardAI — AI That Sits in Every Car

CarGuardAI is an AI safety companion for every car. It watches the driver and the road, and helps stop the accident before the car hits.

## The problem
Drivers fall asleep, get distracted, or react too late. One second of sleep can end lives.

## What CarGuardAI does
- **Driver watch:** detects sleep, drowsiness, eyes closing, head dropping
- **360° awareness:** sensors/cameras see front, behind, and sides — everyone around the car
- **Early warning:** alerts driver before danger becomes impact
- **Automatic braking:** if driver does not react / is asleep, applies brakes automatically to stop or reduce crash
- **Every car:** designed to sit in every car, not only expensive cars

## Status
🚧 Early project. Part of Ali's defender family: AegisAI protects people digitally, TruthAlert protects truth, CarGuardAI protects lives on the road.

## Roadmap
- [ ] Driver sleep/fatigue detection
- [ ] 360° sensor/camera awareness
- [ ] Danger prediction before impact
- [ ] Warning system for driver
- [ ] Automatic emergency braking logic
- [ ] Affordable kit for ordinary cars

## Stack
Python · AI/Computer Vision · Sensors · Embedded/ESP32 · Automotive safety

> Stop the accident before the car hits.

## Demo notes — after TruthAlert

- **Order:** show the TruthAlert demo first; CarGuardAI is the next demo after TruthAlert.
- **Phone-camera demo:** use a phone camera facing the driver to demonstrate fatigue detection — for example eyes closing, repeated blinking, yawning, or head dropping — and trigger a clear **fatigue alert** (sound/on-screen warning telling the driver to stop and rest).
- **No auto-brake demo:** automatic braking is part of the longer-term vision/roadmap only. It is **not** demonstrated, connected, or claimed in the phone-camera demo, and the demo must not be presented as controlling the car.
- **Safe demo setup:** run it parked or with a passenger operating the phone; never have the driver hold or interact with the phone while driving. The alert supports the driver — it does not replace stopping to rest.


## Phone-camera demo — built

The CarGuardAI phone-camera demo is built. It is a detection-and-alert demo only.

- **Parked/passenger safety gate:** the demo must be started only while parked, or operated by a passenger. The driver must never hold or operate the phone while driving.
- **Live camera:** uses the phone camera facing the driver for live fatigue monitoring during the demo.
- **Fatigue score (0–100):** combines eye, head, and yawn signals — such as eyes closing, head dropping, and yawning — into a single fatigue score from 0 to 100.
- **WAKE UP alarm:** when fatigue is detected, a flashing **WAKE UP** alarm triggers with sound, vibration, and voice alert.
- **Event log:** records demo events, such as fatigue detections and alerts, so what happened can be reviewed afterwards.
- **Simulate buttons:** built-in simulate buttons let you trigger fatigue scenarios on demand to demonstrate the score and alarm without waiting for real drowsiness.
- **Detection + alert only — no auto-brake:** this demo detects fatigue and alerts only. It does **not** brake, steer, or control the car. Automatic braking remains part of the longer-term vision/roadmap only and is not part of this demo.
