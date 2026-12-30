ARCHIV OS 2.0 — PWA package

Files:
- index.html: desktop-style web interface
- manifest.webmanifest: PWA metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

Deployment:
Upload all files from this folder to the ROOT of your GitHub Pages repository.
Keep filenames unchanged. After deployment, open the HTTPS Pages URL in Safari and use Share > Add to Home Screen.

Features:
- Chrome-style browser panel (some websites block embedding; use Open in Safari)
- File manager for files explicitly selected by the user
- Task Manager with a simulated RAM slider
- Notes saved in browser local storage
- Demo terminal, settings, and app dock

Important limitations:
This is a web app running inside iOS. The RAM slider is a visual simulation only; it does not allocate or control the iPhone's physical RAM. The file manager can only access files the user selects. The app cannot replace iOS or run arbitrary native system commands.
