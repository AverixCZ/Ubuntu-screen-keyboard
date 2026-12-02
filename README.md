# OSK Button (GNOME Shell Extension)

A lightweight GNOME Shell extension that adds a keyboard icon to the system status area to toggle the native GNOME On-Screen Keyboard (OSK) with a single click or tap.

Designed for 2-in-1 laptops and tablets running bottom-dock setups (such as **Dash to Panel**) where the native bottom-edge swipe gesture is blocked or where specific apps (e.g., Snap browsers) fail to trigger the OSK automatically.

## Features

- **Native GNOME OSK:** Opens the built-in GNOME keyboard directly without replacing its layout, preserving long-press diacritics and mobile-style touch keys.
- **Touch & Mouse Friendly:** Handles both pointer clicks and touchscreen taps with built-in debounce protection.
- **Zero Background Overhead:** Event-driven indicator with no polling or extra dependencies.

## Compatibility

- GNOME Shell `46`, `47`, `48`, `49`, `50` (Wayland & X11)

## Installation

1. Clone this repository into your local GNOME Shell extensions directory:
   ```bash
   git clone <your-repo-url> ~/.local/share/gnome-shell/extensions/osk-button@local
   (Or copy metadata.json and extension.js manually into ~/.local/share/gnome-shell/extensions/osk-button@local/.)

Log out and log back in so GNOME Shell discovers the new extension.

Enable the extension via Extension Manager or CLI:

Bash
gnome-extensions enable osk-button@local
License
MIT
