<div align="center">
  <img src="docs/images/hero-banner.png" alt="BRI Merchant EDC Banner" width="100%" />

  <br />
  <br />

  <p>
    <img src="https://img.shields.io/badge/Showcase-Public%20Portfolio-0051A0?style=for-the-badge" alt="Public Portfolio Showcase" />
    <img src="https://img.shields.io/badge/Source%20Code-Private%20Repository-C61818?style=for-the-badge&logo=github&logoColor=white" alt="Private Repository" />
    <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform Android" />
    <img src="https://img.shields.io/badge/Kotlin-1.8.0-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 1.8.0" />
    <img src="https://img.shields.io/badge/Min%20SDK-23-0051A0?style=for-the-badge" alt="Min SDK 23" />
    <img src="https://img.shields.io/badge/Target%20SDK-33-1078CA?style=for-the-badge" alt="Target SDK 33" />
    <img src="https://img.shields.io/badge/DI-Dagger%20Hilt-2496ED?style=for-the-badge" alt="Dagger Hilt" />
    <img src="https://img.shields.io/badge/Version-E2025.1.1.0-F37021?style=for-the-badge" alt="Version E2025.1.1.0" />
  </p>

  <p>
    <strong>Enterprise Android Electronic Data Capture (EDC) POS Application for Bank BRI Merchants</strong>
  </p>
</div>

> [!NOTE]
> **Portfolio Showcase Notice:** The full source code for **BRI Merchant EDC** resides in a private enterprise repository due to confidentiality and security policies. This public repository serves as an architectural, feature, and UI/UX showcase.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [App Screenshots](#app-screenshots)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Build Flavors & Environments](#build-flavors--environments)
- [Engineering Highlights](#engineering-highlights)

---

## Overview

**BRI Merchant EDC** (`id.co.bri.edc`) is an Android-based Point-of-Sale (POS) and Electronic Data Capture (EDC) terminal application built for **Bank Rakyat Indonesia (BRI)** merchants. It powers day-to-day cashier operations on specialized Android EDC hardware, integrating card readers (chip/swipe/contactless), QRIS generation & NFC tap, thermal receipt printers, digital signature pads, and background terminal heartbeat telemetry.

---

## Key Features

| Category | Capabilities |
| :--- | :--- |
| **Card Payments** | **Sale Card** (Dip/Swipe/Contactless), **Manual Key-In** with card expiry validation, **Card Verification** & release, **Sale Completion**, and **Fare / Non-Fare** transactions |
| **QRIS & Contactless** | Dynamic **QRIS** generation with live countdown timer, **QRIS Tap** (NFC/contactless reader), and real-time transaction status polling |
| **Installments** | Multi-plan & multi-tenor **Installment** selection with confirmation flow and itemized receipt breakdown |
| **Transaction Management** | **Refund & Void** workflows with confirmation dialogs, **Settlement** preview & batch processing, and filterable **Transaction History** |
| **Receipts & Printing** | Digital **Transaction Receipt** view, thermal printer integration (`pvslib` POS SDK), out-of-paper handling animation, and **Reprint** support |
| **Reports** | Detailed & summary **Merchant Reports** with preview screens before thermal printing |
| **Security & Telemetry** | **TrustKit** SSL pinning, **EncryptedSharedPreferences**, custom secure PIN keyboard (`CustomSecurePinKeyboard`), and periodic **Heartbeat** health reporting via WorkManager (`:heartbeat` module) |

---

## App Screenshots

> High-fidelity UI illustrations modeled directly from the project's XML layouts and BRI design system.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/screen-splash.png" alt="Splash Screen" width="240" />
      <br />
      <strong>Splash Screen</strong>
      <br />
      <sub>Branded BRI onboarding &amp; terminal initialization</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/screen-home.png" alt="Home Dashboard" width="240" />
      <br />
      <strong>Home Dashboard</strong>
      <br />
      <sub>Quick nominal input, payment shortcuts, settlement &amp; terminal info</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/screen-menu.png" alt="All Menu" width="240" />
      <br />
      <strong>All Menu</strong>
      <br />
      <sub>Categorized payments, transaction management &amp; reports</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/screen-qris.png" alt="QRIS Payment" width="240" />
      <br />
      <strong>QRIS Payment</strong>
      <br />
      <sub>Dynamic QRIS with GPN badge, NMID/TID &amp; countdown timer</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/screen-card-sale.png" alt="Card Sale Form" width="240" />
      <br />
      <strong>Card Sale Form</strong>
      <br />
      <sub>Masked card banner, amount input &amp; custom numeric keypad</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/screen-receipt.png" alt="Digital Receipt" width="240" />
      <br />
      <strong>Digital Receipt</strong>
      <br />
      <sub>Itemized customer/transaction details &amp; thermal print action</sub>
    </td>
  </tr>
</table>

---

## Architecture

The project follows **Clean Architecture** combined with **MVVM** across a multi-module Gradle setup:

- **`:app`** — Presentation layer (`Activity`, `Fragment`, `ViewModel`, custom POS views), domain `UseCases`, `Repository` implementations, local Room persistence, Retrofit APIs, and POS hardware SDK wrappers.
- **`:heartbeat`** — Dedicated library module responsible for collecting terminal diagnostics and scheduling periodic background heartbeat syncs via `WorkManager` + `HiltWorker`.

```mermaid
flowchart LR
    UI["UI Layer<br/>(Activities, Fragments, Custom Views)"] --> VM["ViewModel<br/>(LiveData / State / Coroutines)"]
    VM --> UC["Domain UseCases<br/>(Business Logic)"]
    UC --> REPO["Repository Layer<br/>(Single Source of Truth)"]
    REPO --> REMOTE["Remote Data Source<br/>(Retrofit + OkHttp + TrustKit)"]
    REPO --> LOCAL["Local Data Source<br/>(Room DB + EncryptedSharedPrefs)"]
    UI --> POS["POS Hardware Helpers<br/>(Card Reader, QRIS Tap, Thermal Printer)"]
    HB["Heartbeat Module (:heartbeat)<br/>(WorkManager + HeartbeatWorker)"] --> REMOTE
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Language & Build** | Kotlin `1.8.0`, Gradle Kotlin DSL, Android Gradle Plugin `7.4.2`, Version Catalog (`libs.versions.toml`) |
| **Architecture & DI** | MVVM, Clean Architecture (UseCases + Repositories), Dagger Hilt `2.44`, Hilt WorkManager |
| **UI & Views** | XML Layouts, ViewBinding & DataBinding, Material Components, ConstraintLayout, FlexboxLayout, Lottie, SignaturePad |
| **Async & Reactive** | Kotlin Coroutines, RxJava2 / RxAndroid, AndroidX Lifecycle (ViewModel & LiveData) |
| **Networking** | Retrofit `2.9.0`, Gson Converter, OkHttp Logging Interceptor, Chucker (debug HTTP inspector) |
| **Local Storage** | Room `2.5.0`, AndroidX Security Crypto (`EncryptedSharedPreferences`) |
| **Security** | TrustKit `1.1.5` (SSL Pinning), Custom Secure PIN Keyboard, ProGuard / R8 rules |
| **Hardware & QR** | `pvslib` POS Terminal AARs (Saturn, Pluto, Venus), ZXing Core & Embedded |
| **Firebase & Monitoring** | Firebase Analytics, Crashlytics, Cloud Messaging (FCM), Remote Config |
| **Testing & Quality** | JUnit4, MockK, Mockito, Coroutines Test, Espresso, JaCoCo `0.8.11` |

---

## Project Structure

```text
BRI-MERCHANT/
├── app/
│   ├── libs/                          # Vendor POS SDKs (pvslib-saturn/pluto/venus)
│   ├── src/main/
│   │   ├── aidl/                      # AIDL interfaces for hardware/terminal services
│   │   ├── java/id/co/bri/edc/
│   │   │   ├── data/                  # Datasources (local/remote), managers, models, repositories, usecases
│   │   │   ├── di/                    # Hilt dependency injection modules
│   │   │   ├── network/               # Retrofit services & interceptors
│   │   │   ├── ui/
│   │   │   │   ├── customview/        # CustomKeyboard, SecurePinKeyboard, Popups, SignatureDialog
│   │   │   │   └── screens/           # Feature screens (home, qris, salecard, receipt, settlement, etc.)
│   │   │   └── utils/                 # Card, printer, QRIS Tap, security & network helpers
│   │   └── res/                       # XML layouts, drawables, colors, menus, themes
│   └── build.gradle.kts               # App module config, flavors & JaCoCo tasks
├── heartbeat/                         # Terminal telemetry & periodic sync module
│   └── src/main/java/id/co/bri/heartbeat/
│       ├── data/                      # Heartbeat request/response models & builders
│       ├── di/                        # Heartbeat DI bindings
│       ├── domain/                    # Heartbeat repository & usecase
│       ├── network/                   # Heartbeat Retrofit API service & helper
│       └── work/                      # HeartbeatWorker, HeartbeatScheduler, SecurePrefsProvider
└── gradle/
    └── libs.versions.toml             # Centralized dependency version catalog
```

---

## Build Flavors & Environments

The `:app` module defines an `env` flavor dimension supporting five isolated deployment environments:

| Flavor | App Name | Application ID Suffix | Backup Allowed |
| :--- | :--- | :--- | :--- |
| `dev` | `EDC BRI DEV` | `.dev` | `true` |
| `uat` | `EDC BRI UAT` | `.uat` | `false` |
| `pentest` | `EDC BRI PENTEST` | `.pentest` | `false` |
| `staging` | `EDC BRI STAGING` | `.staging` | `false` |
| `prod` | `EDC BRI` | `.prod` | `false` |

---

## Engineering Highlights

- **Multi-Vendor POS Hardware Abstraction**: Unified helper layer (`card`, `printer`, `qristap`) integrating vendor SDKs (`pvslib-saturn`, `pvslib-pluto`, `pvslib-venus`) and AIDL services for seamless card reading and thermal receipt printing.
- **Hardened Financial Security**: End-to-end SSL pinning via **TrustKit**, encrypted local key-value storage via **EncryptedSharedPreferences**, and a custom **Secure PIN Keyboard** to prevent screen-overlay or accessibility keylogging.
- **Resilient Background Telemetry**: Isolated `:heartbeat` library module powered by **WorkManager** + **HiltWorker** to reliably report terminal health and connectivity status.
- **Automated Quality & Coverage**: Integrated **JaCoCo** (`0.8.11`) test coverage reporting (`jacocoUnitTestReport`) for SonarQube quality gates alongside unit tests using **MockK** and **Coroutines Test**.
