# Censorarr Wiki

**Applies to Censorarr 1.7.0**

Censorarr is a self-hosted clean-audio manager for movies and TV shows. It scans media, transcribes dialogue, detects configured profanity, and can add a separate **English - CLEAN** audio track while preserving the original audio streams.

## Installation options

Choose the guide for your platform:

- **[Windows Installation](https://github.com/leestow/Censorarr/wiki/Windows-Installation)** — native Windows 11 x64 installer, no Docker required.
- **[Native Linux Installation](https://github.com/leestow/Censorarr/wiki/Linux-Installation)** — Debian/Ubuntu-family x86_64 `.deb`, no Docker required.
- **[Synology Container Manager](https://github.com/leestow/Censorarr/wiki/Synology-Container-Manager)** — recommended Synology deployment.
- **[Docker / Linux Installation](https://github.com/leestow/Censorarr/wiki/Docker-Linux)** — standard Docker deployment.

## What you actually need

Only two things are required:

1. A Movies and/or TV Shows folder available to Censorarr.
2. A transcription backend:
   - local CPU, or
   - the optional Censorarr GPU Worker on another NVIDIA-equipped host.

Everything else is optional.

| Integration | Required? | What it adds |
|---|---:|---|
| Plex | No | Rating filters, playback-aware start gating, library refresh |
| Radarr | No | Movie posters and richer movie metadata |
| Sonarr | No | TV/episode metadata |
| Bazarr | No | Automatic subtitle acquisition |
| GPU Worker | No | NVIDIA-accelerated Whisper transcription |

Censorarr works without Plex, Radarr, Sonarr, or Bazarr. Without Radarr/Sonarr, the Media pages fall back to the configured media folders.

## Interface tour

### Dashboard

The Dashboard shows current processing, queue status, GPU-worker progress, system information, and live logs.

![Censorarr dashboard](https://raw.githubusercontent.com/leestow/Censorarr/main/docs/screenshots/dashboard.jpg)

### Movies library

The Movies page shows posters, metadata, quality, and each movie's current Censorarr status.

![Censorarr Movies library](https://raw.githubusercontent.com/leestow/Censorarr/main/docs/screenshots/movies-library.jpg)

### Movie details

Open a movie for a detailed view of its file, metadata, CLEAN conversion status, and processing controls.

![Censorarr movie details](https://raw.githubusercontent.com/leestow/Censorarr/main/docs/screenshots/movie-details.jpg)

## Recommended reading order

1. [Quick Start](https://github.com/leestow/Censorarr/wiki/Quick-Start)
2. Pick your installation guide:
   - [Windows Installation](https://github.com/leestow/Censorarr/wiki/Windows-Installation)
   - [Native Linux Installation](https://github.com/leestow/Censorarr/wiki/Linux-Installation)
   - [Synology Container Manager](https://github.com/leestow/Censorarr/wiki/Synology-Container-Manager)
   - [Docker / Linux Installation](https://github.com/leestow/Censorarr/wiki/Docker-Linux)
3. [First-Run Setup Wizard](https://github.com/leestow/Censorarr/wiki/Setup-Wizard)
4. [Media Folders & Permissions](https://github.com/leestow/Censorarr/wiki/Media-Folders-and-Permissions)
5. [Transcription & GPU Worker](https://github.com/leestow/Censorarr/wiki/Transcription-and-GPU-Worker)
6. Optional integrations:
   - [Plex](https://github.com/leestow/Censorarr/wiki/Plex-Integration)
   - [Radarr & Sonarr](https://github.com/leestow/Censorarr/wiki/Radarr-and-Sonarr)
   - [Bazarr & Subtitle Assist](https://github.com/leestow/Censorarr/wiki/Bazarr-and-Subtitles)
7. [Profanity & Detection](https://github.com/leestow/Censorarr/wiki/Profanity-and-Detection)
8. [CLEAN Audio, Review & Safety](https://github.com/leestow/Censorarr/wiki/Clean-Audio-Review-and-Safety)
9. [CLEAN Subtitles](https://github.com/leestow/Censorarr/wiki/Clean-Subtitles) (optional)
10. [Scheduling & Notifications](https://github.com/leestow/Censorarr/wiki/Scheduling-and-Notifications)
11. [Updating](https://github.com/leestow/Censorarr/wiki/Updating)
12. [Troubleshooting](https://github.com/leestow/Censorarr/wiki/Troubleshooting)
13. [Configuration Reference](https://github.com/leestow/Censorarr/wiki/Configuration-Reference)
14. [Security & Secrets](https://github.com/leestow/Censorarr/wiki/Security-and-Secrets)

## Strong recommendation for a new install

Start with:

- a small test folder or small media set,
- local CPU first if you want to validate the main install before adding the GPU Worker,
- optional integrations disabled until the core scan works.

Once Censorarr can see and process your test files correctly, add integrations one at a time.

## Important safety note

No speech-recognition or subtitle system can guarantee 100% profanity recall. Censorarr writes temporary output, validates it, and only then replaces the original pathname, but you should still keep backups of important media and test your settings on a small media set before using automated processing across a full library.