# Rusty Play

**Created by Raj** · Independent Rust music player for Windows and Android

Rusty Play is an original project built in Rust with Dioxus, CPAL and Symphonia. Version 0.2.0 introduces a charcoal and rose Liquid Glass interface, real embedded local artwork and tags, responsive music-first layouts, subtle player animations and consent-based update checks.

## Download v0.2.0 (development preview)

- [Android ARM64 APK — 20 MB](https://github.com/YO-its-raj/rusty-play/releases/download/v0.2.0/Rusty-Play-Android-arm64.apk)
- [Windows x64 portable ZIP — 5.1 MB](https://github.com/YO-its-raj/rusty-play/releases/download/v0.2.0/Rusty-Play-Windows-x64-Portable.zip)
- [Windows x64 setup EXE — 256 MB](https://github.com/YO-its-raj/rusty-play/releases/download/v0.2.0/Rusty-Play-Windows-x64-Setup.exe)
- [Release notes, checksums and dependency notices](https://github.com/YO-its-raj/rusty-play/releases/tag/v0.2.0)

Native Windows and Android CI builds and target license checks passed. The Android APK is debug-signed with a different certificate from v0.1.0, so in-place updates may be rejected. Preserve existing app data; do not uninstall solely to bypass a signature mismatch. Windows binaries are unsigned previews. Verify the published SHA-256 hashes and do not bypass operating-system security warnings. Physical-device testing is still pending.

## Features

- Native playback of authorized local audio files; embedded artwork and metadata where supported.
- Adaptive desktop and mobile navigation, compact track rows, full Now Playing view, reduced-motion and reduced-effects controls.
- Official YouTube public metadata discovery with a user-supplied API key, plus official YouTube Music search links. Playback stays with the official service; there is no full commercial catalog or stream extraction.
- Offline import of user-exported Spotify playlist CSV/JSON metadata and official links. This does not import audio files.
- Optional Supabase library/history sync infrastructure and desktop Google OAuth PKCE implementation. Live hosted accounts and Google provider credentials are not configured; Android Google sign-in is not yet available.

## Source

[Version 0.2.0 source archive](Rusty-Play-0.2.0-Source.zip) contains the complete four-crate Cargo workspace, pinned dependencies, UI, update checker, Supabase SQL migration, tests, license evidence and native build scripts. Extract it and read README.md, docs/BUILD.md and docs/INTEGRATIONS-PREVIEW.md. No third-party commercial music app code or copyrighted audio is bundled. 62 Rust tests and 4 packaging checks passed on the development cloud toolchain.

## Updates

Check for updates in Settings. Opt-in periodic checks look for a newer **stable** GitHub release. Windows requires approval to download, validates SHA-256, then requests separate installation approval. Android uses explicit browser/package-installer handoff; updates require a matching signer and increasing versionCode. Portable Windows updates are manual. No security prompts are bypassed.

## Status and privacy

Remote HTTPS native decoder integration, Android document picker, verified mobile Google callback, hosted Supabase accounts and physical device testing remain pending. No catalog extraction, subscription bypass or provider password collection. Read the source verification and privacy documentation for exact limits.

Original application code and branding copyright © 2026 Raj. Third-party copyright and licensing notices are maintained; Symphonia and optional Opus components use MPL-2.0. Rusty Play is independent from Spotify, Apple and YouTube. The original application source license has not yet been designated by Raj.
