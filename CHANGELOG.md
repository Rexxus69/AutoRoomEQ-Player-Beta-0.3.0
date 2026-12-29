# Changelog

## 0.3.8-beta - 2026-12-29

### Headphones
- Built-in profiles rebuilt from AutoEq measurements: 24 of 25 had wrong values. An invented profile is replaced automatically; if you had edited it, your version stays as "Preset you changed". 7Hz Dihexa removed (no AutoEq measurement)
- Online index: all 8,850 measurements (5,057 before), recommended measurement first
- Internal EQ computed from the measured (raw) curve towards the original target. Targets: AutoEq's choice or original Harman (in-ears). The former JM-1, IEF and Neutral targets were removed
- Bass (-9…+6 dB) and treble (-6…+6 dB) sliders, valid for every headphone
- Search box no longer loses or swaps letters when typing fast

### Room EQ
- Measurements stored with their filter: "Use this measurement" and "Recalculate without measuring". Measurements of older corrections are recovered from the recordings still on the phone, when possible
- Before / after / target graph (average, left, right) with touch readout
- Sweep: interruptions, late outputs (Bluetooth included) and microphone clipping are detected; the sweep is repeated or refused with an explanation
- Filters converted to the track sample rate with a windowed-sinc converter: 0.00 dB of error (up to 5.2 dB before with minimum phase)
- Left/right balance computed on the level after the filters; no boost below the natural low-frequency limit of the speaker
- Native FIR engine: exact also with left and right filters of different length

### Playback
- USB DAC: the end of the tracks is no longer lost (7.7 s with MP3), pause and resume at the exact point
- USB DAC: real bus speed read from the phone (cheap adapters stayed silent), conversion to a rate the DAC accepts, automatic resume after a DAC stall
- Gapless tracks, also inside single-file albums with CUE; pause between different sample rates from 0.8 to 0.05 s (Android output)
- No silence when turning the correction on, changing filter or level; gradual volume, ReplayGain and headphone EQ changes
- FLAC seek went to twice the requested point: fixed
- Web radio: reconnects after a closed connection, a stalled network or a Wi-Fi drop
- Unplugging the headphones pauses the music; audio focus and phone calls handled as Android asks
- "Open with" from a file manager plays the chosen track

### Network
- Media renderer (DMR): end of track, next track, seek, real position and duration, unreachable server
- Casting: no unexplained pauses when loading a correction, no empty first track, music back to the phone (paused, same point) when the renderer is switched off

### UI
- Black screen after two quick taps on the back arrow and the X: fixed
- App closing at the first playback from the web remote: fixed
- More readable greys and sliders; measurement and radio messages in English, Italian, French and German
- "Credits and open source licences" page

### Beta statistics (opt-in)
- After you accept the new text, the first report is sent at once, then when you leave the app and every hour if there is something new. Testers who accepted the weekly text stay weekly
- Errors counted once instead of every 30 s

## 0.3.7-beta - 2026-12-07

### Renderer volume in the background
- Phone volume keys and Android's volume panel control the UPnP/DLNA renderer volume while casting, with any app in front (MediaSession with remote volume, like Chromecast apps)
- Fallback: if another app takes the keys, the phone media volume change is redirected to the renderer and the phone volume restored
- Vol −/+ buttons and current level in the cast notification
- Volume read from the renderer every 3 s also while connected and idle: the slider follows the device knob/remote/web page
- Single-thumb volume slider

### Other apps' audio to the renderer (Android 10+)
- Switch "Audio of other apps → this renderer" in the renderer dialog: playback capture → player → renderer
- With a RoomEQ correction the audio is corrected; without one (no FIR, switch off, Pre DSP correcting) it is passed through unchanged (unity FIR)
- A capture already running towards the phone is moved to the renderer when the switch is turned on
- "Close" renamed "Hide (keeps casting)"; "no FIR" note no longer looks like an error
- EQ/PRE label computed also on idle connections

### System-wide correction
- Automatic start with the player in Corrected + RoomEQ (once per app start, only when set up; a manual turn-off or a refused consent disables it until turned on again)
- Low-latency switch always enabled, restarts a running correction; visible disabled-state colours for all audio-settings switches

### Vovofox AP-05S
- Device volume (knob) through its WebSocket API, live value from its status notification
- Automatic recovery of upmpdcli "Action Failed" (501) by switching input away and back to UPnP, then retry
- No automatic volume changes on connect
- Known firmware limit: the UPnP screen volume bar does not follow network volume changes

### RoomEQ
- Presets store and reload their stereo L/R FIR; missing or invalid FIR is not applied; clearing presets deletes their FIR files
- Advanced per-band aggressiveness stored in the profile metadata; up to 65536 taps on the mono path

### UI
- New texts translated (EN/IT/DE/FR)

## 0.3.6-beta - 2026-11-24

### Streamer mode
- Full-screen landscape player for a phone dedicated to the hi-fi; optional Home app (launcher) so it starts at boot
- Analogue VU meters (blue backlit / studio cream) after 20 s idle, time-aligned with the audio output
- Radio (favourites, recent), Library (folders, play all), Network and Correction pages inside the streamer
- Single volume control: DAC hardware volume on USB direct, Android media volume otherwise

### System-wide correction (Android 10+)
- RoomEQ FIR applied to other apps' audio (playback capture); apps that forbid capture are untouched
- Low-latency mode (minimum-phase FIR, small blocks) for video apps
- One-time setup through the phone's Wireless debugging, no PC needed (Android 11+)

### Network
- UPnP control point: play on UPnP/DLNA renderers (OpenHome queue or UPnP AV), renderer volume, transport controls
- RoomEQ correction applied to local files sent to the renderer

### Compatibility
- minSdk 24 (Android 7.0), armeabi-v7a native libraries, AAudio loaded at runtime
- Let's Encrypt root certificates bundled for Android 7 HTTPS
- USB hosts that never complete isochronous transfers are detected and remembered: playback uses Android's USB route
- Web radio: no hang with AAC/ADTS streams on old extractors, faster decode loop, output started once, network/buffer diagnostics

### UI
- App colour: System (Material You) or fixed palettes, applied to accent and backgrounds of player and streamer
- New Home feature list; new texts translated (EN/IT/DE/FR)
- Web remote: full parity with the app (radio memories, play all/shuffle, queue, playlists, audio settings, UPnP cast, track tools, Music ID/Flow, downloads, output options)
- Beta statistics (opt-in): device, USB DAC, feature use, listening minutes, library formats, errors and crashes; consent asked again

## 0.3.5-beta - 2026-10-14

### DSD
- DSF / DFF playback (DSD64, DSD128 and higher)
- DSD → PCM conversion (default, any DAC; correction and volume available)
- DoP to DoP-capable USB DACs (experimental, opt-in, automatic fallback to PCM)

### CUE sheets
- One-file albums with CUE split into tracks (external .cue, FLAC CUESHEET tag and block)
- "Add a music folder" in the library: finds external .cue and DSD files hidden by Android 13+

### Output
- DAC volume slider with USB direct: hardware volume (stays bit-perfect) or software volume with TPDF dither
- Correction remembered per output (USB DAC, wired, Bluetooth, speaker) and restored on switch

### Library
- Library shown in seconds, full storage/microSD search completes it in the background
- Higher limits for the storage/microSD search (large cards were cut)
- "Add a music folder" reads every audio file Android does not list
- Library report (counts only) to copy into a GitHub issue

### Network
- UPnP/DLNA media server: the library can be browsed and played from PC, network players and apps (opt-in)

### Audio settings
- ReplayGain Off / Track / Album with preamp (ReplayGain and R128 tags; untagged tracks measured with EBU R128 and cached; peak-limited; applied by the DAC volume control when available, so playback stays bit-perfect)
- Upsampling on USB direct: ×2, ×4, 96 or 192 kHz, linear or minimum phase
- Sleep timer: 15 / 30 / 60 min or end of track

### Widget and lock screen
- Home screen widget with artwork and controls, updated also with the app closed
- Album artwork on the lock screen and in the notification

### Headphones
- Crossfeed Off / Light / Medium / Strong (bs2b model)

### Streaming
- FLAC-in-Ogg radios (e.g. Radio Paradise FLAC) play through the integer FLAC decoder
- Radio buffering: real prebuffer, reserve kept in memory, clean refill on network stalls

### Artwork and metadata
- Online artwork search starts at once, in parallel with the fingerprint
- Stricter cover matching (no generic folder names as album, exact song match without artist, recognised metadata used for the cover)
- PDF booklet cover for the playing track (also microSD), preferred over online covers
- MusicBrainz badge only on a real match
- Composer / genre / artist from file tags filled in progressively and kept across rescans

### Player
- Quality check with spectrum chart, single status badge on the artwork
- Faster, clean seek in MP3, AAC/M4A, Ogg, Opus
- Library keeps view and search when switching to the player and back
- Output memory no longer flips during a USB session reopen

### Other
- Bit-perfect badge explains why playback is not bit-perfect; tap to open the quality check
- Messages and notifications follow the app language everywhere
- TPDF dither when samples are recomputed on USB direct

## 0.3.4-beta - 2026-10-13
### AutoRoomEQ Desktop (Windows)
- Pairing with AutoRoomEQ Desktop: built-in QR reader or 6-digit code
- Remote for the PC player, on home Wi-Fi and on mobile data
- Two-way exchange with the PC: RoomEQ presets, playlists, favourites, microphone calibration
- "Send the link to your PC" to share the download link of the Windows app
### Library
- Fixed empty or incomplete library with music on microSD (seen on Realme and Huawei)
- Saved library shown at once and refreshed in the background at every start
- Faster first scan: composer and genre read afterwards, in the background
- Music not indexed by Android is found on storage and microSD and indexed
- DSF/DFF, APE, WavPack, MKA and TAK files listed
- Music access: the button asks again, or opens the app settings if access was denied for good
### Quality check
- Direct playback check for DAPs: unmixed PCM at 44.1 / 96 / 192 kHz on the output in use
- Android 14+: shows whether the bit-perfect mixer is offered for the connected USB DAC
- Playback chain: "Android output (no USB DAC)" for phone speaker and wired headphones
- Technical detail no longer cut off
### Other
- New app icon
- The whole interface follows the language chosen in the app
- RoomEQ texts updated for the 2.1 engine, scenario names translated
- Synced lyrics: offset buttons moved right above the lyric line

## 0.3.3-beta - 2026-09-25

### Room correction (aligned with AutoRoomEQ Web 2.1.4)
- The RoomEQ engine now follows the web app step by step: impulse-response window (20 ms fade-in, flat, half-Hann tail) starting 2 ms before the peak, single 700 ms analysis window, 1/6-octave power smoothing on 2400 log points.
- Psychoacoustic presets with the web values: intensity blend (Natural 60 %, Balanced 75 %, Precise 85 %), boost/cut limits, three-band aggressiveness and LF/HF smoothing. Custom works like the web "Expert" mode.
- Full error loop: modal/non-modal transition, frequency-dependent boost and cut caps, up to 6 notches on room modes, coherence and spatial weighting.
- Defaults as the web "Balanced" preset: 50-16000 Hz, Flat target, 32768 taps at 48 kHz. Saved correction settings are reset once to these values.
- Group-delay correction from a loudspeaker high-pass model (one all-pass shared by L/R below 500 Hz, no longer doubled); skipped in minimum phase.
- Multi-position: positions are power-averaged with spatial weighting and the FIR is designed once.
- Gain staging like the web stereo export: common scale with -1 dB headroom, L/R balance from the measured levels, no extra pre-amp.
- Microphone calibration file applied to the measurement; time-alignment (ITC) applied in full with a 0.2 ms dead band.
- Sweep 5 s at -6 dBFS with 20 ms fades; anti-alias filtering when the FIR is resampled to a lower rate; clean switch from Bypass to Corrected.

### Headphone correction
- Loudness match now works in the main playback engine: the perceived level change of the correction is estimated with ITU-R BS.1770 K-weighting over a pink-noise spectrum, and the louder side (usually Bypass) is attenuated. Previously the switch only mirrored the manual pre-gain.
- Earbuds detected as a separate category from the AutoEQ path.

### Sources and search
- New source-independent pipeline: TrackIdentity, TrackMatcher (title, artist, duration, album, ISRC, version markers, typo tolerance) and ProviderManager (parallel search, per-provider timeout, fallback by priority).
- Internet Archive, Wikimedia Commons and Audius adapted as providers; catalogs are no longer queried during live-radio searches.
- Personal server provider using the Subsonic API with `format=raw` streams and token authentication (password not stored).
- Provider enable/disable and order are saved.
- "Identify track" hands the microphone off to Shazam or Google (whichever is installed), then searches the recognized title across the sources. No paid or unofficial recognition API is used.
- Spoken content (voice messages, interviews, audiobooks, lectures) filtered out of catalog results; optional "Verified music only" filter.

### Downloads and quality
- Shared download manager: queue, retries with backoff for network/5xx errors, HTTP Range resume, cancel, MediaStore import with title/artist/album.
- Quality check: container and format read from file bytes; spectral edge detection for lossy-sourced "lossless" files and upsampled hi-res; extension/content mismatch warning.
- Extension-less on-demand streams (Audius) are cached before playback; the HTTP stream buffer no longer overwrites unread data.

### Remote, UPnP and safety
- Pairing token required for `/remote/*` API calls; UPnP control endpoints unchanged.
- Fallback to a free port when 49152 is busy; read timeout for idle clients; artwork cache capped at 24 MB.
- RoomEQ FIR import: FFT peak-gain analysis, rejection above +24 dB, normalization to 0 dB peak.

### USB direct
- Discarded URBs are reaped regardless of their error status and kept alive until the kernel returns them; previously they could be freed while still owned by usbfs, corrupting the heap after a track change (SIGBUS in unrelated code).
- Alternate setting only via USBDEVFS_SETINTERFACE, with retries through alt 0; the raw control-transfer fallback left usbfs on the old setting (ENOENT on iso submit, seen on UMC204HD).

### Localization and UI
- Streaming results filter (All / Lossless / Compressed); video renditions, thumbnails and MIDI excluded from catalog results.
- Headphones button opens the active headphone profile.
- Automatic app language from the system language list with manual override.
- German and French resources repaired (double-encoded UTF-8) and 30 untranslated strings translated; engine error messages localized.
- Library views memoize filtering/sorting; listening statistics saved every 30 s.

### Player
- Quality check available for any track from the player (library included), with the playback chain: processing, input vs output format, resampling, bit depth, output device and bit-perfect status. The output device is read from the USB bus, so it stays correct while USB direct owns the DAC.
- Low-rate files upsampled by integer factors; MP3 files with leading tags or damaged headers recovered where possible, with a clear message for unreadable files.
- Album-art frame: rounded bottom corners.

### Playlists
- User playlists: create, rename, reorder, delete; add tracks with the + button in the library or from the player.
- M3U/M3U8 import and export (matched to the library by path, folder and file name, or artist and title).
- Automatic playlists: recently added, most played this month, favourites, not played for a while, never played; single tracks can be removed from each list and restored.

### USB direct (continued)
- Clock set before arming the streaming interface on UAC2, with a USB reset when the DAC stops answering after a clock change; in-session sample-rate change; connected DACs kept awake to avoid autosuspend.
- Known: the Behringer UMC204HD can still fall back or start silently after a rate change.

### Library
- "Parent folder" bar always visible above the folder list, with the destination folder name; the back gesture also goes up one level.

### Updates
- Automatic update check against the GitHub releases (at start-up and every 12 hours): download inside the app, SHA-256 check against the release notes, installation through the standard Android installer. "Check for updates" link in Home.

### Other
- Anonymous beta statistics as part of the testing programme (asked on first launch, can be changed or withdrawn from Home).
- Added an easter egg 🥚

### Validation
- 114 unit tests passed (matcher, provider manager, download queue, quality check, FIR safety, language, loudness, playlists and M3U, low-rate/MP3 recovery, spoken-content filter, DSP, RoomEQ engine, update parsing).
- Debug and beta builds compiled; beta APK R8-minified and obfuscated. SHA-256 14F165863214FDC645B3B8A036A205ED792974E686332F206985D51108DC0753.
- Installed and started on Motorola moto g84 5G (Android 15); wider device testing via the feedback form.

## 0.3.2-beta - 2026-09-09

### Library scanning

- Request audio-library permission when Player is first opened and start scanning after permission is granted.
- Avoid querying Android 10+ MediaStore columns on Android 8/9.
- Inspect audio entries even when Android has not marked them as music, while excluding system ringtones, alarms and notifications and validating usable audio files.
- Add scan counts and failure logging for device-specific diagnosis.

### Online headphone profiles

- Show matching AutoEQ headphone models, measurement source and category before import.
- Import or generate EQ only after the user selects a result.
- Improve model-name ranking and use the selected result path for cached-profile lookup.
- Reject searches containing no usable search terms.

### Localization

- Add English, Italian, French and German resource strings for the new search controls, results, categories, targets and AutoEQ errors.
- Verify matching string keys across the four Android resource sets. This is not a full visual translation audit of every existing screen.

### Validation and open checks

- Clean-install test on Motorola moto g84 5G, Android 15: 693 MediaStore audio entries inspected, 692 valid tracks indexed, 127 albums displayed. No AndroidRuntime errors observed during this test.
- Matching-profile search confirmed working on the test phone.
- Debug build passed. Unit tests were blocked by a local Java/Gradle loopback issue.
- Obfuscated 0.3.2-beta packaging and release verification remain pending.
- Samsung Tab A7 scanning report remains under investigation. Android version and internal-storage versus microSD details are needed; the Motorola result does not confirm a fix on this tablet.

## 0.3.1-beta

- Global library search by title, artist, composer, album, genre, filename and folder.
- Android library views aligned with HTML Remote: Albums, Tracks, Favorites, Most played, Artists, Composers, Genres and Folders.
- Remote library artwork, playback navigation, favorites, most-played views and RoomEQ WAV import.
- Visible, shareable Renderer and Remote addresses.
- UPnP, web-radio and stream-metadata improvements.
