# fnf-dupe-assets

Shared assets for Blank's Rhythm Game Launcher: textures, songs, videos and data that several
game builds use. Each file is stored once, named by the SHA-256 hash of its contents, so a URL
here never changes. Each build's `manifest.json` in the launcher maps its asset paths to these
files, and the launcher's service worker loads them through jsDelivr or raw GitHub.

Files are added by the launcher's `tools/push-pool.js`; don't rename or edit them by hand.
