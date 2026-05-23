<h1><img src="Jay/Jay/Assets.xcassets/AppIcon.appiconset/fn1.jpg" width="32" height="32" style="border-radius:8px; vertical-align:middle;" /> JayFN — Jay Chou Album Store</h1>

<p>
  <img src="https://img.shields.io/badge/Platform-iOS%2016%2B-blue?logo=apple" />
  <img src="https://img.shields.io/badge/Swift-5.9-orange?logo=swift" />
  <img src="https://img.shields.io/badge/UI-SwiftUI-purple" />
  <img src="https://img.shields.io/badge/Architecture-MVVM-green" />
  <img src="https://img.shields.io/badge/Status-In%20Development-yellow" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" />
</p>

> 繁體中文版請見 → [README.zh-TW.md](./README.zh-TW.md)

A SwiftUI-based iOS e-commerce application for browsing and purchasing Jay Chou's complete discography — from his 2000 debut *Jay* to his 2022 masterpiece *The Greatest Works of Art*.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Screens](#screens)
- [Tech Stack](#tech-stack)
- [Requirements](#requirements)
- [Getting Started](#getting-started)

---

## Features

| Feature | Description |
|---|---|
| **Custom Tab Bar** | Fluid bottom navigation with `matchedGeometryEffect` animated indicator and `UIBlurEffect` frosted glass circle |
| **Auto-playing Image Slider** | Hero carousel cycling through album artwork every 10 seconds |
| **Product Listing** | Horizontally scrollable featured row + full `LazyVGrid` catalogue view |
| **Product Detail** | Full-bleed album cover, 5-star rating display, description, quantity selector, and payment CTA |
| **Shopping Cart** | Real-time cart management with item count badge, total price aggregation, and empty-state handling |
| **Search Bar** | Inline search field with camera icon (visual prototype) |
| **Safe Area Handling** | Dynamic bottom inset calculation for notch and home-indicator devices |

---

## Architecture

This project follows the **MVVM (Model-View-ViewModel)** pattern with SwiftUI's reactive data flow:

```
┌────────────────────────────────────────────┐
│                   View Layer                │
│  ContentView  HomePageView  ProductDetails  │
│  CartView     ProductsView  Components      │
└────────────────┬───────────────────────────┘
                 │ @EnvironmentObject / @State
┌────────────────▼───────────────────────────┐
│              State / ViewModel              │
│           CartManager (ObservableObject)    │
└────────────────┬───────────────────────────┘
                 │
┌────────────────▼───────────────────────────┐
│                Model Layer                  │
│         Product (Identifiable struct)       │
│         productList (static data source)    │
└────────────────────────────────────────────┘
```

### Key Design Decisions

- **`@EnvironmentObject`** is used for `CartManager` to propagate cart state across the entire view hierarchy without prop-drilling.
- **`@Published private(set)`** enforces write-access control on `CartManager`, keeping mutations strictly within the manager.
- **`matchedGeometryEffect`** with a shared `@Namespace` drives the tab indicator animation, ensuring the blur circle slides smoothly between tab positions.
- **`NavigationStack`** (iOS 16+) replaces the deprecated `NavigationView` at the root level, enabling better stack management.

---

## Project Structure

```
Jay/
├── Jay/
│   ├── JayApp.swift                  # App entry point (@main)
│   ├── CartManager.swift             # ObservableObject — cart state & logic
│   ├── Models/
│   │   └── Product.swift             # Product model + static productList
│   ├── View/
│   │   ├── ContentView.swift         # Root view: TabView + custom TabBar
│   │   ├── HomePageView.swift        # Home screen: AppBar, search, slider, featured
│   │   ├── ProductsView.swift        # LazyVGrid catalogue
│   │   ├── ProductDetailsView.swift  # Detail screen with add-to-cart
│   │   └── CartView.swift            # Cart screen with total & checkout
│   ├── Components/
│   │   ├── ProductCardView.swift     # Reusable album card
│   │   ├── CartProductView.swift     # Cart row item
│   │   ├── CartButton.swift          # Nav bar cart icon with badge
│   │   ├── PaymentButton.swift       # Checkout CTA button
│   │   ├── SearchView.swift          # Search input component
│   │   └── imageSliderView.swift     # Auto-scroll hero carousel
│   └── Assets.xcassets/             # Colors (jPrimary, jSecondary) + album images
├── JayTests/                         # Unit test target
└── JayUITests/                       # UI test target
```

---

## Screens

| Home | Product Detail | Cart |
|:---:|:---:|:---:|
| AppBar · Search · Slider · Featured Row | Full-bleed Image · Rating · Description | Item List · Total · Checkout |

---

## Tech Stack

| Technology | Usage |
|---|---|
| **SwiftUI** | Entire UI layer |
| **Combine / @Published** | Reactive state propagation via `ObservableObject` |
| **UIKit Interop** | `UIBlurEffect` via `UIViewRepresentable` for frosted glass tab indicator |
| **NavigationStack** | iOS 16+ navigation management |
| **matchedGeometryEffect** | Tab bar indicator animation |
| **LazyVGrid** | Performant product catalogue grid |
| **Timer** | Auto-advancing image carousel |

---

## Requirements

- **Xcode** 15.0+
- **iOS Deployment Target** 16.0+
- **Swift** 5.9+
- Apple Developer Account (for device deployment)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/JulianWangHZ/JayFn-iOS-App.git
cd JayFn-iOS-App
```

### 2. Open in Xcode

```bash
open Jay/Jay.xcodeproj
```

### 3. Configure Signing

1. Select the **Jay** project in the Project Navigator
2. Navigate to **Signing & Capabilities**
3. Set **Team** to your Apple Developer account
4. Ensure **Bundle Identifier** is unique (e.g. `com.yourname.jay`)

### 4. Run on Simulator

Select any **iPhone** simulator (iPhone 15 recommended) and press **⌘R**.

---

## Author

**Julian Wang** — Built with SwiftUI and a deep love for Jay Chou's music.

*"Find your favorite Jay's Album"*

---

## License

This project is licensed under the [MIT License](./LICENSE).
