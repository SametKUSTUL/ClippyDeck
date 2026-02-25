# ClippyBoard

A lightweight, fast clipboard manager for macOS that lives in your menu bar.

![macOS](https://img.shields.io/badge/macOS-26.2+-blue)
![Swift](https://img.shields.io/badge/Swift-5.0-orange)
![SwiftUI](https://img.shields.io/badge/SwiftUI-✓-green)

## Features

### 📋 Clipboard History
- Automatically monitors and saves your clipboard history
- Stores both **text** and **images** (screenshots, copied images)
- Configurable history limit (10, 20, 30, or 50 items)
- Duplicate detection — re-copying the same content moves it to the top instead of creating duplicates

### ⌨️ Global Keyboard Shortcut
- Open ClippyBoard instantly with **⌘⇧V** from anywhere
- No need to click the menu bar icon

### 🔍 Search
- Quickly search through your clipboard history
- Case-insensitive filtering for text items

### 📌 Quick Paste
- Click any item to copy it back to your clipboard
- Optional **auto-paste**: automatically simulates ⌘V after selecting an item, pasting it directly into the active app

### 🖼️ Image Support
- Saves copied images and screenshots
- Displays image previews in the clipboard list
- Toggle image saving on/off in settings

### 🌍 Multi-Language Support
- **Turkish** (Türkçe)
- **English**
- Switch languages instantly from settings

### ⚙️ Settings
- **Maximum items**: Choose how many items to keep (10 / 20 / 30 / 50)
- **Auto-paste on select**: Toggle automatic pasting when clicking an item
- **Save images**: Enable or disable image clipboard tracking
- **Language**: Switch between Turkish and English

### 🔒 Privacy First
- All data stays in memory — nothing is written to disk
- No network requests, no analytics, no tracking
- Clipboard history is cleared when the app quits
- Accessibility permission is used only for the global shortcut

## Requirements

- macOS 26.2+
- Accessibility permission (for global keyboard shortcut)

## Installation

1. Download ClippyBoard from the Mac App Store
2. Launch the app — it appears in your menu bar
3. Grant Accessibility permission when prompted
4. Start copying — ClippyBoard handles the rest

## Usage

| Action | How |
|---|---|
| Open ClippyBoard | Click menu bar icon or press **⌘⇧V** |
| Paste an item | Click on it in the list |
| Delete an item | Hover and click the **✕** button |
| Clear all history | Click "Clear All" at the bottom |
| Open settings | Click the ⚙️ gear icon |
| Quit | Click "Quit App" at the bottom |

## Tech Stack

- **SwiftUI** — Declarative UI framework
- **Observation** framework — Reactive state management
- **AppKit** — NSPasteboard monitoring, CGEvent for keyboard simulation
- **Carbon.HIToolbox** — Global keyboard event tap

## License

All rights reserved.
