# logitech-mouse-linux

Linux userspace driver and control tools for Logitech G Pro X 2 SE (and compatible HID++ 2.0 mice).

## Features

- **HID++ 0x2202 Extended DPI** — Read/set DPI (X/Y), LOD, presets
- **Host/Onboard Mode Switching** — DPI writes only work in host mode; daemon handles mode switching
- **Battery Monitoring** — Unified Battery (Feature 0x06): level %, charging status
- **Onboard Profiles** — Read active profile, switch between onboard/host modes
- **Button Remapping** — Button Filter (Feature 0x14): read count, get/set mapping
- **D-Bus API** — `com.logitech.HIDppDaemon` on session bus (11 methods, 3 signals)
- **Systemd Integration** — User service with auto-start via D-Bus activation
- **udev Rules** — Persistent device permissions (plugdev group, 0660)

## Cinnamon Applet

`applet/logitech-battery@Godera3/` — panel applet showing mouse battery level. Copy to `~/.local/share/cinnamon/applets/` and enable in Cinnamon settings. Requires the D-Bus daemon running.

## Hardware Support

| Device | VID:PID | Receiver | Status |
|--------|---------|----------|--------|
| G Pro X 2 SE | 046d:c547 (receiver) / 046d:40a9 (mouse) | Lightspeed | ✅ Full |
| G Pro Wireless | 046d:c547 | Lightspeed | ✅ Likely |
| G305/G304 | 046d:c547 | Lightspeed | ✅ Likely |
| Other HID++ 2.0 | 046d:c547/c548 | Lightspeed | ⚠️ Untested |

## Installation

```bash
# Clone and build
git clone https://github.com/Godera3/logitech-mouse-linux.git
cd logitech-mouse-linux

# Install daemon + CLI + systemd + udev
sudo ./mouse/daemon/install.sh

# Or manually:
# 1. Copy hidpp-daemon.service to ~/.config/systemd/user/
# 2. Copy org.logitech.HIDPPDaemon.conf to /etc/dbus-1/session.d/
# 3. Copy 99-logitech-mouse.rules to /etc/udev/rules.d/
# 4. systemctl --user daemon-reload && systemctl --user enable --now hidpp-daemon
```

## Usage

### CLI
```bash
# Read current DPI
pkexec python3 -m mouse.hidpp_dpi

# Set DPI (switches to host mode, restores after)
pkexec python3 -m mouse.hidpp_dpi --set 1600 --lod 2

# Set DPI and keep in host mode (persistent)
gdbus call --session --dest com.logitech.HIDppDaemon \
  --object-path /com/logitech/HIDppDaemon \
  --method com.logitech.HIDppDaemon.SetDPIPersistent 1600 2
```

### D-Bus API
```bash
# Battery
gdbus call --session --dest com.logitech.HIDppDaemon \
  --object-path /com/logitech/HIDppDaemon \
  --method com.logitech.HIDppDaemon.GetBattery

# DPI
gdbus call --session --dest com.logitech.HIDppDaemon \
  --object-path /com/logitech/HIDppDaemon \
  --method com.logitech.HIDppDaemon.GetDPI

# Mode
gdbus call --session --dest com.logitech.HIDppDaemon \
  --object-path /com/logitech/HIDppDaemon \
  --method com.logitech.HIDppDaemon.GetMode

# Set DPI
gdbus call --session --dest com.logitech.HIDppDaemon \
  --object-path /com/logitech/HIDppDaemon \
  --method com.logitech.HIDppDaemon.SetDPI 1600 2

# Buttons
gdbus call --session --dest com.logitech.HIDppDaemon \
  --object-path /com/logitech/HIDppDaemon \
  --method com.logitech.HIDppDaemon.GetButtons
```

## Architecture

```
hidpp_daemon.py  ──► HID++ Transport (hidraw) ──► Logitech Receiver
    │
    ├── Feature classes (ROOT, Battery, DPI, Mode, Profiles, Buttons)
    └── D-Bus Service (com.logitech.HIDppDaemon)
```

## Requirements

- Linux kernel with hidraw support
- `python3-dbus`, `python3-gi`, `dbus-daemon` (session)
- `systemd` (user services)
- `udev` (device permissions)
- `pkexec` (for CLI direct hidraw access)

## License

MIT