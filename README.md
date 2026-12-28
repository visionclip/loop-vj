# Loop VJ

**English** | [日本語](README.ja.md)

Loop image slideshows and several videos side by side, each at any size, on one dark stage. It runs in the browser, and your media never leaves your device.

![Loop VJ showing a sample channel on the stage](docs/screenshot-en.png)

## What it does

- **Image folders become looping slideshows.** Set the seconds per image (from 0.3 s), shuffle, or step by hand. A seek bar shows where you are in the folder; click it to jump, and drag its `[` `]` handles to loop only part of the folder.
- **Videos loop, several at once.** Each has its own speed (×0.25 to ×4), sound and volume, and a seek bar you can show or hide for all videos. Drag the seek bar's `[` `]` handles to loop only part of a video.
- **Every panel is a channel you place freely.** Drag to move, pull the corner to resize, double-click to fill the stage, press Esc to go back. *Tile* arranges all channels in a grid.
- **Folders are remembered** (Chrome and Edge). Reopen the app and your folders, layout and speeds come back. New photos in a folder appear within a minute.
- **Viewing mode.** Press `H` to hide every control, `F` for fullscreen.
- **English and Japanese.** The interface follows your browser language; switch any time.

## Try it

Open **https://visionclip.github.io/loop-vj/** and press *Add folder*.

To run it yourself, download this repository and serve the folder with any static web server, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. There is no build step and no dependency: the app is one HTML file plus fonts.

## Status

Version 1.0.0 is the first public release. Remembering folders in Chrome and Edge is new and lightly tested; if it misbehaves, please [open an issue](https://github.com/visionclip/loop-vj/issues).

## Browser support

| | Chrome, Edge | Safari, Firefox |
|---|---|---|
| Slideshows and multi-video playback | Yes | Yes |
| Drag and drop of folders and files | Yes | Yes |
| Remembering folders between visits | Yes | No (add them again each time) |

Formats depend on the browser. JPEG, PNG, GIF, WebP, MP4 (H.264) and WebM work everywhere. HEIC images are not supported; export them as JPEG first.

## Privacy

Loop VJ has no server and no analytics. Files are read directly from your disk by the browser and are never uploaded. Folder access and layout are stored only in your browser (IndexedDB and localStorage).

## A note on Google Photos

Google Photos albums cannot be read directly: since March 31, 2025 the Google Photos Library API only gives an app access to media that the app itself uploaded. The practical route is to keep the photos you want to loop in a Google Drive folder, sync it with Google Drive for desktop, and add that synced folder to Loop VJ.

## How it was made

Loop VJ was designed and written in conversation with Claude (Anthropic), from a one-line request to a working app in a day. The process, including what went wrong and how it was fixed, is written up in [docs/making-of.md](docs/making-of.md).

## Contributing

Bug reports and suggestions are welcome in [Issues](https://github.com/visionclip/loop-vj/issues), in English or Japanese. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Code: [MIT](LICENSE). Bundled fonts: see [fonts/README.md](fonts/README.md).
