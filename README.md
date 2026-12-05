# Vampiric Media Library

Public video library for the Victorian Gothic OBS Media Player.

## Important

This repository is separate from the `victorian-gothic-obs` source code. Anyone with access to this public repository or its release assets may be able to view or download the videos.

**Playback has not yet been verified in OBS.** Before connecting this library to the control panel, test one small sample video in a browser and in OBS. GitHub is code hosting, not a dedicated video streaming CDN; playback, seeking, and bandwidth behavior must be checked with a real file.

## Adding videos

### Small test video

1. Open the repository's **Add file → Upload files** page.
2. Upload one small MP4 video (keep it under GitHub's 25 MB browser-upload limit).
3. Commit it to the `main` branch.
4. Open the uploaded file and copy its **Raw** URL.
5. Paste that direct URL into the Victorian Gothic Media Player's video-link field.

Use a direct video file URL, not a GitHub page URL, a YouTube watch URL, or a Git LFS pointer.

### Larger videos

Use a GitHub Release asset rather than committing large video binaries into the Git repository. Create a release, attach the video file, publish it, and copy the asset's direct download URL. Test that URL in a browser and OBS before relying on it for a live broadcast.

## Supported formats

- MP4 (recommended for broad compatibility)
- WebM
- OGG video

## Suggested organization

Keep video files clearly named, for example:

- `intro-loop.mp4`
- `background-gothic.mp4`
- `intermission-loop.mp4`

Do not upload private or copyrighted videos unless you have the right to make them publicly accessible.
