# OSK Button (GNOME Shell Extension)

A minimal GNOME Shell extension that adds a keyboard icon to the panel to immediately toggle the native GNOME on-screen keyboard (OSK).

Useful on 2-in-1 laptops and tablets running Wayland where:
- A bottom panel (such as Dash to Panel) blocks the native swipe-up OSK gesture.
- Certain apps (e.g., Chromium/Brave in Snap or XWayland) do not automatically trigger the OSK on text input focus.

## Features
- Uses the native GNOME on-screen keyboard (preserves long-press diacritics and default layouts).
- Supports touch, stylus, and mouse clicks with debounce protection against double triggers.
- Automatically enables the GNOME accessibility OSK setting when needed.
- Lightweight, zero background polling.

## Compatibility
- GNOME Shell 46, 47, 48, 49, 50

## Installation

1. Clone this repository and copy the files into your local GNOME Shell extensions directory:

    mkdir -p ~/.local/share/gnome-shell/extensions/osk-button@local
    cp metadata.json extension.js ~/.local/share/gnome-shell/extensions/osk-button@local/

2. Log out and log back in (required on Wayland for GNOME Shell to detect new extensions).

3. Enable the extension via Extension Manager or from the terminal:

    gnome-extensions enable osk-button@local

## Customization
- To move the icon to the far-right edge of the panel, change `0` to `-1` in `Main.panel.addToStatusArea(this.uuid, this._indicator, 0, 'right')` inside `extension.js`.

## Uninstall

    gnome-extensions disable osk-button@local
    rm -rf ~/.local/share/gnome-shell/extensions/osk-button@local
EOF


Copy into terminal
|||
vvv

mkdir -p gnome-osk-button

cat << 'EOF' > gnome-osk-button/metadata.json
{
  "uuid": "osk-button@local",
  "name": "OSK Button",
  "description": "Adds a panel button to immediately toggle the native GNOME on-screen keyboard",
  "shell-version": ["46", "47", "48", "49", "50"],
  "version": 1
}
EOF

cat << 'EOF' > gnome-osk-button/extension.js
import St from 'gi://St';
import Clutter from 'gi://Clutter';
import Gio from 'gi://Gio';
import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';
import * as PanelMenu from 'resource:///org/gnome/shell/ui/panelMenu.js';

export default class OskButtonExtension extends Extension {
    enable() {
        this._a11y = new Gio.Settings({schema_id: 'org.gnome.desktop.a11y.applications'});
        this._lastToggle = 0;

        this._indicator = new PanelMenu.Button(0.0, 'OSK Button', true);
        const icon = new St.Icon({
            icon_name: 'input-keyboard-symbolic',
            style_class: 'system-status-icon',
        });
        this._indicator.add_child(icon);

        this._indicator.connect('button-press-event', () => {
            this._toggleKeyboard();
            return Clutter.EVENT_STOP;
        });
        this._indicator.connect('touch-event', (_actor, event) => {
            if (event.type() === Clutter.EventType.TOUCH_END) {
                this._toggleKeyboard();
                return Clutter.EVENT_STOP;
            }
            return Clutter.EVENT_PROPAGATE;
        });

        Main.panel.addToStatusArea(this.uuid, this._indicator, 0, 'right');
    }

    _toggleKeyboard() {
        const now = Date.now();
        if (now - this._lastToggle < 300)
            return;
        this._lastToggle = now;

        if (Main.keyboard.visible) {
            Main.keyboard.close();
        } else {
            if (!this._a11y.get_boolean('screen-keyboard-enabled'))
                this._a11y.set_boolean('screen-keyboard-enabled', true);
            Main.keyboard.open(Main.layoutManager.focusIndex);
        }
    }

    disable() {
        this._indicator?.destroy();
        this._indicator = null;
        this._a11y = null;
    }
}
EOF

cat << 'EOF' > gnome-osk-button/README.md

^^^
|||
Copy into terminal
