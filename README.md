# Gamepad Mouse

Use an XInput controller as a Windows mouse, keyboard shortcut panel, and radial launcher. One portable Rust executable. No installer, admin rights, additional driver, or third-party runtime required.

**[Download Gamepad Mouse v0.9.0 for Windows x64](https://github.com/rivaldiarief21/gamepad-mouse/releases/tag/v0.9.0)** · [All menus and actions](docs/menus.md)

![Main radial menu with Profiles, Sound, Windows, Capture, Display, Tools, Workflow and Apps](docs/images/commands.png)

## Quick start

1. Download and run **GamepadMouse.exe**. Connect an **XInput** controller. The utility starts with mouse mode **off** and runs in the background.
2. Hold **Back/View + Start/Menu** together for about **1 second**, release both, and let the sticks return to center. Repeat to turn mouse mode off.
3. Move **L** for the cursor, **R** to scroll, or use the **D-pad** for arrow keys in the Desktop profile.
4. Hold **Start/Menu** for about **¼ second** to open the radial menu. Point with **L**, then release **Start** to choose. Release without pointing to leave the ring open. **A** confirms, **B** goes back, **X** closes, **Y** switches between the main and Profiles pages. Center the stick before navigating a new page.
5. To quit completely, hold **LB + RB + Back + Start** for about **2 seconds**.

## Desktop controls

| Input | Action |
|---|---|
| Left stick | Move the cursor |
| Right stick | Vertical, horizontal, or diagonal scroll; target apps may ignore horizontal input |
| D-pad | Arrow keys with hold-to-repeat; suppressed while the left stick is active |
| A / B / R3 | Left click or hold to drag / right click / middle click |
| L3 / X / Y | Double-click / Tab / Shift+Tab |
| Back / tap Start | Esc / Enter in the Desktop profile |
| A + B | Toggle drag latch in Desktop or Precision |
| Back + R3 | Cycle free 2D scroll, momentum, and dominant-axis lock |
| LT / RT alone, fully held | Precision / fast pointer and scroll |
| LB / RB / LB + RB | Temporary Browser / Windows / Canvas controls |
| LB + LT / LT + RT | Editing / taskbar launcher |
| RB + RT + D-pad / RB + LT + D-pad | Volume / internal-panel brightness |

L3 and R3 mean clicking the left and right sticks. The ring provides the same key system actions without needing to memorize modifier chords. In level panels, use left/right to adjust by 5 points; hold LB for 1 or RB for 10. X toggles mute in the volume panel.

## Compatibility and limitations

- Built for **Windows x64** and exercised on Windows 11. XInput is required. A macro or paddle that duplicates a standard button is not independently addressable. F13–F24 shortcuts are supported if firmware exposes those distinct keyboard keys.
- Mouse mode filters Windows-translated **VK_GAMEPAD** events. Physical keyboard arrows are outside the filter. Applications that poll XInput or read the controller directly may still react; this is not exclusive device capture. Mouse mode off restores ordinary translated navigation for new presses.
- Brightness is for an active internal panel exposed by Windows WMI; external monitor brightness is not implemented. Windows shortcuts depend on OS features and the foreground app; elevated apps may reject injected input.
- The owner verified normal cursor movement with v0.9.0. Behavior across every Windows app, physical device, and shortcut target is not certified. If activation does not respond, confirm that Windows reads both View and Menu and release both before moving a stick.
- This repository currently distributes the executable and documentation. It does not contain a complete reproducible source tree. The radial design is an independent native implementation inspired by the public StackD demo, not the StackD component.

## Verify the download

In PowerShell, run **Get-FileHash .\GamepadMouse.exe -Algorithm SHA256** and compare it with the **SHA256SUMS.txt** file from the same release.