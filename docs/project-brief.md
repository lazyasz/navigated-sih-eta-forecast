# Project Brief: NAVIGATED (`SIH26028`)

## Context

- **Event:** Smart India Hackathon 2026
- **Problem Statement:** `SIH26028` — Dynamic Forecast of ETA for Coaching Trains
- **Category:** Software (Smart Automation)

## Problem Statement

Passengers and railway controllers rely on periodic station updates and linear timetable extrapolation. When localized disruptions occur—such as basin fog, speed restrictions, or headway congestion—arrival estimates lag behind reality.

## Target Users & Core Needs

| User Group | Primary Question | MVP Surface |
| :--- | :--- | :--- |
| Passengers | *When will my train actually arrive, and how confident is that estimate?* | Live train selector, ETA with uncertainty band, fog/weather advisory |
| Section Controllers | *Where are delays building up, and which trains are bunching?* | Corridor schematic view, hotspot bars, disruption simulation sandbox |

## MVP Scope Decisions

- **In scope (hackathon demo):** Simulated corridor telemetry, two focused interfaces (passenger + controller), interactive disruption scenarios, and clear visual communication of uncertainty bands.
- **Out of scope (deferred past MVP):** Live railway telemetry feeds, authentication/role management, real-world model calibration on historical Indian Railways logs, and production deployment.

## Retrospective

- **What worked:** Separating the passenger and controller views clarified what information each stakeholder actually needed during demo walkthroughs.
- **What I would improve:** Validate ETA uncertainty messaging directly with domain users and clearly label simulated data earlier in the UI and documentation so reviewers never confuse demo numbers with live benchmarks.
