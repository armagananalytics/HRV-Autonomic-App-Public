# HRV Autonomic App

An Android app (Turkish/English) that turns a **Polar H10** chest strap into a personal heart rate variability (HRV) tracker. It was built for personal use out of dissatisfaction with existing apps, and aims to be transparent about what it measures and how.

> **Disclaimer:** HRV Autonomic is a wellness and self-tracking tool. It is not a medical device and must not be used for diagnosis or treatment. SAI, PAI, AHS and the sleep/breathing estimates are experimental and not clinically validated.

## Purpose

- See your autonomic state in real time, without an account or a cloud service.
- Track HRV trends over days and weeks instead of relying on a single reading.
- Keep full control of your data: raw recordings can be exported as CSV/ZIP.

## How it works

1. Connect a Polar H10 over Bluetooth Low Energy (Android 10+).
2. The app reads heart rate and beat-to-beat (RR) intervals, cleans artifacts, and computes metrics over a rolling window of the last ~6 minutes.
3. Choose an activity (e.g. sitting, desk work, sleep) while recording.
4. When you end the session, save it. The session summary, raw HR/RR data and a second-by-second metric time series are stored on your device.
5. Home-screen charts show today and 7/14/30/90-day averages, weighted by session length and recency.

## What it analyzes

| Area | Details |
|---|---|
| Live heart rate | Current HR, session duration, sensor battery |
| Time-domain HRV | SDNN, RMSSD, lnRMSSD, age-based lnRMSSD reference |
| Experimental autonomic indices | SAI, PAI and a combined AHS score (0-100) with plain-language guidance |
| Breathing | Experimental RSA-based breathing-rate estimate; guided breathing exercises with audio cues |
| Energy | Estimated calories from heart rate, with a 24-hour daily estimate |
| Sleep | Experimental sleep-session epoch analysis |
| Long-term history | Weighted daily averages with an adjustable half-life |
| Integrations | Optional Health Connect export; CSV and detailed ZIP export |

## Benefits

- Spot recovery trends and decide when to train hard, rest, or do breathing work.
- Compare how different activities and days affect your HRV.
- Practice paced breathing with live feedback.
- Analyze your own data in Excel, Python or R using the exported raw files.
- No login, no ads, data stays on your phone unless you export it.

## Tech stack

Kotlin, Jetpack Compose, Polar BLE SDK, Android Health Connect, DataStore, Google Play Billing.


