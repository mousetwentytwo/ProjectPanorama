# Caveman lessons

- LM-010 (original Leap Motion) = hands only, 10-80 cm range. It can never see bodies or silhouettes of people. For bodies, use a webcam + segmentation or a depth camera.
- Browser access to the LM-010 needs the Orion 4.x service (built-in WebSocket at ws://127.0.0.1:6437, protocol v6) with "Allow Web Apps" on. Gemini v5+ has no WebSocket, so it needs the UltraleapTrackingWebSocket bridge.
- Chrome blocks ES modules over file://. Kiosk pages meant to open by double-click use classic `<script>` tags.
- Orion 4.1 (browser WebSocket) is Windows-only. On Mac the only driver with the ws://127.0.0.1:6437 server is Leap V2 2.3.1, Intel only; Apple Silicon (Hyperion) has no browser support. Web builds always need a mouse/touch fallback.
- Deleting with `sed '/a/,/b/d'` matches the first `a` anywhere (comments too) and can remove a whole header. Restore from source and use an anchored regex.
- Portrait: sizing by `S = min(W,H)` alone shrinks everything on phones (S = W is ~390 px) and `hypot(W,H)` spawn radii push objects far off the short axis. Scale up by aspect in portrait, clamp text to >= 12 px, and spawn at the screen edge per direction with speed derived from distance.
