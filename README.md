# Mindblown - Daily Curiosity

**Status:** Initializing...
**Platform:** iOS 17+ (SwiftUI)
**Data Source:** Exa.ai (Verified Facts)

## Core Concept
A "No-Nonsense" daily knowledge widget. You open it, you get one mind-blowing, verified fact. No login, no social feed, no clutter.

## Features
1.  **The "Daily Fact":**
    *   Large typography, high-contrast design.
    *   Source verification link (via Exa).
2.  **Location Context:**
    *   "Did you know?" based on current GPS (e.g., "You are standing 5km from a hidden bunker...").
    *   Requires `CoreLocation`.
3.  **Home Screen Widget:**
    *   Simple daily fact view.
4.  **Monetization (IAP):**
    *   Free: 1 Global Fact/Day.
    *   Pro ($2.99/mo): "Location Facts" + Archive Access + Widgets.

## Tech Stack Details
*   **iOS:** SwiftUI, WidgetKit, CoreLocation.
*   **Data Pipeline:**
    *   Cron job (on server) calls Exa to fetch/verify trending science/history facts.
    *   App fetches JSON from simple endpoint.
*   **Design:** "Swiss Style" typography (Helvetica/San Francisco), bold colors.

## Zero Friction
*   NO Onboarding.
*   NO Sign-up.
*   Immediate value on launch.
