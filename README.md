# Music for Android

A music player for Android 14+ that plays the songs on your phone and streams from YouTube Music, in one app,
with a companion app for Wear OS watches and voice commands on both.
A native Android app with no ads and no account.

This repository holds the signed release APKs and the update manifest. The app's source code lives in a separate repository.

**[Download the latest release](https://github.com/Om-Doiphode/musicplayer-releases/releases/latest)** · [All releases](https://github.com/Om-Doiphode/musicplayer-releases/releases)

## Features

### Listen
- **One library**: the songs on your phone and YouTube Music side by side, in search, playlists and the queue.
- **Home charts**: YouTube Music's top songs today and this week, charts by language, new albums, singles and music videos.
- **Search everything** from one box: songs, albums, artists, videos and playlists, with filters.
- **Artist, album and playlist pages** with Play and Shuffle; tap an artist's name to open their page.
- **What's this song?**: the mic button on Search recognises a song playing nearby and plays it.
- **Voice commands**: tap the voice button on Home or Search and say what you want (see [Voice commands](#voice-commands)).

### Now Playing
- Big artwork on a blurred background coloured by the cover, with an immersive full-screen view and a visualizer.
- Shuffle, repeat one, 5-second skip, playback speed (0.5x–2x, voices keep their pitch) and a sleep timer.
- Gapless playback, with optional crossfade between songs.
- **Play On**: pick the speaker, Bluetooth or cast device.
- Gestures on the cover: swipe for lyrics or to skip, double-tap to like, long-press for actions.
- Shows each song's format and quality.
- **8D audio** that circles the music around your head on headphones.
- **Music Haptics**: feel the beat as the phone taps along with the music, a deep thud for kicks and lighter taps in quiet parts.
- Controls in the notification, on the lock screen and on headset buttons.

### Lyrics
- Time-synced lyrics that scroll with the song; tap a line to jump to it.
- **Karaoke mode** highlights each word as it's sung, with duet sides and backing vocals.
- Translation shown under each line, done on the phone (each language downloads once, then works offline); also for Hindi written in English letters.
- Share a lyric as an image card, or long-press a line to copy it.
- Lyrics on the lock screen, and as captions on music videos.

### Music videos
- Switch between **Song** and **Video** when a song has an official music video.
- Full screen, picture-in-picture, quality choice (360p–1080p or Auto), swipe for brightness and volume, and a screen lock.
- Save videos to watch offline.

### Queue and playlists
- Play next, add to queue, drag to reorder; swipe right to play next, left to remove (with Undo).
- **Recommended**: when the queue ends, similar songs keep playing (can be turned off).
- Liked Songs and your own playlists.
- **Download for offline**: songs are saved as tagged `.m4a` files with cover and lyrics, so other apps can play them too.

### Share
- **Share song**: send the song playing (or any song, from its **···** menu) as a link that opens in YouTube Music.
- **QR codes for playlists**: the QR button on a playlist, album or chart page shows a code friends can scan with their
  phone camera to open its songs on YouTube, or share the link. No app or account needed on their side.
- On the watch, **Share song** and **Share as QR code** show the code on your wrist, ready to scan.

### Voice commands
Tap the voice button on Home or Search (or the mic on the watch) and say what you want:

| Say | What happens |
|---|---|
| "Play my workout playlist", "Shuffle my favourites" | Plays one of your playlists |
| "Play songs from Ae Dil Hai Mushkil", "Play songs by Arijit Singh" | Plays a whole album, film soundtrack or artist from YouTube Music |
| "Add songs from … to my queue" | Adds them to the queue instead |
| "Play Channa Mereya" | Plays the best match for a song |
| "Play something similar" | Plays songs like the one playing |
| "Add this song to favourites", "Remove it from favourites" | Likes or unlikes the song |
| "Play the next song", "Go back", "Pause", "Louder", "Shuffle on" | Controls playback |
| "What song is playing?" | Shows and reads out the title and artist |
| "Show the lyrics", "What's next" | Opens the lyrics or Up next |

On phones with **Gemini Nano** (for example recent Pixel and Galaxy phones), the phone app understands what you say
with Gemini Nano first, so you don't need the exact words above: "put on something chill for running" or "skip this
one, I'm bored of it" work too. It runs on the phone: nothing you say leaves it. Where Gemini Nano isn't available, or
can't make sense of what you said, the app falls back to its built-in commands, so the ones above always work.
Commands are in English.

### Your library
- Songs on your phone are found automatically, or only from the folders you choose.
- Covers and lyrics are read from the files, and looked up online when missing.
- **Your listening**: stats on what you play most.

### Look and feel
- Choose between a **Glass** look and **Material 3 Expressive**, in light or dark.
- Smooth motion: covers and album cards move into their pages.

### Watch app (Wear OS)
- **Plays by itself**: play music on the watch through Bluetooth headphones, with no phone needed. Stream from YouTube
  Music, search, browse For you and today's charts, and read lyrics, over the watch's own internet.
- **Downloads for offline listening**: download a song, an album or a whole playlist, chart or search to the watch
  (touch and hold a song, or **Download all** on a list). The watch downloads them itself, or the phone sends them over
  while the watch controls it; **Send to watch** on the phone does the same. **Menu → Downloads** shows how far they got,
  how much room your music takes and how much is free.
- **Old downloads go by themselves**: songs you haven't played for 30, 60 or 90 days are removed, or the least played
  ones once your music passes a size you choose (1–4 GB), and when the watch runs out of room. Liked songs and songs in
  Up next always stay.
- **Ambient & focus**: rain, nature sounds, white noise, focus music, meditation and sleep sounds in one tap, with
  **Stop after** (15 minutes to 2 hours) that sets the sleep timer as the sound starts. The music fades out gently at the end.
- **Remote for the phone**: play, pause, skip, like, turn the bezel for volume, tap seek and turn the bezel to move
  through the song, set the sleep timer, browse playlists and Up next.
- **Play on** switches between phone and watch, and the music moves along at the same spot.
- **Gestures** on Now Playing: swipe left or right to skip, up for Up next, down for lyrics, double-tap to play or pause,
  press and hold to like. A short guide shows them (Menu → Gestures).
- **Edit Up next**: touch and hold a song to play it next, move it or remove it; touch and hold a song in a playlist or
  search to queue it.
- **Lyrics** that light up word by word, in time with the music. **Always on** keeps them on screen while the song plays,
  dimmed to the line being sung on black after a few seconds; a touch brings the full screen back.
- **What's this song?** from your wrist, with or without the phone.
- **Voice commands** with the mic on Now Playing or in the menu (see above). The watch understands the commands above
  by itself; while Music is open on the phone's screen, the phone's Gemini Nano helps it with looser wording too.
- **Beat taps**: feel the beat on your wrist while the phone plays.
- A **Music tile** with play, pause and skip, and a Music icon on the watch face while music plays.
- Songs liked on the watch are added to Liked Songs on the phone when it's back in reach.

### Sync with the Mac
- Pair with the Mac version of the player to keep playlists, likes and history in sync.
- Hand playback over between the Mac and the phone with **Continue listening**.

### Updates
The app updates itself. It checks for a new version when it opens (at most twice a day) or from **Settings → Updates**,
verifies the download, installs it and then shows what's new. The phone passes each new version on to the watch, and
the watch also checks by itself when the phone isn't around.

### And more
- Send feedback from **Settings**: report a problem or suggest an idea.

## Install

1. On your phone (Android 14 or newer), open the [latest release](https://github.com/Om-Doiphode/musicplayer-releases/releases/latest) and download `musicplayer-N.apk`.
2. Open it and allow "Install unknown apps" for your browser or file manager when asked.
3. Later versions arrive through the in-app updater, with no need to come back here.

Play Protect may ask to scan the app the first time, since it isn't from the Play Store.

### Watch app

The watch app is `musicplayer-watch-N.apk` in the same release. Watches can't open APKs, so the first install is over
Wi-Fi from a computer with `adb`:

1. On the watch, turn on **Developer options → ADB debugging** and **Wireless debugging**.
2. Pair from the computer: `adb pair <ip:port>` with the code the watch shows, then `adb connect <ip:port>`.
3. Install: `adb -s <ip:port> install -r musicplayer-watch-N.apk`.

After that the phone keeps it up to date (the watch asks once before its first self-update).

## Built with

- Kotlin
- Jetpack Compose and Material 3
- Android 14+ (native app, no web view), and Wear OS 4+ for the watch
- Gemini Nano (on-device) for understanding voice commands

## Safe updates

Every update is signed and checked by the app before it's installed. If anything doesn't match, nothing is installed.

## Notes

- YouTube changes its internals from time to time, so streaming can briefly break until an update fixes it.
- Song recognition relies on an outside service and may stop working if that service changes.
- Gemini on the watch ("Hey Google, …") can't start this app's music; use the app's own mic instead.
- This is a personal project, not affiliated with YouTube, Google or Shazam.
