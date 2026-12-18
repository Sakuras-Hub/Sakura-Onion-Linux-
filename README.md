# Sakura Onion (Linux): Features

## Core (Tor Client, Friendly UI)
- One-window Qt app (PySide6) with Sakura theme:
  - Dark/light toggle
  - Optional petal animation
  - Custom fonts and icons
- Start and stop Tor from the GUI, with connection state, bootstrap progress/phase, and clear status messages
- Tray support:
  - Minimize or close to tray (optional)
  - Tray icon reflects connection state
  - Tray menu: show, status, start/stop, new identity, `quit`
  - Optional "start minimized"
- Single-instance behavior (focuses the existing window if launched again)
- Built-in Help/About pages and tooltips throughout the UI

## Traffic Routing Modes
- **Off (proxy only):** runs Tor locally, and apps that use the SOCKS proxy connect through Tor (default SOCKS shown, e.g. 127.0.0.1:9050)
- **System proxy:** applies the Linux desktop system proxy (e.g. GNOME/KDE proxy settings) so browsers and other apps that follow it use Tor. Settings can be backed up and restored
- **Full VPN mode (Linux):**
  - Routes all traffic and DNS through Tor via a TUN device + tun2socks setup with an elevated helper
  - Intended for whole-system coverage (requires root/polkit authentication)
  - Includes in-app notes about VPN/Tor interaction

## Bridges and Censorship Circumvention
- Bridge support (obfs4, Snowflake, meek) managed in the Bridges tab
- Apply bridges from the app (may restart Tor)
- Built-in/default bridges (bundled data), plus pluggable transport support when present
- UI and docs notes on how some transports behave with tunnel modes (e.g. guidance for VPN mode with certain bridges)

## Exit and Identity Controls
- Choose an exit country (or auto) and apply it via Tor control, with a reconnect/reload flow when needed
- **Change IP Now / new identity (NEWNYM)** with safeguards, waits, and feedback
- Auto-rotate exit identity on a timer:
  - Fixed interval or range
  - Optional repeat count
  - Start/stop controls

## Monitoring and Visibility
- Bandwidth tab with live graph of Tor traffic
- Circuits view (current relays/paths when available)
- Log tab showing Tor output and messages
- History tab with session history of IP and exit changes
- Displays current exit IP and exit country, with copy-to-clipboard for the IP

## Safety, Recovery and Checks
- Tests/Leak checks tab to help verify routing behavior
- **Restore internet** action:
  - Removes firewall (iptables/nftables), route, and proxy changes made by the app (may require elevation)
  - Restores the system proxy backup when present
- Detects leftover VPN/firewall state from a previous unclean shutdown and warns you
- Startup behavior can undo a stale proxy backup if Tor isn't running
- Optional "start Tor on launch"
