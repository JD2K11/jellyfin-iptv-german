# Jellyfin IPTV German

**Development status: v0.4 — Private Alpha Testing**

[Deutsch](README.de.md) | English

**Publication status:** This repository currently contains project documentation only. The working prototype is undergoing private testing. No source code, playlist, installation package or public alpha release is available yet.

> This is an independent experimental compatibility service for Jellyfin, not an official Jellyfin plugin. A usable public alpha is planned after installation, stability, security and source-permission checks.

## About

Jellyfin IPTV German is a lightweight, self-hosted service designed to improve playback of selected German live TV streams in Jellyfin. The project began as an M3U playlist and evolved into a compatibility service after some HLS channels produced a black screen or missing audio on Chromecast with Google TV / Android TV while playing in the browser.

For affected streams, the service selects a video variant and the German standard audio track, then combines them into MPEG-TS HLS segments with FFmpeg stream copy. This avoids re-encoding in the compatibility service. Jellyfin itself may still transcode depending on the client and playback settings.

## Features

- 14 selected German-language TV channels in the reference configuration.
- HD and Full HD source selection, depending on availability.
- On-demand FFmpeg remuxing for streams with separate audio and video renditions.
- Direct playback for compatible sources and dynamic URL resolution for session-based streams.
- One remux worker per active remux channel; multiple channels can run concurrently.
- Automatic worker shutdown after 90 seconds without HLS requests, followed by segment cleanup.
- M3U playlist generated locally with channel numbers, stable EPG IDs and external logo references.
- Local XMLTV guide with 14 mapped channels and a daily update timer.
- Persistent systemd service, automatic startup configured and restart on failure.
- No Docker, GPU acceleration or additional external listening port required in the tested setup.

## Channel overview

The quality values describe the selected source variants, not a guarantee of actual client playback resolution. Availability and source formats can change.

| No. | Channel | Target source | Mode |
| ---: | --- | --- | --- |
| 1 | Das Erste HD | 1080p50 | Remux |
| 2 | ZDF HD | 720p50 | Remux |
| 3 | 3sat | 720p50 | Remux |
| 4 | ARTE HD | 720p25 | Direct |
| 5 | ARD-alpha | 1080p50 | Remux |
| 6 | ZDFneo HD | 720p50 | Remux |
| 7 | ZDFinfo HD | 720p50 | Remux |
| 8 | Welt der Wunder | 1080p25 | Dynamic URL |
| 9 | Dokusat | 1080p25 | Dynamic URL |
| 10 | phoenix HD | 720p50 | Remux |
| 11 | tagesschau24 | 720p50 | Direct |
| 12 | WELT | Automatic | Original master playlist |
| 13 | rbb Berlin HD | 1080p50 | Remux |
| 14 | KiKA | 1080p25 | Remux |

## How it works

```text
Authorized upstream HLS sources
    |-- Direct ----------------------------+
    |-- Dynamic URL resolution ------------+--> Jellyfin Live TV --> Clients
    `-- On-demand FFmpeg remux --> local HLS+

FreeEPG --> local XMLTV filter --> epg.xml --> Jellyfin Refresh Guide
```

The compatibility HTTP server binds to `127.0.0.1:18769`. Jellyfin and the service must share the same network namespace for the default configuration. Do not expose this unauthenticated development HTTP service to the internet.

## Compatibility and measured results

Development testing was performed on 16 December 2026 on a Proxmox LXC running Ubuntu 22.04, with Jellyfin 12.4 and its bundled FFmpeg.

| Client / function | Observed result |
| --- | --- |
| Jellyfin for Android TV 0.20.2 / Chromecast | 14/14 channels passed playback tests in v0.2; six representative channels retested successfully in the persistent v0.3 deployment |
| PC web client | Das Erste and ZDF remux playback passed; EPG guide and visible channel logos confirmed |
| iPhone | ARTE passed; remaining channels and remux playback not yet verified |
| Parallel playback | Das Erste and ZDF played simultaneously on two clients for at least 60 seconds |
| Idle cleanup | All nine remux workers stopped and temporary segment storage returned to zero after the v0.2 test |

Example measurements of the compatibility service only (not the whole Jellyfin server):

| Test | Observed memory |
| --- | ---: |
| Persistent v0.3 service, idle | ~10.5 MiB |
| One active remux stream, v0.1 | ~69.1 MiB |
| Two active remux streams, v0.1 | ~113.2 MiB |

One early ARD worker measurement was 4.1% of one CPU core on average. These are individual observations, not performance guarantees or long-term benchmarks.

## Requirements and release plans

The private reference deployment uses Linux with systemd, Python 3 (standard library only), Jellyfin and its bundled FFmpeg, outbound internet access and an existing Jellyfin system account. Other distributions, Docker installations and separate containers are not yet validated.

The EPG timer runs daily at 04:00 Europe/Berlin; Jellyfin's guide refresh is configured for 05:00 in its scheduler. The scheduler timezone and first fully scheduled end-to-end update remain to be verified.

The first public alpha, tentatively named `v0.4.0-alpha.1`, is planned as a usable package with configuration and installation instructions. There is currently nothing to install or download.

## Known limitations and roadmap

- Long-term reliability, recovery from stalled streams and automatic restart after a real reboot are not yet validated.
- Resource limits, concurrent request handling and security hardening require further review. In particular, upstream URL and redirect validation, stalled-worker recovery, and least-privilege EPG file handling must be improved before a runnable release is recommended. The EPG updater currently runs as a restricted root oneshot service in the reference deployment. Keep the service on loopback and use trusted sources only.
- Full iOS compatibility, recordings and additional clients are untested; regional rbb Berlin guide accuracy is not yet verified.
- Upstream availability, session URLs, audio tracks and schedules can change. Some streams may be geographically restricted; this project does not bypass access restrictions.
- Installation, upgrade and removal tooling, automated tests and a reviewed license are planned for later versions.

## Feedback and issue reports

Suggestions and questions about the project are welcome via [GitHub Issues](https://github.com/JD2K11/jellyfin-iptv-german/issues). Public compatibility testing will begin once a usable alpha is available. Please never post credentials, tokens or private information.

## Credits, data sources and licensing

- [Jellyfin](https://jellyfin.org/) and [FFmpeg](https://ffmpeg.org/) — media server and stream processing.
- [german-tv-m3u](https://github.com/josxha/german-tv-m3u) and [Kodinerds IPTV](https://github.com/jnk22/kodinerds-iptv) — reference sources used during development; the latter also supplies logo references in the private test configuration.
- [FreeEPG](https://www.free-epg.de/) — external XMLTV data provider.
- The respective broadcasters and rights holders — live streams, channel names and logos.

This project does not operate a public streaming service or bundle broadcast content, downloaded EPG data or logo image files. Users must have authorization to access the configured sources. Public availability of a URL does not establish a right to redistribute its content or associated metadata. Third-party stream and logo URLs and the source code are not included in the current documentation-only repository. Source permissions are still under review. A license for the project's own code has not yet been selected; no open-source license is implied by this preview. The project is not affiliated with Jellyfin or the broadcasters.

## Maintainer

[JD2K11](https://github.com/JD2K11)
