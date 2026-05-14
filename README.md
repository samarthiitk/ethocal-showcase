# EthoCal

EthoCal is an Android nutrition and lifestyle tracker built to make daily food logging, progress tracking, and habit awareness easier. It combines meal logging, barcode scanning, text and voice quick logging, Health Connect step sync, tracker summaries, and an EthoScore progress system inside a modern Jetpack Compose app.

> Source code is private while the product is under active development. This public repository is a project showcase for recruiters, reviewers, and portfolio visitors.

## Demo

Demo video: coming soon

The screenshots below use product screens only. Profile and account screenshots with personal health or account data are intentionally excluded from this public showcase.

Suggested demo flow:

1. Open dashboard and show calories, macros, EthoScore, and daily trackers.
2. Add a food manually or from the food database.
3. Use text quick-log, for example `Add 2 bananas to lunch`.
4. Scan a barcode to add packaged food.
5. Open insights/history to show weekly progress.
6. Show profile, privacy, and Health Connect step sync.

## Problem

Food tracking apps often ask users to enter too much detail manually. This makes logging inconsistent, especially for common foods, packaged foods, and quick meals. Users also need more than calorie totals: they need daily context, macro awareness, habit tracking, and simple feedback that explains whether they are moving in the right direction.

## Solution

EthoCal focuses on fast logging and clear feedback:

- Quick add for common foods and recent foods
- Text and voice logging for natural phrases
- Barcode scanning for packaged food
- Daily dashboard for calories, macros, workouts, water, sleep, weight, and steps
- EthoScore to summarize nutrition alignment
- Weekly and monthly insights for trend awareness

## Features

- Google sign-in
- Guided onboarding for profile, goals, activity, diet preferences, and nutrition targets
- Dashboard with calories, remaining calories, macros, EthoScore, meals, and tracker summaries
- Food database search
- Manual custom food creation
- Recent foods and quick-add defaults
- Text quick-log for natural food commands
- Voice-assisted food logging using Android speech recognition
- Barcode scanner using CameraX and ML Kit
- Workout, weight, water, sleep, and step tracking
- Optional Health Connect step sync
- Weekly and monthly insight screens
- Daily history by date
- Profile editing, privacy information, feedback flow, logout, and account deletion

## Tech Stack

Android:

- Kotlin
- Jetpack Compose
- Material 3
- Android ViewModel
- Retrofit
- OkHttp
- Gson
- CameraX
- ML Kit Barcode Scanning
- Android Health Connect
- Android Credential Manager / Google ID

Backend:

- FastAPI
- PostgreSQL
- SQLAlchemy
- Google authentication verification
- Render deployment
- External food data integrations

## Architecture

```text
Android app
  -> Retrofit API client
  -> FastAPI backend
  -> PostgreSQL database
  -> External food data sources
```

The Android app does not store backend secrets or provider keys. Sensitive integrations are handled on the backend.

```mermaid
flowchart LR
    A["Android app<br/>Kotlin + Compose"] --> B["Retrofit + OkHttp"]
    B --> C["FastAPI backend"]
    C --> D["PostgreSQL"]
    C --> E["Food data APIs"]
    A --> F["CameraX + ML Kit<br/>Barcode scanning"]
    A --> G["Health Connect<br/>Steps"]
```

## Key Screens

<table>
  <tr>
    <td><img src="assets/screenshots/01-dashboard-status.jpeg" alt="Dashboard status screen" width="220" /></td>
    <td><img src="assets/screenshots/02-dashboard-meals.jpeg" alt="Dashboard meals screen" width="220" /></td>
    <td><img src="assets/screenshots/03-add-smart-log.jpeg" alt="Smart food logging screen" width="220" /></td>
    <td><img src="assets/screenshots/04-add-food-search.jpeg" alt="Food search screen" width="220" /></td>
  </tr>
  <tr>
    <td align="center"><strong>Dashboard Status</strong></td>
    <td align="center"><strong>Meal Overview</strong></td>
    <td align="center"><strong>Text Logging</strong></td>
    <td align="center"><strong>Food Search</strong></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/05-ethoscore-detail.jpeg" alt="EthoScore detail modal" width="220" /></td>
    <td><img src="assets/screenshots/06-insights-weekly.jpeg" alt="Weekly insights screen" width="220" /></td>
    <td><img src="assets/screenshots/07-insights-ethoscore.jpeg" alt="Weekly EthoScore chart" width="220" /></td>
    <td><img src="assets/screenshots/08-about.jpeg" alt="About and legal screen" width="220" /></td>
  </tr>
  <tr>
    <td align="center"><strong>EthoScore Detail</strong></td>
    <td align="center"><strong>Weekly Insights</strong></td>
    <td align="center"><strong>EthoScore Trends</strong></td>
    <td align="center"><strong>About & Legal</strong></td>
  </tr>
</table>

## Security And Privacy

Security decisions:

- No backend secrets in Android source code
- No database URLs in the Android app
- No provider API keys in the Android app
- Authorization header redacted from debug network logs
- HTTP logging disabled for release builds
- Backend owns authentication, rate limiting, validation, and sensitive integrations
- Android source repository is private while the app is under active development

Ignored from source control:

```text
local.properties
app/build/
build/
.gradle/
.idea/
.kotlin/
*.apk
*.aab
*.jks
*.keystore
key.properties
.env
.env.*
```

## Engineering Highlights

- Cache-first dashboard loading so saved data can render while fresh data loads
- Dedicated API layer with typed Retrofit request and response models
- Clean ViewModel state management for dashboard, add flow, history, profile, trackers, and smart logging
- On-device barcode detection with CameraX image analysis and ML Kit
- Optional Health Connect step syncing with permission rationale support
- Backend-driven smart food resolution so unknown foods can be searched, saved, and logged without exposing keys in Android

## Current Status

EthoCal is under active development.

Completed:

- Android app foundation
- Authentication flow
- Dashboard
- Meal logging
- Smart text/voice food logging
- Barcode scanning
- Trackers
- Insights/history
- Backend API integration
- Private Android source repository
- Backend deployment workflow

In progress / planned:

- Polished demo video
- Final screenshot set
- Public landing/showcase page
- Production release hardening
- Play Store preparation

## Resume Summary

Built EthoCal, an Android nutrition and lifestyle tracker using Kotlin, Jetpack Compose, FastAPI, PostgreSQL, CameraX, ML Kit, and Health Connect. Implemented food logging, barcode scanning, voice/text quick logging, EthoScore insights, secure backend authentication, rate limiting, input validation, and cache-first dashboard loading.

## Repository Notes

This repository is intentionally documentation-only. It does not include:

- Android source code
- Backend source code
- APK/AAB files
- API keys
- Signing keys
- Environment variables
- Private credentials

Source code is available privately on request.
