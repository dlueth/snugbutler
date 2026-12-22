# Changelog

## Unreleased

## [0.6.17](https://github.com/dlueth/snugbutler/releases/tag/v0.6.17) - 2026-12-22

### Changed

- Show the video codec, resolution and frame rate on delivery cards in Usage
  when available. Passthrough connects content directly to delivery.

### Fixed

- Preserve waipu.tv channel logos by retaining their required resolution parameter.
- Keep M3U entries with the same TVG ID and different names separately selectable.

## [0.6.16](https://github.com/dlueth/snugbutler/releases/tag/v0.6.16) - 2026-12-21

### Added

- Index additional on-demand titles from Zattoo and waipu.tv in the background. The library can browse and search cached titles without contacting the provider.

### Fixed

- Keep empty library searches pending while the initial catalogue scan is running.
- Reuse the local catalogue when checking whether a series episode is already recorded.

## [0.6.15](https://github.com/dlueth/snugbutler/releases/tag/v0.6.15) - 2026-12-21

### Added

- Automatically check eligible completed MPEG-TS recordings on Unix and repair supported timing defects in the background without re-encoding.
- Publish movies and series from assigned playlist VOD sources through Xtream. Offer HLS for compatible VOD streams and local recordings.
- Show source selections and fallbacks in stream diagnostics.

### Changed

- **Breaking change:** Playlist VOD links at `/api/vod/<playlist-id>/stream/<source-id>/<title-id>` now return HTTP 404. Refresh the VOD catalogue after upgrading and replace saved links with the returned `streamUrl` for MPEG-TS or `hlsUrl` for HLS when available. Follow these URLs as returned to preserve the encoding of opaque IDs.
- Update the Go toolchain and WebSocket dependency.

### Fixed

- Keep audio and video in decode order across segment boundaries and improve program-clock timing in generated MPEG-TS streams and recordings.
- Keep other DVR operations responsive while Auto-Rec checks the library for completed episodes.
- Use a consistent recording window for browser and Jellyfin playback, and stop TVH recording downloads when the request is canceled.

## [0.6.14](https://github.com/dlueth/snugbutler/releases/tag/v0.6.14) - 2026-12-20

### Changed

- Update the binaries and container images for this release.

## [0.6.13](https://github.com/dlueth/snugbutler/releases/tag/v0.6.13) - 2026-12-19

### Changed

- Update the binaries and container images for this release.

## [0.6.12](https://github.com/dlueth/snugbutler/releases/tag/v0.6.12) - 2026-12-19

### Changed

- Update the binaries and container images for this release.

## [0.6.11](https://github.com/dlueth/snugbutler/releases/tag/v0.6.11) - 2026-12-19

### Changed

- Update the binaries and container images for this release.

## [0.6.10](https://github.com/dlueth/snugbutler/releases/tag/v0.6.10) - 2026-12-19

### Changed

- Show specific sign-in form failure reasons in the web log console.

## [0.6.9](https://github.com/dlueth/snugbutler/releases/tag/v0.6.9) - 2026-12-19

### Added

- See the IPTV account status and the time of its last check separately from the catalogue status.

### Fixed

- Keep Picture-in-Picture open when navigating to recordings over HTTPS through a local reverse proxy.
- Reconnect blue TV accounts with saved credentials when the account check confirms a rejected session during playback or the regular favourites refresh.

## [0.6.8](https://github.com/dlueth/snugbutler/releases/tag/v0.6.8) - 2026-12-19

### Added

- Open the web player in a floating Picture-in-Picture window and keep watching while navigating within the same tab.
- Inspect video and audio tracks, throughput, and stream interruptions at four points under Usage. Measurements are kept for 24 hours, and session summaries and interruptions for seven days.

### Changed

- Align playback controls across live TV, recordings, and on-demand media.
- Reuse the Timeshift read buffer during delayed HTSP playback and release it when the viewer reaches live playback.

### Fixed

- Keep internal navigation and the log console working over HTTPS behind a local reverse proxy.

## [0.6.7](https://github.com/dlueth/snugbutler/releases/tag/v0.6.7) - 2026-12-18

### Added

- Play a running live-TV recording from the beginning with Replay or jump to its latest playable point with Live.

### Changed

- Start independent live captures from the player, with or without programme guide data. Each explicit live or replay start creates its own recording.
- Aborting a running recording keeps the recorded part and marks it as incomplete.

## [0.6.6](https://github.com/dlueth/snugbutler/releases/tag/v0.6.6) - 2026-12-18

### Changed

- Reduce memory use for cached programme data and speed up guide lookups, EPG source merging and replay checks.

## [0.6.5](https://github.com/dlueth/snugbutler/releases/tag/v0.6.5) - 2026-12-18

### Added

- Configure SAT>IP tuners, scan DVB networks, and watch free-to-air channels or channels delivered as a clear stream by the SAT>IP server.

### Changed

- Keep blue TV stream slots available for entitled UHD channels when another source can deliver equivalent live TV in FHD or lower.

## [0.6.4](https://github.com/dlueth/snugbutler/releases/tag/v0.6.4) - 2026-12-17

### Added

- Select and copy entries with their details from the web log console.
- Inspect live streams, running recordings, and web playback of recordings, replay and on-demand titles under Usage.

### Changed

- **Breaking change:** Installation-wide video and audio track preferences have moved to playback profiles. Existing global preferences no longer apply. To keep your restrictions or priorities, recreate them under Configuration → Profiles and assign the profile to the relevant playlist users. SDR is always accepted in editable profiles. Select HDR10 / HDR10+ and HLG to additionally allow those formats.
- Configure picture and audio independently in a profile. Reorder quality, language and audio format tags to set their priority.

### Fixed

- Save recording defaults with the other installation settings.
- Keep compatible audio tracks when GStreamer scales or converts the picture.
- Continue HLS and DASH playback when an optional audio offer is temporarily unavailable and a compatible track remains.
- Keep AAC-LATM audio in sync when seeking in the web player.

## [0.6.3](https://github.com/dlueth/snugbutler/releases/tag/v0.6.3) - 2026-12-17

### Changed

- Prefer directly playable live sources in Automatic mode and choose the best compatible quality among them.
- Update the shared channel and web interface dependencies.
- Reduce the ARM64 GPU image size and the GPU source archive size for reviewed LLVM builds.

### Fixed

- Recover live web playback when the browser rejects a video codec during startup or an audio track appears after playback starts.
- Select compatible audio from sources with multiple audio tracks and try suitable source variants if the initial option fails.

## [0.6.2](https://github.com/dlueth/snugbutler/releases/tag/v0.6.2) - 2026-12-16

### Added

- Manage reusable playback profiles under Configuration and assign them to playlist users.
- Select available GStreamer hardware for playback on Linux and macOS, with a CPU fallback where supported.

### Changed

- Prefer directly playable sources and variants in Automatic mode. Preserve explicit source selection and apply profiles only where the playback interface supports conversion.
- Preserve original recording quality and keep stable byte positions for recording downloads and file access.

### Fixed

- Try compatible M3U addresses and HLS or DASH variants when an offered stream cannot satisfy the playback profile.
- Improve timing and playback continuity for interlaced streams, and share matching HTTP conversions across viewers.

## [0.6.1](https://github.com/dlueth/snugbutler/releases/tag/v0.6.1) - 2026-12-16

### Changed

- Remove the additional sync destination button from series and season cards.

### Fixed

- Keep CCcam playback of Nagra-encrypted channels running across control-word changes.
- Show the sync status for cached series as soon as their cards appear. Check for new episodes in the background.

## [0.6.0](https://github.com/dlueth/snugbutler/releases/tag/v0.6.0) - 2026-12-15

### Added

- Enable MPEG-2 playback and automatic deinterlacing of interlaced H.264 and HEVC in the web player when GStreamer is available. The GPU image includes the playback helper and detects supported hardware at runtime.
- Add a CCcam connection option for compatible OSCam servers.

### Changed

- Use GStreamer for commercial detection and logo training in the GPU image.
- Export Zstandard-compressed GPU images with individual AMD64 and ARM64 archives for local imports.

### Fixed

- Preserve audio across gaps on live H.264 streams, and improve live joins and seeks in long recordings.
- Retain the display aspect ratio of interlaced SD recordings during web playback and commercial detection.
- Recover Blue TV sessions after confirmed access rejection.

## [0.5.32](https://github.com/dlueth/snugbutler/releases/tag/v0.5.32) - 2026-12-15

### Fixed

- Keep audio and video program tables current when seeking in browser recordings.

## [0.5.31](https://github.com/dlueth/snugbutler/releases/tag/v0.5.31) - 2026-12-14

### Added

- Show the current frequency and the number of stations found during a DVB network scan.
- Log frequencies queued from DVB network information tables, tuning parameters, and scan results at the DEBUG level in the web interface.

### Fixed

- Resume live web playback at the current position if the browser media buffer fills.
- Scan every compatible frequency announced by the DVB network, including beyond the previous limit of 32 additional frequencies.

## [0.5.29](https://github.com/dlueth/snugbutler/releases/tag/v0.5.29) - 2026-12-14

### Changed

- Show configured source names without provider and market prefixes in playlist
  source assignments, sender rows, source filters and preferred-source pickers.

### Fixed

- Tune and scan correctly with Kathrein EXIP 414, 418 and 4124 and Triax TSS400
  SAT>IP receivers, including discovery of program and network tables.
- Improve SAT>IP UDP reception by reordering late RTP packets, keeping log output
  from blocking reads, and accepting RTP source port changes from the EXIP 418.
- Show tuner configuration errors next to the affected fields and include the
  frontend, frequency, transport and RTSP method in tuning diagnostics.
- Keep live SAT>IP playback running after truncated PES packets or conflicting
  duplicate TS packets by discarding damaged units and continuing with intact data.

## [0.5.28](https://github.com/dlueth/snugbutler/releases/tag/v0.5.28) - 2026-12-13

### Fixed

- Keep live MPEG-TS streams playing in tvHeadend by limiting individual HTTP
  chunks to 256 KiB.

## [0.5.27](https://github.com/dlueth/snugbutler/releases/tag/v0.5.27) - 2026-12-13

### Changed

- Use neutral sync icons on series and season cards in the media library, with
  dimmed icons when syncing is unavailable.

### Fixed

- Reduce bursts in live HTTP MPEG-TS output by pacing queued data while
  delivering the first playable block immediately.
- Repeat MPEG-TS program tables on the decode clock so clients receive them
  regularly even when video access points are far apart.

## [0.5.26](https://github.com/dlueth/snugbutler/releases/tag/v0.5.26) - 2026-12-13

### Changed

- Include input pauses, write and flush timing, queued chunks, and short data
  bursts in HTTP live-stream termination logs.

### Fixed

- When Blue TV denies the channel catalogue during manual reauthentication,
  check account access before replacing the saved session.

## [0.5.25](https://github.com/dlueth/snugbutler/releases/tag/v0.5.25) - 2026-12-12

### Changed

- Show the last EPG import and live counts in the Overview summary. Use EPG
  configuration for source status, refresh and export.
- Show configured source labels in the Recordings and Library filters.

### Fixed

- Refresh playlist assignment counts on the EPG source list.
- Suppress error toasts for cancelled Guide requests and allow cancelled
  programme blocks to reload. Keep live updates and filters on the displayed
  day when navigation fails.

## [0.5.24](https://github.com/dlueth/snugbutler/releases/tag/v0.5.24) - 2026-12-12

### Added

- Add a SAT>IP receiver manually by its device description URL.

### Changed

- Set independent tuner priorities for each DVB reception network.
- Show provider, market and configured labels in source pickers, including DVB network names.
- Align the tuner list and its actions with the SAT>IP receiver dialog.
- Report stream input errors separately from HTTP cancellations and include the time since the last successful output.

### Fixed

- Discover SAT>IP receivers across multicast-capable IPv4 interfaces.
- Refresh the live DASH timeline at stream startup and retain previously announced video segments during delayed Blue TV updates.

## [0.5.23](https://github.com/dlueth/snugbutler/releases/tag/v0.5.23) - 2026-12-12

### Changed

- Show DVB scan results in collapsible frequency groups with per-frequency scan controls and a filter for channels, providers, networks, and frequencies.
- Tighten the layout of the reception-network checkboxes in the tuner dialog.

### Fixed

- Allow cloud imports to reuse recording slots left by a rule move while preserving the original timer day across deletion and resync.

## [0.5.22](https://github.com/dlueth/snugbutler/releases/tag/v0.5.22) - 2026-12-11

### Added

- Publish on-demand movies and series from playlists that have VOD access enabled.

### Changed

- Log SAT>IP RTSP keepalive timeouts, rejected requests and control connection failures.

### Fixed

- Keep live MPEG-TS streams playing when a duplicate packet contains conflicting data.

## [0.5.21](https://github.com/dlueth/snugbutler/releases/tag/v0.5.21) - 2026-12-11

### Changed

- Compress WebSocket responses when supported by the browser and prioritize page styles during module loading.

## [0.5.20](https://github.com/dlueth/snugbutler/releases/tag/v0.5.20) - 2026-12-11

### Changed

- Use clearer English in settings, recordings, the programme guide and the player.

### Fixed

- Show built-in recording, source and storage notifications in English in the English interface.

## [0.5.19](https://github.com/dlueth/snugbutler/releases/tag/v0.5.19) - 2026-12-11

### Changed

- Start commercial detection on demand from recording details or an episode's
  action menu when a supported backend is available.
- Refine the playlist switcher and show the date before the time on the overview.
- Update the Go toolchain to 1.27.5 and refresh dependencies.

### Fixed

- Hide unavailable Zattoo titles from the library.
- Skip automatic commercial detection for synced on-demand recordings.

## [0.5.18](https://github.com/dlueth/snugbutler/releases/tag/v0.5.18) - 2026-12-10

### Changed

- Remember the playlist selected in the overview, programme guide and recordings, with a shared switcher in each page header.
- Show library results as each source responds and load uncached recording sync previews in the background.
- Describe log console warnings by operation and include the configured source name when available.

### Fixed

- Honor the playlist selected in the URL, including when the page loads before the switcher is ready.
- Verify newly submitted Blue TV bearer tokens against the account lineups, even when the channel catalogue lists subscription rights.
- Send series titles, grouping identities, and season and episode details for recordings to HTSP clients.
- Update HTSP Now/Next at programme boundaries and skip updates for unchanged DVR entries.
- Accept standard TVHeadend timer request fields and expose native episode metadata in the EPG and DVR.

## [0.5.17](https://github.com/dlueth/snugbutler/releases/tag/v0.5.17) - 2026-12-10

### Added

- Show the release version and an Info & Credits dialog in the footer.

### Changed

- Reduce GPU image dependencies and shrink the corresponding source archive.
- Provide a smaller CIX SDK build for compiling commercial detection models.

### Fixed

- Keep recording cards visible after moving a recording and retry failed list refreshes.
- Restore focus after closing the Info & Credits dialog in WebKit.

## [0.5.16](https://github.com/dlueth/snugbutler/releases/tag/v0.5.16) - 2026-12-09

### Added

- Prepare commercial detection models on first startup of the GPU container on
  supported hardware and reuse compiled models from the storage cache.

### Changed

- Preview destination retention and duplicate recordings before moving recordings
  or synchronizing cloud recordings and on-demand titles. Move complete series
  together.
- Show live playback for the playlist selected in the programme guide. The player
  no longer has a separate playlist selector.
- Include the SnugButler license and third-party notices with downloads and
  container images. GPU releases include corresponding source files.

### Fixed

- Improve commercial cut timing by confirming logos across separate programme
  sections and checking for partial logo changes at unresolved ad starts.
- Keep live HTTP streams connected through short gaps between upstream chunks.
- Use the documented app token endpoint for Zattoo and 1&1 sign-in and recognize
  additional Zattoo recording profiles.

## [0.5.15](https://github.com/dlueth/snugbutler/releases/tag/v0.5.15) - 2026-12-07

### Added

- Choose a global, playlist-shared or personal destination when recording TV or
  saving a cloud recording or an on-demand title. Global is the GUI default.
- Make global recordings and timers available across playlists with separate
  playback history for each playlist account.
- Move completed recordings, individual timers and recording rules between
  destinations in the GUI. Pending timers follow their rule when it moves.
- Set global defaults for recording padding and retention, with per-playlist
  overrides and per-recording settings where supported.

### Changed

- Include the global recording database in portable v4 installation exports.
- Use one recording and storage dialog across the guide, player, recording
  manager and media library.
- Show the playlist selector when only one playlist is available, and allow
  filtering recordings by a playlist’s sole user.
- Include globally shared recordings in the default view and list only actual
  playlists in the recordings filter.
- Copy personal M3U and Plex URLs directly from each saved user in the playlist.
- Show the source in the footer of media library and cloud recording cards, and
  add a subtitle to the media library page.

### Fixed

- Revalidate the recording interval after correcting its date or either time.
- Restore focus to the action that opened a recording destination dialog.
- Refresh prefetched recording tabs after saving or moving a recording or rule.

## [0.5.14](https://github.com/dlueth/snugbutler/releases/tag/v0.5.14) - 2026-12-07

### Changed

- Check additional Zattoo video profiles even when the channel catalogue lists
  the channel as SD.
- Share a blue TV stream across codec preferences when both select the same
  video rendition.

### Fixed

- Retry TMDB series searches without a trailing bracketed qualifier when the
  full title returns no results.
- Keep recently announced blue TV DASH segment addresses available for retries.
- Preserve verified video profiles when refreshing the DASH manifest during
  Swiss Zattoo PVR passthrough.
- Display artwork on library cards when the source image is slightly larger
  than the previous size limit.

## [0.5.13](https://github.com/dlueth/snugbutler/releases/tag/v0.5.13) - 2026-12-06

### Fixed

- Keep live MPEG-TS audio in sync with video across batches, preventing audio
  from being dropped as late by external players such as VLC.

## [0.5.12](https://github.com/dlueth/snugbutler/releases/tag/v0.5.12) - 2026-12-06

### Added

- Support MPEG-2 video in transport streams for external players such as VLC
  and for recording. The web player explains when it cannot play the format.

### Changed

- Make Zattoo Start-over available one minute after a programme begins.
- Reduce repeated work when preparing recording indexes for playback.

### Fixed

- Reassemble MP2 and AC-3 audio frames split across MPEG-TS PES packets.
- Start H.264 playback at non-IDR recovery points without submitting earlier
  pictures to the browser decoder.
- Index recordings that start or end with incomplete MPEG-TS PES units.

## [0.5.11](https://github.com/dlueth/snugbutler/releases/tag/v0.5.11) - 2026-12-06

### Fixed

- Refresh a series' synchronization status as seasons load and count verified
  recordings of the same episode toward completion.
- Group saved episodes and trailers under their confirmed series, even when
  the episode title or number cannot be verified.
- Keep live MPEG transport streams playing after recoverable continuity gaps.
- Preserve DVB teletext in MPEG transport stream output and during source
  changes.

## [0.5.10](https://github.com/dlueth/snugbutler/releases/tag/v0.5.10) - 2026-12-05

### Fixed

- Start native H.264 MPEG transport streams at immediate recovery points.
  This avoids waiting for an IDR frame on streams with a suitable recovery point.

## [0.5.9](https://github.com/dlueth/snugbutler/releases/tag/v0.5.9) - 2026-12-05

### Added

- Support MPEG Layer II audio in live streams and recordings.

### Changed

- Open series details immediately and load seasons and synchronization status
  in the background. Reuse complete episode lists when checking which
  episodes are already saved.

### Fixed

- Display series artwork in the web interface under its Content Security
  Policy and identify the season selector for the browser.
- Let HTSP try the next source for video when an HTTP viewer is still using
  the current audio-only source.
- Start native MPEG transport streams with ready tracks and keep playback
  pacing stable when audio, video, and subtitle packets arrive out of order.

## [0.5.8](https://github.com/dlueth/snugbutler/releases/tag/v0.5.8) - 2026-12-05

### Fixed

- Recognize AC-3 audio signaled with a DVB descriptor in MPEG transport streams.
- Wait for video parameter sets when joining an in-progress MPEG transport stream.

## [0.5.7](https://github.com/dlueth/snugbutler/releases/tag/v0.5.7) - 2026-12-05

### Changed

- Play on-demand titles directly from their source in the web interface
  without an active playlist. Saving a title still requires a recording
  destination.
- Store TMDB genres with recordings and confirmed German age ratings with
  matched film recordings. Fill missing metadata for existing recordings.

### Fixed

- Resume and seek using actual audio and video timestamps when DASH segment
  lists provide inaccurate durations.
- Refresh channel catalogues through each source's registered backend.

## [0.5.6](https://github.com/dlueth/snugbutler/releases/tag/v0.5.6) - 2026-12-05

### Added

- Save on-demand playback progress in the web interface. Confirmed TMDB film
  matches share the position across offers. Other titles keep it per offer.

### Changed

- Allow direct seeking across on-demand titles in the web player. Keep already
  loaded sections available for backward seeks, and use a smaller playback
  buffer for faster starts and seeks outside the buffer.
- Resume on-demand streams directly at the saved position and reuse recently
  browsed catalogue details when opening playback.

### Fixed

- Keep HTSP time-shift seeks at the live edge when a client requests a position
  beyond the available buffer.
- Reconcile episode progress after a series or season synchronization finishes.
- Use the stop icon for recording cancellation in the programme guide and
  overview, and keep the trash icon in the scheduled recordings list.

## [0.5.5](https://github.com/dlueth/snugbutler/releases/tag/v0.5.5) - 2026-12-05

### Changed

- Start series and season synchronization directly from the media library.

## [0.5.4](https://github.com/dlueth/snugbutler/releases/tag/v0.5.4) - 2026-12-05

### Changed

- Improved detection of short commercial breaks in recordings. On supported
  countdown layouts, the detector uses the on-screen border and timer to find
  the break's start and end without reading the label.
- Load extra metadata for cloud recordings as their cards come into view and
  update programme progress only for visible cards on the evening overview.
- Use consistent icons for playback and recording actions across views.

### Fixed

- Verify that episode files are present locally before marking a series or
  season as fully synchronised.

## [0.5.3](https://github.com/dlueth/snugbutler/releases/tag/v0.5.3) - 2026-12-04

### Added

- Added a media library for browsing, searching and playing on-demand films and
  series from supported sources, including Zattoo and waipu.tv. Films, series
  and confirmed individual seasons can be saved as local recordings.
- Added optional TMDB film metadata for library and recording details. Matched
  films can show cast and directors when available.

### Changed

- Refreshed the overview, player and recording views. Local series group their
  episodes, and recent recordings on the overview remain individually accessible.
- Improved automatic matching of episodes to their seasons and episode numbers.
- Improved commercial break detection and updated the channel-logo archive.

### Fixed

- Fixed VOD re-import when a previously synchronized recording's local file is
  missing. Synchronizing again restores the file under the existing entry.
- Fixed DASH imports across compatible H.264 configuration and edit-list
  changes while preserving frame presentation times.

## [0.5.2](https://github.com/dlueth/snugbutler/releases/tag/v0.5.2) - 2026-12-03

### Fixed

- Fixed programme guide alignment for overlapping broadcasts so cards retain
  their position on the time axis.
- Reconciled overlapping broadcasts in programme history.

## [0.5.1](https://github.com/dlueth/snugbutler/releases/tag/v0.5.1) - 2026-12-03

### Changed

- Built the GPU image's FFmpeg runtime for recording analysis.
- Used four threads for software video decoding during recording analysis.
