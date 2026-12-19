<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,60:0E3A5C,100:00D4FF&height=190&section=header&text=The%20Last%20Spark&fontSize=42&fontColor=E6EDF7&fontAlignY=38&desc=Apple%20Swift%20Student%20Challenge%202026%20Winner%20%C2%B7%20SwiftUI&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="The Last Spark"/>

</div>

# The Last Spark

**Apple Swift Student Challenge 2026 Winner**

A sci-fi arcade dodge game built entirely with **SwiftUI** for iOS and iPadOS. Navigate dynamic obstacle patterns, collect Memory Shards, unlock power-ups, and experience both a narrative **Story Mode** and a high-score **Endless Mode** — backed by custom audio and haptic feedback.

![Swift](https://img.shields.io/badge/Swift-5.9-F05138?style=flat-square&logo=swift&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B%20%7C%20iPadOS%2017%2B-000000?style=flat-square&logo=apple&logoColor=white)
![SwiftUI](https://img.shields.io/badge/Framework-SwiftUI-0071E3?style=flat-square&logo=swift&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## App Icon & Preview

<div align="center">
  <img src="Assets.xcassets/AppIcon.appiconset/App_Logo.jpeg" width="200" alt="The Last Spark App Icon" />
  <br/>
  <sub><b>The Last Spark — App Icon</b> · Add Xcode Simulator gameplay screenshots to <code>docs/</code> to showcase Story &amp; Endless modes.</sub>
</div>

---

## Features

- **Story & Endless Modes** — Progressive level design (`LevelInfo`) alongside endless arcade survival (`GameMode`).
- **Custom Game Loop & Collision Engine** — Decoupled spawning and collision logic via modular `GameViewModel` extensions.
- **Immersive Audio & Haptics** — Sound effects, background soundtrack, and synchronized haptic feedback managed by `AudioHapticManager`.
- **In-Game Progression & Store** — Collect Memory Shards (`MemoryShardManager`) and unlock themes/items (`StoreManager`).
- **Universal Layout** — Supports both iPhone and iPad in portrait and landscape orientations.

---

## Architecture (MVVM)

```text
The_Last_spark/
├── App/
│   └── LuminaApp.swift                 # App entry point
├── Models/
│   ├── GameMode.swift                  # Story & Endless mode definitions
│   ├── LevelInfo.swift                 # Level configuration & pacing
│   ├── Obstacle.swift                  # Obstacle state & properties
│   └── Theme.swift                     # Visual theme definitions
├── Services/
│   ├── AudioHapticManager.swift        # Audio playback & Core Haptics
│   ├── MemoryShardManager.swift        # Currency / progression persistence
│   └── StoreManager.swift              # In-game store logic
├── ViewModels/
│   ├── GameViewModel.swift             # Core game loop & state
│   ├── GameViewModel+Collision.swift   # Collision detection
│   └── GameViewModel+Spawning.swift    # Dynamic obstacle spawning
├── Views/
│   ├── Main/                           # Home & navigation views
│   ├── Story/                          # Story narrative screens
│   ├── Game/                           # Active gameplay canvas & HUD
│   ├── Store/                          # Themes & upgrades store
│   └── Components/                     # Reusable UI components
├── Resources/                          # Sound effects & background music
└── Assets.xcassets/                    # App icon & visual assets
```

---

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/Methun-21/The_Last_spark.git
   ```
2. Open `The_Last_spark` in **Xcode 15+** or **Swift Playgrounds 4.4+** (macOS/iPadOS).
3. Select an iOS 17+ / iPadOS 17+ simulator or device and press **Run**.

---

## Tech Stack

- **Language:** Swift 5.9 (`BareSlashRegexLiterals`)
- **UI:** SwiftUI
- **Architecture:** MVVM (modular ViewModels & Services)
- **Packaging:** Swift Package (`AppleProductTypes`)

---

## License

Released under the [MIT License](LICENSE). Built by **Methunraj A**.
