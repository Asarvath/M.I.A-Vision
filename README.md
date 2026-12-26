# M.I.A-Vision (SK Vision)

Mixed-reality home screen in the browser: camera passthrough, hand tracking,
floating screens, 3D objects and games. Open in Safari on iPhone and allow
camera, motion and location.

Live site: https://asarvath.github.io/M.I.A-Vision/

## VR mode

Tap 🥽 (or Menu → VR mode), turn the phone sideways, and put it in a phone
headset if you have one.

- **Look** at a card: the centre reticle highlights it.
- **Select**: hold your gaze on it for ~1.2 seconds (progress ring fills),
  or pinch thumb + index while looking at it.
- The launcher has YouTube, Browser, Spotify, PS5, Clock, Weather, Stocks,
  Help, Draw, Pop game, Settings and Exit VR.
- Each app opens a large VR panel with action cards below it.
  **Back** returns to the launcher; **Exit VR** leaves VR.
  Holding both fists for 1.2 seconds also exits, and the Exit VR button
  stays at the top of the screen.
- Clock, Weather, Help, Settings and Pop game work fully in VR.
  YouTube/Spotify play-pause and skip work in VR (audio keeps playing);
  PS5 shows the live cast when connected.
- Browser shortcuts and Stock symbols exit VR and open the real panel in
  normal mode, because web pages/video iframes cannot be drawn inside a
  VR canvas. "Open screen" does the same for any app.

Desktop testing: with no motion sensors, the mouse position is the gaze
and click selects.

## Camera and mirror

**Menu → Screens** has two camera controls (also in VR → Settings):

- **Camera: Back/Front** — switches between back and front camera. The
  choice is saved. On a PC with one webcam it keeps using that webcam.
- **Mirror camera: On/Off** — flips the camera view left-right.

Defaults: back camera normal (Mirror Off), front camera mirrored like a
selfie (Mirror On). If you toggle Mirror yourself, your choice is saved and
stays until you toggle it again, on either camera. Mirror applies to the
camera view, hand cursor, VR and snapshots together.
