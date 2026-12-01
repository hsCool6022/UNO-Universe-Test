# UNO-Unlimited

## Friend chat (online play)

During an online game, the old top-left **Clockwise / Counterclockwise** pill is now a **💬 Chat** button. Tap it only when you want to send a message, use quick replies, or read the full history. Incoming messages now appear as a small bubble on the game screen automatically, so you do not have to open chat just to read them. An unread badge still appears on the button, and opening chat clears it. The turn direction is still shown inside the clock pill (for example `⏱ 01:24 · ↻ CW`). On phones, chat opens as a compact short box with a scrollable message area and a smaller typing/quick-reply area.

Chat messages travel over the same PeerJS room connection as the game, work in the lobby and during play, and are cleared when you leave the room.

## Voice chat reliability

Voice now uses one call per pair with a deterministic owner (the lower peer ID calls), so four players connecting at the same time no longer create duplicate/glaring calls. Calls are staggered and retried with backoff. Mono audio, noise processing, and a capped Opus bitrate (10 kbps on slow/save-data connections or with 4+ players, otherwise 18 kbps) keep it usable on low internet.

Switching the mic on or off rebuilds calls with the current stream, so a player who joins voice late is actually heard. If the browser blocks audio autoplay, tap anywhere once to enable playback. Voice requires HTTPS or localhost for microphone access.

## Video call

The online HUD now has a **📹 Video** button next to **🎤 Voice**. Turning video on also turns the mic on for a real video call, and your camera feed appears inside your own emoji avatar. Every connected player who turns video on appears inside their own emoji/avatar slot, so the table keeps its normal layout. Turning video off removes the face and falls back to the emoji.

Video uses the same one-call-per-pair ownership, retry, and rebuild system as voice. Camera resolution and frame rate are reduced on slow/save-data connections or with 4+ players, with a capped video bitrate to keep group calls usable. If the mic is blocked but the camera is allowed, the call continues in video-only mode. If the camera is blocked, the game shows a message telling you to allow camera access for the site and try again. Camera and microphone access requires HTTPS or localhost and browser permission.
