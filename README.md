# Loomer groovebox

A browser sampler, step sequencer and song builder. Runs in Chrome or Edge, including on Chromebooks. Open `index.html` or the GitHub Pages site; it installs as an app and works offline.

Songs are saved in each user's own browser. Use **Save file** to move a song between computers.

## Phone companion

Press **Phone** in Loomer and scan the QR code with an iPhone to open `phone.html`. The phone can record a sound onto the selected pad, hum a tune into the Melody lane, and show Learn topics while the examples play on the laptop. Pairing uses the free PeerJS service to connect the two devices directly (WebRTC); audio goes device to device and is not stored.

Bundled libraries (MIT licence): PeerJS 1.5.5 (`vendor/peerjs.min.js`) and qrcode-generator 2.0.4 by Kazuhiko Arase (`vendor/qrcode.js`).
