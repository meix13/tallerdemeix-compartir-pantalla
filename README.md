# El Taller de Meix - Screen Share (`tallerdemeix-compartir-pantalla`)

Foundry VTT (v12 / v13 / v14) module that lets the Gamemaster share their screen, an application window, or a browser tab in HD (**1080p · 30 FPS**) over LiveKit **without turning off or replacing their webcam or microphone**.

> **Dependency Required:** This module **requires [`tallerdemeix-livekit`](https://foundryvtt.com/packages/tallerdemeix-livekit) (*El Taller de Meix - LiveKit A/V*)** installed, enabled, and **connected to a LiveKit server** (either your own self-hosted LiveKit / LiveKit Cloud server for free, or El Taller de Meix's managed European LiveKit server). It does **not** work with Foundry's default peer-to-peer WebRTC client.

## Features

- **Simultaneous Webcam + Screen Share:** Your players continue to see your webcam and hear your microphone while watching your shared screen.
- **Two View Modes for Players** (switchable live without stopping the stream):
  - **Large Floating Window:** Centered, draggable, resizable, and minimizable window.
  - **Foundry Canvas Mode:** Displays the shared screen over the `#board` canvas while keeping cameras, the right sidebar, and tokens accessible on top.
- **Interactive Pan & Zoom:** Players can zoom in with the mouse wheel (up to 400%) and drag to read small text or inspect maps.
- **No Infinite Mirror Loop:** The GM only sees a compact control pill instead of their own shared screen.
- **Optional Audio:** System/tab audio sharing is disabled by default unless explicitly enabled by the GM.
- **Quick Access:** Start or stop screen sharing from the GM camera box or from the *El Taller de Meix* tab in Foundry's left Scene Controls.

## Installation

1. Install **El Taller de Meix - Screen Share** from Foundry VTT's Add-on Modules browser (or using the manifest URL `https://github.com/meix13/tallerdemeix-compartir-pantalla/releases/latest/download/module.json`).
2. When prompted by Foundry, allow it to also install the required dependency **`tallerdemeix-livekit`** (*El Taller de Meix - LiveKit A/V*).
3. Enable both modules in your world and configure `tallerdemeix-livekit` to connect to your LiveKit server (or enter your El Taller de Meix personal key).

## License

MIT — See [LICENSE](LICENSE).
