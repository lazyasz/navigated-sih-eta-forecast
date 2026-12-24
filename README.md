# NAVIGATED — Dynamic Coaching Train ETA Forecast

Prototype built for **Smart India Hackathon 2026** (Problem Statement `SIH26028`, Theme: Smart Automation).

## Overview

Static railway timetables and sparse station updates miss section-level delays such as winter fog, caution orders, signal aspects, and train bunching. NAVIGATED models a prototype workflow for dynamic coaching-train ETA forecasting with uncertainty ranges, serving two distinct user groups: passengers and section controllers.

> **Scope & attribution note:** This is a hackathon MVP prototype using simulated corridor data and heuristic/demo forecasts. Metrics shown inside the interface represent prototype scenarios, not production railway measurements. Implementation code reflects hackathon teamwork and assisted prototyping.

## Key Artifacts

- [Project Brief](docs/project-brief.md) — Problem framing, user personas, MVP scope boundaries, and hackathon retrospective.

## Included Modules

- **Passenger view:** Train selector, ETA display with confidence band, weather/fog advisories, and feeder/cab status indicators.
- **Section controller desk:** Corridor block visualizer, headway/bunching indicator, and delay hotspot summary.
- **Disruption sandbox:** Simulated scenario toggles (fog, track renewal caution order, loop blockage, signal failure) with time acceleration controls.
- **Model feedback panel:** Prototype tracking view illustrating forecast error over simulated updates.

## Repository Structure

```text
navigated-sih-eta-forecast/
├── backend/       Python server, simulated data, and forecast engine
├── docs/          Project brief and scoping notes
├── frontend/      Static HTML/CSS/JS interface and SVG assets
├── scripts/       Windows launcher scripts (start.bat, start.ps1)
└── run_app.py     Application entry point
```

## Local Setup (Reference)

```bash
python run_app.py
```

Windows helper scripts: `scripts/start.bat` or `scripts/start.ps1`.
