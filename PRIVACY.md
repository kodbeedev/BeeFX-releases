# BeeFX Privacy Policy

**Last updated: 4 August 2026**

BeeFX is an audio visualizer and video editor published by Kodbee. This policy
describes what the application does with your data. It covers the Windows and
Android versions of BeeFX.

## The short version

BeeFX has no account, no sign-in and no analytics. It does not collect,
transmit or sell personal information. Your songs, images, projects and
rendered videos stay on your device unless you deliberately use one of the two
network features described below.

## What BeeFX stores, and where

Everything BeeFX writes stays on your own device:

| What | Where |
|---|---|
| Projects you save | Wherever you choose to save them |
| The automatic draft of unsaved work | Application data folder |
| Your media library index, playlists and settings | Application data folder |
| Template previews and project thumbnails | Application data folder |
| Rendered videos | Wherever you choose to export them |

The application data folder is `%APPDATA%\com.kodbee\beefx` on Windows and the
app's private storage on Android. Uninstalling BeeFX leaves this folder in
place so your work is not destroyed by removing the program; you can delete it
yourself at any time.

## Files BeeFX reads

BeeFX reads audio, video, image, font and template files that you pick, or that
are inside a folder you point it at. It does not scan your device on its own,
and it does not upload any of these files.

On Android, BeeFX asks for media access permission for this purpose only. On
Windows it uses no special permissions.

## When BeeFX uses the internet

BeeFX works fully offline. There are exactly two features that make a network
connection, and neither runs unless you use it:

**1. Internet radio.** If you open the radio section, BeeFX downloads the
public station directory from `https://dir.xiph.org/yp.xml`, and playing a
station connects to that station's own stream. Those servers see the same
information any web request carries, such as your IP address. BeeFX sends them
nothing about you or your files.

**2. Cloud lyrics recognition (optional, off by default).** If you turn it on
and enter your own API key in Settings, BeeFX uploads the audio you are
transcribing to the OpenAI-compatible endpoint you configured — by default
`https://api.openai.com/v1/audio/transcriptions` — and receives the recognised
words back. That provider's own privacy policy governs what they do with it,
and the request is billed to your key, not to BeeFX. Leave this off, or use the
offline recognition option, and no audio ever leaves your device.

BeeFX never checks for updates, sends crash reports, or contacts any server
belonging to Kodbee.

## Children

BeeFX is a creative tool with no user-generated content platform, no messaging
and no advertising. It is suitable for general audiences.

## Changes to this policy

If this policy changes, the revised version will be published at this address
with a new date at the top.

## Contact

Questions about this policy: **kodbee.com@gmail.com**
