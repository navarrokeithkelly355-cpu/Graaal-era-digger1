# Graal Era Auto Digger — Android repeat-tap app

This project includes a configurable repeat-tap assistant using Android AccessibilityService gestures.

## Features
- Start and stop repeat tapping
- User-configurable screen X/Y coordinates
- Adjustable tap interval (minimum 150 ms)
- Accessibility-service status display
- GitHub Actions workflow to build a debug APK

## Build the APK with GitHub
1. Create a GitHub repository named `Graal-Era-Auto-Digger`.
2. Upload the contents of this folder, preserving `.github/workflows/build-apk.yml`.
3. Open **Actions** and run **Build Android APK**.
4. Download the `Graal-Era-Auto-Digger-debug-apk` artifact from the completed workflow.

## Install and use
1. Install the APK on your Android phone.
2. Open the app and tap **Open Accessibility Settings**.
3. Enable **Graal Era Auto Digger controls**.
4. Return to the app. Enter the screen coordinates where the game's dig/action button appears and choose an interval.
5. Keep the game visible, then tap **START AUTO TAP**. Tap **STOP** in this app to stop.

## Limitations
This is a coordinate-based repeat tapper, not a vision-based digging bot. It does not identify holes, locate the player, navigate the map, or determine when a dig is complete. Screen coordinates vary by phone, resolution, game UI, and orientation. Start with a conservative interval and verify the target location. Android may restrict accessibility gestures in some contexts.

Only enable accessibility services for apps you trust. This app uses the service solely to perform taps you configure.
