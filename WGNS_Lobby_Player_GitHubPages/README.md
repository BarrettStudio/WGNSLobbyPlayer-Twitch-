# WGNS / Big G TV Lobby Player (GitHub Pages)

This is a full-screen page that:
- Shows the Twitch stream when the channel is LIVE
- Shows an offline slideshow when the channel is OFFLINE

## How to use (GitHub Pages)

1. Create a new GitHub repo (public).
2. Upload all files from this folder to the repo root.
3. In GitHub: **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main / (root)**
4. Wait for the Pages URL, then open it on the lobby PC.

## Twitch "parent" setting
This page automatically sets Twitch `parent` to `window.location.hostname`, which works for GitHub Pages and custom domains.

## Fullscreen
Press **F** to toggle fullscreen.

## Change slides
Replace images in `/slides/` and update the list in `index.html` (CONFIG.slides).
