# Rusty Play
**Created by Raj** · Independent Rust music player for Windows and Android

Rusty Play is a clean-sheet original project built in Rust with Dioxus, CPAL and Symphonia. It features a responsive black/green Liquid Glass interface, native local audio playback, optional Supabase library/history sync, and consent-based update checks.

## Download

See the [GitHub Releases page](https://github.com/YO-its-raj/rusty-play/releases). The first release is a development preview. Binary assets become available only after native Windows and Android CI builds and artifact verification pass.

- Windows: setup installer and complete portable ZIP; unsigned preview.
- Android: ARM64 APK; initially debug-signed unless persistent owner signing has been configured. Not guaranteed to update an existing installation. Operating system install confirmation is required.

## Source

[Version 0.1.0 source archive](Rusty-Play-0.1.0-Source-r2.zip) contains the complete four-crate Cargo workspace, exact dependency lockfile, original UI and theme, update checker, Supabase SQL migration, tests and native build scripts. Extract it to develop with the instructions in its README and docs/BUILD.md. No third-party commercial music app code or copyrighted media is bundled.

## Updates

Check for updates in Settings. The opt-in periodic check looks for a newer **stable** GitHub release. Windows requires approval to download, validates the GitHub SHA-256 digest, then requests separate permission to start the installer. Android uses explicit browser/package-installer handoff and requires the same signer and increasing versionCode. Portable Windows updates are manual. No security prompts are bypassed.

## Status and privacy

Development snapshots support local music and authorized-source infrastructure; remote HTTPS native decoder integration, Android document picker, hosted Supabase accounts and physical device testing are still pending. No catalog extraction, subscription bypass or provider password collection. Read the source verification and privacy documentation for exact limits.

Original application code and branding copyright © 2026 Raj. Third-party copyright and licensing notices are maintained; in particular, Symphonia and optional Opus components use MPL-2.0. Rusty Play is independent from Spotify, Apple and YouTube. The original application source license has not yet been designated by Raj.
