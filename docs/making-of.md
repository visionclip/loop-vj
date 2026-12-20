# How Loop VJ was made

**English** | [日本語](making-of.ja.md)

Loop VJ was built in a single conversation with Claude (Anthropic) on December 20, 2026. The author described what the app should do in plain Japanese; Claude wrote all of the code. This page records the path, including the parts that did not work.

## The request

A player for personal viewing: images as a looping slideshow with adjustable speed, and videos looping at any size, several at once. The sources were to be a Google Photos album, videos on Google Drive, and folders on the computer.

## What happened

1. **A constraint came first.** Claude checked the current Google Photos API and found that, since March 31, 2025, an app can no longer read albums it did not create. Reading an album continuously was ruled out before any code was written. The working answer was a Google Drive folder synced to the computer.
2. **First version in minutes.** A single HTML file: slideshows, looping videos, free placement, tiling, a viewing mode.
3. **Folders that reopen themselves.** A second pass added remembered folders, automatic pickup of new photos and a saved layout.
4. **Bugs found by using it.** Three problems appeared only in real use, and each was fixed in the following exchange:
   - An error overlay covered the close button, so a failed video could not be removed.
   - Once the panels filled the screen, there was no visible way to bring the controls back after hiding them.
   - The first click of a double-click erased the "previous layout", so a full-view panel could not return to the grid.
5. **A public version.** The first build depended on the Claude desktop app for folder access. For release it was rewritten on the browser's File System Access API, given an English and Japanese interface, and redesigned as a video mixer's program monitor: numbered channels, safe-area guides, tally red for the selected channel.

## What the code was checked against

Claude verified syntax and took screenshots of the interface in both languages. Playback and layout were tested by the author through everyday use of the first build. The public version's folder remembering (File System Access API) is new and has had little real-world testing so far. There is no automated test suite.
