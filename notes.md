A professional editor, built on the same workspace.

## Install

**Windows 10/11, 64-bit** — download `BeeFX-1.0.0-windows-x64-setup.exe` and
run it. One file: the app, the ffmpeg it renders with, and the Visual C++
runtime it links against — nothing to install first. Windows may show
*"Windows protected your PC"* because the installer is not signed with a paid
certificate yet; choose **More info → Run anyway**.

**Android** — download `BeeFX-1.0.0-android.apk` and open it on your phone.
Android warns about installing from an unknown source, as it does for anything
not from the Play Store.

## What's in this release

**Transitions, keyframes and layer presets.** A clip can dissolve, dip, slide
or wipe into the one before it, timed against the footage rather than typed in
seconds. Any value on a layer can carry keys, moved and eased like every other
setting. A look can be saved from one layer and applied to another.

**Six spectrum looks, with real customisation.** Bars, ring, polygon, wave,
ribbon and neon — with colour taken from the artwork, glow, and lighting
controls that mean something, not a wall of sliders.

**Lyrics, simplified.** Font choice, professional styles and animation, in far
fewer taps than the panel used to take.

**A timing choice, not a fixed default.** A clip shorter than the track can
play once and hold, or repeat to fill it — the choice is on the layer, not
buried in a setting nobody finds. Audio clips can loop the same way.

**Rendering that finishes, and can be stopped.** Frame prefetch keeps a video
background from crawling; cancelling actually cancels, mid-frame; the app
warns before an action would throw a render away.

**One workspace throughout.** The materials down the left, the picture in the
middle, its settings on the right, the arrangement across the bottom — nothing
sends you somewhere else to add a song or choose an effect.

**Kodbee branding**, and a developer page in Settings.

## Notes

BeeFX has no account, no sign-in and no analytics, and works offline. Nothing
here contacts a server unless you turn on cloud lyrics recognition with an API
key of your own. See the
[privacy policy](https://github.com/kodbeedev/BeeFX-releases/blob/main/PRIVACY.md).

Your projects live in `%APPDATA%\com.kodbee\beefx` on Windows and are left
alone when you uninstall.

Something wrong? [Open an issue](https://github.com/kodbeedev/BeeFX-releases/issues)
or email info@kodbee.com.
