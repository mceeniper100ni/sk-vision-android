SK VISION — ANDROID OPTIMIZED LAUNCHER

This package contains an optimized launcher, not a copy of the creator's source.
When hosted on HTTPS, it downloads the public SK Vision index.html from GitHub,
applies exact text replacements, and starts the patched page.

Optimizations:
- DPR cap 1.25 instead of 2
- WebGL antialiasing disabled; high-performance preference requested
- Camera target 960x540 / up to 30 fps instead of 1280x720
- One-hand MediaPipe tracking to reduce inference cost (two-hand scaling disabled)
- Compass alpha removed to avoid heading drift
- Orientation smoothing reduced for steadier motion
- Start-screen wording adjusted for Chrome/Android

IMPORTANT:
- This launcher needs to be hosted on HTTPS (camera permission requirement).
- Do not open index.html directly as file:// and expect camera access.
- Host the folder in a new GitHub repository with GitHub Pages enabled, or another
  HTTPS static host. Then open the HTTPS page in Chrome.
- It needs internet access to retrieve the upstream GitHub source and CDN assets.
- The upstream project may change; if exact source snippets change, the launcher
  deliberately stops rather than applying a partial patch.
- This is not tested on your specific phone. No guaranteed 60 FPS / zero lag.
- One-hand mode disables two-hand pinch-to-resize; other app controls remain.
- Creator's original repository is not modified.
