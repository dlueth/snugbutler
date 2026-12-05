# Changelog

## Unreleased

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
