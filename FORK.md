# Fork notes

**fmusic** (`caruno-git/Revera`) is a modified GPL-3.0 fork of [Myspoti](https://github.com/kota-zo/myspoti) / [kota-zo/Orpheon](https://github.com/kota-zo/Orpheon), named as the origin per the project's GPL-3.0 notice (`LICENSE`, `AGENTS.md`).

Modifications in this fork:

- Rebranded package and app labels to **fmusic** (`app.revera.dev` across all debug and release builds, updates via `caruno-git/Revera`; APK signing cert `CN=Android Debug, O=Android, C=US`, alias `androiddebugkey`, `SHA-256: 2168918614771421e3247050597896923591cf147edd0ee23bdbd96768a24dac`).
- Visible downloads saved in `Download/fmusic` (the folder is moved from the app's previous name, `Download/Revera`, and both `Download/Orpheon` and `Music/Orpheon` are still read).
- Lyrics and cover embedded in the downloaded file (USLT+SYLT / APIC for MP3, ©lyr / covr for M4A, Vorbis LYRICS + PICTURE + `.lrc` sidecar for FLAC), before the public scan or the private encryption.
- A lyrics badge in the track rows (checked over Wi-Fi only, cached).
- Server-verified profile badges and launcher icons (`ECDSA P-256`).
- Rust ARM64 CDN audio transport (`orpheon-audio-transport`) and Compose backdrop rendering optimizations.
- Login flow and diagnostic log improvements.
- YouTube Music as an Android music account: Home, library, account mutations, web playback, native queue, background playback, lyrics position, downloads through extensions and online radio after downloaded songs. Radio after a playlist is a separate opt-in; recommendation shelves are excluded from the playlist itself.
- YTM document-start ad filtering adapted from uBlock Origin/uAssets, with source revisions and license notices in THIRD_PARTY_NOTICES.md.
- Immersive regular cover sizing (maximum 45% of the former expansion range) with a separate full-screen switch, and Russian display/thermal-setting translations.

Upstream license (GPL-3.0) and credits are kept unchanged.

## Releases and updates

A release is a `v*` tag on this repository (`v1.2.0`, `v1.2.1-beta.1`), pushed after the change is on
the branch it ships from:

```
git tag v1.2.0 && git push origin v1.2.0
```

The `Android` workflow then runs the tests, builds the app (`assembleRelease`), and publishes
`fmusic-<version>-ARMv8.apk`, `-ARMv7.apk`, `-universal.apk` and `-TV.apk` on the tag's release, with
that version's `CHANGELOG.md` section as its description. The APKs are signed with the fixed debug key
in `ci-tools/debug.keystore` (the workflow passes `-PdebugSigned` when the upstream's release-key
secrets are absent), which is the key every build of this fork carries: each release installs over the
previous one, over the test builds, without uninstalling or losing data.

The app reads that list itself, from `https://api.github.com` and the repository the build was made
in (`-PupdateRepo="$GITHUB_REPOSITORY"` — a rename of the repository needs no change here; local
builds default to `fadi5678908/Revera`), and offers the newest release above its own `versionName`: a
stable build takes releases, a `-beta` build takes pre-releases. One check an hour at most, so
GitHub's unauthenticated limit is never reached.
