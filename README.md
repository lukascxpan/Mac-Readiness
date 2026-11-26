# Mac Readiness

**A native macOS readiness indicator that keeps the state of your Mac visible at a glance — on the desktop, in the menu bar, or across a blank sleep-mode screen.**

Mac Readiness is a small, focused SwiftUI and AppKit app for macOS 14 and later. It turns the Mac into a compact, always-readable status instrument: a battery and power readout, a Ready For Use lamp, and a clear visual answer to the only question that matters in the moment — *is this machine ready, or does it need attention?*

The interface is deliberately quiet. There are no dashboards, graphs, accounts, network calls, or analytics. A single indicator shows the current state, changes appearance when something is wrong, and can be tucked into the menu bar when the desktop should stay clear.

## Three faceplates

The app can wear three distinct Philips-inspired faceplates, each with its own geometry and personality:

- **HeartStart Intrepid** — a tall, dark module with battery and AC glyphs, a framed green check window, and a red cross window.
- **Efficia DFM100** — a compact horizontal panel with a battery, a powered AC plug, and a single dark-framed Ready For Use window.
- **MRx** — the same Ready For Use window on its own, with no battery or charger clutter.

The faceplates can be switched at any time from Settings or from the indicator's right-click menu. The window adopts the correct size and proportions for the selected device, and the tiny floating mode preserves the same design at a much smaller scale.

## Readiness, not just battery percentage

Mac Readiness maps the battery and power state into a deliberately simple, device-like model:

- Above 50%: ready, blinking green.
- 50% to 25%: ready on battery reserve.
- Below 25% while on AC or charging: ready, because the machine is powered.
- Below 25% on battery: blinking red, with a low-battery chirp.
- Below 10%: solid red.
- Any detected hardware failure: solid red, regardless of charge.
- No battery and no external power: critical.

The low-battery and hardware states can also trigger local notifications if the user enables them. The alarm audio is intentionally short and clinical: a **1000 Hz** low-battery chirp and a three-beep **1000 Hz** hardware alarm, with independent volume control.

## AC power and charging are shown honestly

The app reads power state directly from IOKit and also checks the system's providing power source, so a Mac that is plugged in but holding its charge — for example, optimized charging at 80% — is shown accurately as **AC connected, not charging**, rather than being mistaken for active charging. The plug glyph is green only while the battery is genuinely charging; it turns white when AC is present but the charge is being held. A short poll supplements IOKit notifications so plugging and unplugging are reflected promptly.

## Menu-bar companion

When the desktop indicator is hidden, the menu bar can keep the status visible as a compact lamp, optionally with the battery percentage. The menu-bar panel includes the current charge, charging label, audio toggle, lock control, settings, and quit. Hiding the menu-bar icon is optional; the app remains reachable from Launchpad or the app bundle.

## Settings without noise

The Settings window uses the same paper-and-green visual language as a printed clinical manual. It includes:

- Faceplate selection
- Audio chirp toggle and volume with ± controls
- Notifications when the state becomes not-ready
- Launch at login
- Menu-bar status and battery-percentage options
- Window lock, float-above-other-apps, and screen-saver presence
- Sleep mode
- Manual hardware diagnostics
- Language selection: English, Español, Français, Deutsch
- An explanation of the fixed readiness thresholds

## Sleep mode

Sleep mode is designed for a Mac that should keep showing the indicator while idle.

- The desktop is covered by a clean black overlay; only the indicator remains.
- The macOS screen saver is disabled by temporarily setting its idle time to never.
- The indicator moves to a random position every five minutes without changing size.
- Moving the pointer exits sleep mode, restores the indicator, and requests the macOS password screen.
- The app turns sleep mode off before locking, so a failed lock cannot strand the user on a black overlay.
- The saved position is restored when sleep mode ends.
- The original screen-saver timing is restored on exit, on quit, or on the next launch after a force quit.

The lock uses macOS's system lock. The secure lock screen remains under the control of macOS, and system privacy indicators may still appear.

## Built for the Mac

- Native Swift 6, SwiftUI, and AppKit
- Universal binary for **Apple Silicon and Intel**
- Minimum macOS 14
- No network access, accounts, or telemetry
- Battery and AC state read locally from IOKit
- 15 automated readiness tests
- Ad-hoc signed; right-click **Open** on first launch

## Important disclaimer

Mac Readiness is an independent personal project. It is **not a medical device**, is **not certified**, and must **not** be used for clinical decision-making, patient monitoring, or any situation where a real defibrillator or certified medical equipment would be required. The reference faceplates are visual tributes for educational and personal use. Philips, HeartStart, Intrepid, Efficia, DFM100, and MRx are trademarks of their respective owners; this project is not affiliated with or endorsed by Philips.

## Install

Download `Mac Readiness-2.0-universal.zip`, unzip it, move **Mac Readiness.app** to Applications, and right-click **Open** the first time. The app is ad-hoc signed, not notarized.

Enjoy :) 
