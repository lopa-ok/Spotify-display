# Spotify Display

A small desk display that shows your currently playing Spotify track on a 16x2 LCD, built around an ESP32. It also has playback buttons and a built-in Pomodoro timer.

## Features

- Shows the current artist and track name on the LCD.
- Previous, play/pause, and next playback controls.
- Pomodoro timer: 25-minute work sessions, 5-minute breaks, and a 15-minute long break after every four work sessions.

## Hardware

- ESP32 board 
- 16x2 LCD with an I2C backpack (the sketch uses I2C address `0x27`)
- Three momentary buttons
- A Spotify Premium account (Spotify only allows playback control for Premium users)


> **Pin note:** on some ESP32 variants, GPIO 2 and GPIO 3 have special roles (boot strapping and the UART0 RX pin, depending on the chip). If you have trouble flashing or reading the serial monitor, check your board's pinout and change the `BUTTON_*` pins at the top of the sketch.

## Software setup

1. Install the Arduino IDE and its ESP32 board support.
2. Install the `ArduinoJson`, `LiquidCrystal_I2C`, and `SpotifyEsp32` libraries.
3. Open [`SpotifyDisplay/SpotifyDisplay.ino`](SpotifyDisplay/SpotifyDisplay.ino).
4. In the `SpotifyDisplay` folder, copy `secrets.h.example` to `secrets.h` and fill in your Wi-Fi and Spotify credentials:

   ```cpp
   #define SECRET_SSID "WIFI SSID"
   #define SECRET_PASSWORD "WIFI PASSWORD"
   #define SECRET_CLIENT_ID "CLIENT ID"
   #define SECRET_CLIENT_SECRET "CLIENT SECRET"
   ```


## Spotify setup

1. Go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and create an app.
2. Copy its **Client ID** and **Client secret** into `secrets.h`.
3. Flash the sketch and open the Serial Monitor. Once the ESP32 joins your Wi-Fi, it prints its address.
4. Add that address plus `/callback` as a **Redirect URI** in your app's settings. The `SpotifyEsp32` library's own README describes the callback URL this way.
5. Open the printed address in a browser on the same network, log in to Spotify, and approve access.

**Redirect URI notes:**

- Spotify now only accepts `https://` redirect URIs, or `http://127.0.0.1` / `http://[::1]` loopback addresses. A plain `http://` LAN address and `localhost` are rejected. See [Spotify's redirect URI docs](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri).
- The URI must match exactly, including the scheme, the port if there is one, and any trailing slash.
- If your router hands out a new IP address, the callback URL changes too. Reserving a fixed IP for the ESP32 in your router settings avoids this.

On startup, the display reports Wi-Fi and Spotify connection status. The sketch waits for Wi-Fi and Spotify authentication before entering the main loop.

## Controls

Button actions happen when you **release** the button.

| Action | Spotify mode | Pomodoro mode |
| --- | --- | --- |
| Previous button (GPIO 2) | Previous track | Reset to a fresh work session (session 1 of 4) |
| Play/pause button (GPIO 3) | Toggle playback | Start or pause the timer |
| Next button (GPIO 4) | Next track | Skip to the next session (a skipped work session doesn't count toward the four) |
| Hold previous + next together for 1 second | Switch to Pomodoro mode | Switch back to Spotify mode |

Switching modes never skips a track or starts the timer.

## Pomodoro timer

- The top line shows the session (`Work 1/4`, `Break`, or `Long break`). The bottom line shows the time left, and `paused` when the timer isn't running.
- When a session finishes, the display moves to the next one and waits for you to press play/pause to start it.
- After four completed work sessions you get a 15-minute long break, then the cycle starts over.
- The timer resets whenever you leave Pomodoro mode.

## Project files

- [`SpotifyDisplay/SpotifyDisplay.ino`](SpotifyDisplay/SpotifyDisplay.ino) - ESP32 firmware
- [`SpotifyDisplay/secrets.h.example`](SpotifyDisplay/secrets.h.example) - template for your credentials
- [`Spotify display.stp`](Spotify%20display.stp) - STEP model
- [`Spotify display.f3z`](Spotify%20display.f3z) - Fusion 360 archive

## Photos

![Spotify display project](https://github.com/user-attachments/assets/f02b3e3b-08a0-4938-a3bb-2e591062337c)

![Design view](https://github.com/user-attachments/assets/da4aa527-fea2-41be-b79b-c364a553d68b)

![Design view](https://github.com/user-attachments/assets/3556ecda-5f59-439f-a4e5-bbf03cb65aab)
