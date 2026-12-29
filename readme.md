# AutoRoomEQ Player - Beta 0.3.8

[![Version](https://img.shields.io/badge/version-0.3.8--beta-orange)](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/tag/v0.3.8-beta)
[![Downloads 0.3.8](https://img.shields.io/github/downloads/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/v0.3.8-beta/total?label=0.3.8%20downloads)](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/download/v0.3.8-beta/AutoRoomEQPlayer-0.3.8-beta.apk)
[![Total downloads](https://img.shields.io/github/downloads/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/total?label=total%20downloads)](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases)

AutoRoomEQ Player is an Android audio player focused on high-quality playback, DSP correction, USB DAC use, UPnP playback and browser-based control.

## Beta testers: 3 steps

> **Taking part in this beta includes anonymous usage statistics.** The beta is a testing programme: the app sends anonymous numbers when you leave it and every hour if there is something new (see [Privacy](#privacy)) so the features can be tuned on real devices. The app asks you to confirm on first launch and you can withdraw at any time from Home, which also deletes what was sent. If you don't want to share any statistics, please wait for the stable release.

1. **Before downloading**, open the [Beta feedback form](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/issues/new?template=beta-feedback.yml) and fill in **Section 1: device model and Android version**.
2. [Download the 0.3.8 beta APK](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/download/v0.3.8-beta/AutoRoomEQPlayer-0.3.8-beta.apk) and install it.
3. Use the app, then complete the same form: what worked, **the problems you found** (a list of typical problems is provided) and **your suggestions**.

## What's new in Beta 0.3.8

### Headphone correction, redone
- 24 of the 25 built-in profiles had wrong values: they are now computed from **real AutoEq measurements** (24 models; the 7Hz Dihexa is gone because AutoEq has no measurement of it)
- Online search now sees **all the 8,850 AutoEq measurements** (it saw 5,057: oratory1990 and crinacle were missing), with the recommended one first
- **Bass and treble** sliders for your own taste, on top of any headphone correction

### Room EQ: saved measurements and graph
- Every measurement is kept: **recalculate the filter with other settings without measuring again**
- **Before / after graph** against the target, per channel or averaged
- A measurement disturbed by a skip, a late output or a clipping microphone is now **detected, repeated or refused**. Before, it could be accepted with errors of about 20 dB
- Filters stay exact at every sample rate (up to 5 dB of error before on hi-res tracks)

### Playback
- **USB DAC**: MP3 tracks lost their last 8 seconds and pause skipped as many. Fixed
- **Cheap USB-C adapters** that accept 48 kHz only now play
- Tracks of an album play **without gaps**; corrected / original comparison without silence
- **Web radio reconnects by itself** after a network drop

### Network
- **Phone as a network player** (BubbleUPnP, foobar2000…): end of track, next track, seek and position now work
- More reliable casting: no unexplained pauses, no empty first track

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
- Beta only: on first launch the app asks whether to send anonymous usage statistics: phone model, Android and app version, the USB DAC in use and its sample rates, how often the features are used, listening minutes by source, number and formats of the tracks in the library, accuracy figures, technical errors or crashes, and a random install code. If you accept, the first report is sent at once, then when you leave the app and every hour if there is something new; testers who accepted the earlier weekly text stay weekly. No titles, artists, file names, searches, stations, position or IP addresses are stored. You can change your choice from the Home screen; withdrawing consent also deletes the reports already sent.

## Validation
- APK minified and obfuscated with R8, resource shrinking enabled
- SHA-256: 0E9BAD3181113A58997630586077DF5D5D345DBACA1095A779C42EFAAA19139D
- Wider device testing: please help with the [feedback form](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/issues/new?template=beta-feedback.yml)

## Download
**[Download the latest APK](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/latest/download/AutoRoomEQPlayer-beta.apk)** (always the newest version)

[Download AutoRoomEQ Player 0.3.8 Beta APK](https://github.com/Rexxus69/AutoRoomEQ-Player-Beta-0.3.0/releases/download/v0.3.8-beta/AutoRoomEQPlayer-0.3.8-beta.apk)

The Remote works on the same local network as the player. The app displays current URLs because local IP addresses can change. If Android reports a signature conflict with a previous beta, uninstall the previous build before installing this APK.

## Trademark
© DSPxLab — AutoRoomEQ. Freeware beta for testing: all rights reserved. Redistribution and reverse engineering are not allowed. Source code is not public.
