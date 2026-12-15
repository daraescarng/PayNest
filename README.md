<p align="center"><img src="logo.png" width="96" alt="PayNest logo"></p>

# PayNest

**Shared bills. Simplified payments.**

A web and Android application for landlords, boarding house operators and tenants to organize rent, utilities and payment records.

[Live demo](https://shiftsync-65942.web.app) · [Host guide](documentation/host-guide.md) · [Tenant guide](documentation/tenant-guide.md)

## Web application

![Dashboard](screenshots/web/dashboard-light.jpg)

<details><summary>Dark mode and groups</summary>

![Dark mode](screenshots/web/dashboard-dark.jpg)
![Groups](screenshots/web/groups.jpg)

</details>

## Android application

<p align="center"><img src="screenshots/android/login-light.jpg" width="29%" alt="Login"> <img src="screenshots/android/dashboard.jpg" width="29%" alt="Dashboard"> <img src="screenshots/android/groups.jpg" width="29%" alt="Groups"></p>

<p align="center"><img src="screenshots/android/login-dark.jpg" width="29%" alt="Dark login"> <img src="screenshots/android/rent-billing.jpg" width="29%" alt="Rent billing"> <img src="screenshots/android/appearance.jpg" width="29%" alt="Appearance"></p>

## Features

| Host / landlord | Member / tenant |
| --- | --- |
| Create rental groups and invite tenants | Join groups with invitation codes |
| Create rent and utility bills | View assigned bills and balances |
| Monthly or twice-monthly rent schedules | View payment instructions |
| Configure GCash, bank and cash options | Submit payment records and proof |
| Review payment submissions | Track payment status and reminders |
| Send payment reminders | Manage personal notifications |

PayNest records and verifies payments; it does not directly transfer money.

## Technology stack

- HTML, CSS and JavaScript
- Firebase Authentication, Cloud Firestore and Firebase Hosting
- Cloudflare Workers and D1
- Capacitor and Firebase Cloud Messaging
- Progressive Web App (PWA)

## User documentation

- [Host / landlord walkthrough](documentation/host-guide.md)
- [Member / tenant walkthrough](documentation/tenant-guide.md)
- [Web screenshots](screenshots/web/)
- [Android screenshots](screenshots/android/)

## Access

Open the live demo in a web browser. An Android APK has been built for development testing; no APK is distributed through this repository.

## Project status

Pre-revenue project. Potential future work includes subscription plans, payment gateway integration and expanded reporting.

## Developer

**Dara San E. Arong** · [GitHub](https://github.com/daraescarng)

This repository is a public portfolio showcase. Application source code is maintained privately. Screenshots contain illustrative data and selected fields are masked for privacy.

© 2026 PayNest. All rights reserved.
