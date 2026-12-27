# Gamepad Mouse

A portable Windows x64 utility that maps an XInput controller to the desktop mouse, keyboard shortcuts, and a radial menu. A single Rust executable; no additional driver, installer, or third-party runtime.

## Use

1. Download GamepadMouse.exe from Releases and run it.
2. Hold Back/View + Start/Menu together for about one second, then release both buttons and return sticks to neutral. Mouse mode starts off.
3. Use the left stick for the cursor, the right stick for two-axis scrolling, and the D-pad for arrow keys in the Desktop profile.
4. Hold Start/Menu to open the radial menu. Use the left stick to select, A to confirm, and B to go back.

The menu includes browser, editing, window management, audio, display, capture, and launcher actions. Brightness targets a supported internal Windows panel. Games can still read native controller input.

## Status

v0.8.0 is a preview. Activation has been reported not to respond on the current controller; the cause remains unconfirmed. The executable is the previously deployed build, not a new fix for that issue. Physical macro buttons are not individually verified. This initial repository distributes the executable; a complete reproducible source tree is not included.