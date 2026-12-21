# Visakan

**Travel ideas and a visa-readiness check for Indonesian passport holders.** Pick a destination from the recommendations, see distance, costs and restrictions on an interactive globe, then check how ready your profile is before paying a visa fee.

**Try it: [visakan-eta.vercel.app](https://visakan-eta.vercel.app)**

A Flutter app for Android, iOS and the web. The source code lives in a private repository; this repository is the showcase.

![Visakan promo](assets/promo.gif)

## Features

- **Travel recommendations.** Boarding-pass style cards for Malaysia, Thailand, Singapore, Türkiye, Japan, South Korea, Australia, the Schengen area, the UK and the United States. Filter by visa-free, interest (nature, cities, food, history, shopping) and a 5-day budget.
- **Destination details.** Best time to go, estimated return airfare and daily costs, visa status for an Indonesian passport with a link to the official site, places worth visiting, and local rules and restrictions.
- **Globe Insight.** Spin and zoom the globe, with countries coloured by visa status. Tap a country to see distance from Jakarta, flight time, costs and restrictions (for example, processed meat into Japan).
- **193 countries with 3D visa cards.** The Countries tab lists every UN member except Indonesia, plus the Vatican, with search and filters (easy, online application, visa required). Each country has a visa card that tilts and shimmers with the cursor or finger, like a holographic laminate.
- **Open or not, in both directions.** Entry status for Indonesians going there and for that country's citizens coming to Indonesia, with length of stay and any Indonesian government travel advisory (for example Afghanistan, Yemen, Syria).
- **Flight routes with transfers.** Sample routes from Jakarta through major hubs, for example CGK to Frankfurt via Kuala Lumpur, with distance, estimated time and the airlines on each leg. On the globe, tap any country to open its card.
- **Visa-readiness check.** Five steps: destination and passport, finances, ties to Indonesia, travel history and documents. The result is a 0–100 score, a breakdown per factor and the three things most worth improving.
- **Result history** is kept on the device, without storing salary or balances.

The score is a heuristic for profile readiness, not an embassy formula and not a chance of approval, and the app says so on the result page. Visa and cost data were checked as of December 2026. The status of the 193 countries comes from Wikipedia as of 12 December 2026 (CC BY-SA 4.0). Routes are built from the OpenFlights route map (ODbL), which has not been updated since 2014, so they illustrate options rather than schedules.

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshots

Taken from the release web build. The interface is in Indonesian.

**Desktop**

| | |
|---|---|
| ![](assets/screenshots/d-1-home.png) | ![](assets/screenshots/d-2-dest.png) |
| ![](assets/screenshots/d-3-insight.png) | ![](assets/screenshots/d-4-sheet.png) |
| ![](assets/screenshots/d-5-check2.png) | ![](assets/screenshots/d-6-result.png) |
| ![](assets/screenshots/d-8-negara.png) | ![](assets/screenshots/d-7-kartu.png) |

**Phone**

| | | |
|---|---|---|
| ![](assets/screenshots/m-1-home.png) | ![](assets/screenshots/m-2-dest.png) | ![](assets/screenshots/m-3-insight.png) |
| ![](assets/screenshots/m-5-check2.png) | ![](assets/screenshots/m-6-result.png) | ![](assets/screenshots/m-10-globe.png) |
| ![](assets/screenshots/m-7-negara.png) | ![](assets/screenshots/m-8-kartu.png) | ![](assets/screenshots/m-9-rute.png) |

## Built with

Flutter, Dart, a custom orthographic globe projection with country shapes from Natural Earth, Material 3, and the Familjen Grotesk typeface (SIL OFL). Visa data from Wikipedia via Riedel-David/Visa-requirements, routes from OpenFlights with shortest-path search, country names from Unicode CLDR. 23 unit and widget tests.

## Status

Version 1.1.0 · Android, iOS, Web
