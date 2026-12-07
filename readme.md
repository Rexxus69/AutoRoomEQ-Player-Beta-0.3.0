# AutoRoomEQ Player - Beta 0.3.7

[![Version](https://img.shields.io/badge/version-0.3.7--beta-orange)](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/tag/v0.3.7-beta)
[![Downloads 0.3.7](https://img.shields.io/github/downloads/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/v0.3.7-beta/total?label=0.3.7%20downloads)](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/download/v0.3.7-beta/AutoRoomEQPlayer-0.3.7-beta.apk)
[![Total downloads](https://img.shields.io/github/downloads/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/total?label=total%20downloads)](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases)

AutoRoomEQ Player is an Android audio player focused on high-quality playback, DSP correction, USB DAC use, UPnP playback and browser-based control.

## Beta testers: 3 steps

> **Taking part in this beta includes anonymous usage statistics.** The beta is a testing programme: the app sends anonymous numbers once a week (see [Privacy](#privacy)) so the features can be tuned on real devices. The app asks you to confirm on first launch and you can withdraw at any time from Home, which also deletes what was sent. If you don't want to share any statistics, please wait for the stable release.

1. **Before downloading**, open the [Beta feedback form](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/issues/new?template=beta-feedback.yml) and fill in **Section 1: device model and Android version**.
2. [Download the 0.3.7 beta APK](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/download/v0.3.7-beta/AutoRoomEQPlayer-0.3.7-beta.apk) and install it.
3. Use the app, then complete the same form: what worked, **the problems you found** (a list of typical problems is provided) and **your suggestions**.

## What's new in Beta 0.3.7

### Network player volume from anywhere
- While casting to a UPnP/DLNA renderer, the **phone volume keys control the renderer even with the app in the background** or another app on screen (like a Chromecast)
- **Vol −/+ buttons and the current level in the cast notification**
- **Two-way sync**: the app's slider follows the device's own knob, remote or web page, also when nothing is playing

### Any app's audio to the network player, with or without correction (Android 10+)
- New switch in the renderer dialog: **audio of other apps → this renderer** (RexTube, YouTube, Deezer, Prime Video…)
- With RoomEQ it arrives **corrected**; **without a correction it goes through unchanged**, so the network player works as the phone's speaker
- "Close" is now **"Hide (keeps casting)"**: closing the dialog never stops the music

### System-wide correction
- **Starts by itself** when the player is in Corrected mode with RoomEQ (one tap for Android's consent); stays off if you turn it off
- **Low latency (video)** can be changed at any time, with a clearly visible on/off state

### Network streamers
- Vovofox AP-05S: the app moves the **real device volume** and **automatically unblocks** a streamer that refuses commands
- EQ / PRE label right also when connecting with nothing in the queue

### RoomEQ presets
- Each preset keeps and reloads its own stereo filter; a preset without a valid filter is not applied

## Main features
- UPnP renderer mode
- HTML remote control on the local network
- Pairing with AutoRoomEQ Desktop (Windows): remote control and exchange of presets, playlists, favourites and mic calibration
- Local music playback with FLAC, WAV, MP3 and AAC
- Bypass and corrected playback modes
- USB DAC support with bit-perfect path detection where available
- Headphone correction profiles and editing
- RoomEQ FIR correction and WAV import from AutoRoomEQ Web
- Web radio, catalog streaming, personal server and downloads with quality check
- Music-library scan, metadata and album artwork
- In-player quality check with the full playback chain (input/output rate and bit depth, resampling, output device)
- Track recognition via Shazam or Google
- Playlists with M3U import/export and automatic playlists

## Privacy
- Some features learn from how you listen. Learning happens locally: listening data stays on the device, is never uploaded, and can be switched off and deleted at any time.
- Beta only: on first launch the app asks whether to send anonymous usage statistics once a week (counts and accuracy figures, app and Android version, a random install code). No titles, files, searches or IP addresses are stored. You can change your choice from the Home screen; withdrawing consent also deletes the reports already sent.

## Validation
- APK minified and obfuscated with R8, resource shrinking enabled
- SHA-256: 194C19E2073F29175A343D37B4CBE42D778A9CB2B409E7EFEEE4BFB8AB54C0FE
- Wider device testing: please help with the [feedback form](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/issues/new?template=beta-feedback.yml)

## Download
**[Download the latest APK](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/latest/download/AutoRoomEQPlayer-beta.apk)** (always the newest version)

[Download AutoRoomEQ Player 0.3.7 Beta APK](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/download/v0.3.7-beta/AutoRoomEQPlayer-0.3.7-beta.apk)

The Remote works on the same local network as the player. The app displays current URLs because local IP addresses can change. If Android reports a signature conflict with a previous beta, uninstall the previous build before installing this APK.

## Trademark
© DSPxLab — AutoRoomEQ. Freeware beta for testing: all rights reserved. Redistribution and reverse engineering are not allowed. Source code is not public.
