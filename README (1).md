# Slate Browser

A customisable Android browser with a built-in download manager, proxy support and profiles. Built with Kotlin, Jetpack Compose and Android System WebView.

## Features

**Browsing**
- Tabs, tab groups and incognito
- Bookmarks, history and reading list
- Reader mode, find in page, desktop site and translation
- Read aloud, clean mode and block area

**Downloads**
- Multi-threaded downloads with pause and resume
- Video detection with download options

**Privacy and network**
- Ad and tracker blocking
- HTTP, HTTPS and SOCKS5 proxy profiles
- Optional timezone and language matching for the proxy
- Preset and custom user agents
- Separate profiles with their own cookies (supported devices)

**Customisation**
- Editable toolbar, menu and gestures
- Light and dark themes

## Install

1. Open the [Releases](../../releases) page.
2. Download the latest APK.
3. Open it and allow installation from this source if asked.

If an update fails to install, the signing key may have changed. Back up your data before uninstalling the old version.

## Known limitations

- Chrome extensions and Chrome Sync are not supported.
- Google may block account sign-in.
- DRM-protected and YouTube videos cannot be downloaded.
- Some pages may occasionally load blank. Restarting the app usually helps.
- Proxy and location matching do not make you anonymous or undetectable.

## Build from source

Run the **Build APK** workflow under the **Actions** tab, then download the APK from the run's artifacts.

## Feedback

Found a bug? Open an [issue](../../issues) with your Android version, device model and steps to reproduce it.
