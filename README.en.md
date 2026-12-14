# Stream Tube for Android

[Русский](README.md) · **English**

A video and music player for Android car head units (BYD DiLink) and landscape tablets:
no ads, big buttons, steering-wheel control and self-updating.
A personal non-commercial project for a small group of friends who drive BYDs.

This repository holds only the ready-made builds; the source code lives in a separate private
repository.

**[⬇ Download the latest version](../../releases/latest/download/StreamTube.apk)** ·
[All versions and what's new in each](../../releases)

![Video: big buttons, related videos on the right](screenshots/watch.png)

| Home | Music |
|---|---|
| ![Home](screenshots/home.png) | ![Music: jams and new releases](screenshots/music.png) |

Screenshots from a 2560×1440 head unit screen (the interface is in Russian there; English is a setting away).

## Features

**Video**
- No ads; sponsor segments inside videos are skipped automatically (SponsorBlock).
- "Auto" codec: video comes in a codec the head unit decodes in hardware — smooth, no
  stutter. Up to 1080p; the cap is in Settings.
- Live streams.
- A fallback: should YouTube stop serving a video the usual way, the app gets it through the
  TV client (needs signing in).
- Subtitles (CC button): in your chosen language; if there are none, an automatic
  translation; if that's unavailable too, English. Any track can be picked in the player menu.
- Chapters: named segments on the seek bar and a list under the video — a tap jumps to the
  chapter.
- Videos for a channel's paying members only can be hidden.
- Like and dislike (when signed in); dislike counts come from an open dislike database.
- Downloads for watching offline.

**A player made for the car**
- A big Play button; double-tap the left/right half of the video to skip 10 seconds
  back/forward.
- The Play/Pause button on the BYD steering wheel (pressing the volume knob) works both on
  screen and in the background.
- "Sound only" to listen to a video like a podcast, and an equalizer. With YouTube Premium,
  better sound: about 256 kbit/s instead of 128 (Settings → "Premium sound").
- Loudness levelling: videos and tracks play equally loud, no reaching for the knob (can be
  turned off in Settings).
- Minimise the app and a video keeps playing as sound only, without spending traffic on the
  picture. Settings offer pause or sound with picture instead.
- When the car starts, the last video or track opens paused, 5 seconds before where you
  stopped.

**Music**
- Jams and mixes (endless selections), radio from any track, and a queue that keeps
  loading itself.
- Charts, genres and moods, new releases.

**Account** (optional)
- Sign in with a code on your phone; several accounts; subscriptions, history, playlists,
  Watch later. Without signing in everything works except personal lists and likes.

**Other**
- Interface in Kazakh, Russian and English, chosen in Settings.
- A traffic counter for this and last month — handy on mobile data in the car.
- Updates itself, see below.

## Requirements

| | |
|---|---|
| Android | 10 or newer |
| CPU | `arm64-v8a` (all modern head units and tablets) |
| Screen | landscape, 1280×720 or larger |
| Memory | 3 GB RAM or more |

Built for BYD DiLink head units; also works on tablets. Phones in portrait orientation are not
supported.

## Installing

1. Download [`StreamTube.apk`](../../releases/latest/download/StreamTube.apk) — right in the
   head unit's browser, or on a computer and then copy it to a USB stick.
2. Open the file on the device (browser → Downloads, or a file manager → the USB stick).
3. Android asks to allow installing from this source — allow it and tap Install.
4. Start Stream Tube. You can sign in right away or later in Settings.

## Updates

There's no need to install new versions by hand. Every 6 hours the app checks the latest
release here, downloads the APK, verifies its checksum and signing key, and shows a
"Version … available" window with the list of changes: Install or Later. After the update, the
first launch shows a single "What's new" window.

- Check right now: **Settings → Updates → Check now**.
- Turn off automatic checks: same place, the "Check and download updates automatically"
  switch.

The app only installs an APK signed with the same key as the installed version, so an update
can't be swapped on the way.

## FAQ

<details>
<summary><b>"App not installed" when installing over an older version.</b></summary>

The installed copy is signed with a different key (for example, someone built it themselves).
Uninstall it and install the APK from here; you'll need to sign in again.

</details>

<details>
<summary><b>The update doesn't arrive.</b></summary>

Tap Check now in Settings → Updates: it shows what the server answered. If it says GitHub
isn't responding, check the head unit's internet connection.

</details>

<details>
<summary><b>A video doesn't start or takes long to load.</b></summary>

Wait a few seconds — on a poor connection the app retries by itself. If videos often fail to
start or break off, turn on **Settings → "Play through the local proxy"**. If every video
fails, check for an update.

</details>

<details>
<summary><b>Uninstalling.</b></summary>

Like any app: Android Settings → Apps → Stream Tube → Uninstall. History, downloads and the
sign-in are removed with it.

</details>

## Privacy

The app collects no statistics and sends nothing to the author. History, downloads and sign-in
data are stored only on the device. The network is used for video and music, for SponsorBlock
and the dislike database (the video ID only), and for checking updates in this repository.

## Legal

An unofficial app, not affiliated with any video service. It is not sold and not distributed
through app stores.

The app uses code from [Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)
(© 2026 Avaneesh Inamdar, MIT license); the license texts are in the app, on the About screen.
