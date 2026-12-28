# Changelog

All notable changes to Loop VJ are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-12-29

### Added

- Seek bar on slideshows: it shows the position in the folder, and clicking or dragging jumps to that image.
- Loop range on slideshows: drag the `[` and `]` handles to loop only part of a folder. Shuffle stays inside the range. Ranges are remembered for remembered folders.

### Changed

- The *Seek bar* button now shows or hides the bar on slideshows as well as videos.
- The slideshow counter shows the image's position in the folder, also while shuffling.

## [1.1.0] - 2026-12-27

### Added

- Seek bar on every video to move the playback position, with a *Seek bar* button in the top bar to show or hide it for all videos. The choice is remembered.
- Loop range: drag the `[` and `]` handles on the seek bar to loop only part of a video. *Full* restores the whole video. Ranges are remembered for videos in remembered folders.

## [1.0.0] - 2026-12-20

### Added

- Looping image slideshows with adjustable seconds per image, shuffle and manual stepping.
- Multiple looping videos at once, each with its own speed, sound and volume.
- Free placement of channels: drag, resize, full view, tile.
- Remembered folders, layout and speeds in browsers with the File System Access API (Chrome, Edge), with automatic pickup of new files.
- Viewing mode that hides every control, and fullscreen.
- English and Japanese interface.
