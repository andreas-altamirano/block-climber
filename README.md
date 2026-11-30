# Block Climber

An endless vertical platformer where the ball *is* the Bitcoin price. Climb from $0 to $100,000,000 (1 sat = $1) while dodging hazards, fork catastrophes, and threats to Bitcoin along the way.

**Play:** https://block-climber-one.vercel.app

## Features
- Single-file HTML5 canvas game, no build step, no dependencies
- Platform types: solid, crumbling, moving, see-saw, teleporter, spring, hazard
- Fork events at historical checkpoints (2013 accidental fork, Blocksize Wars, SegWit/BCH, BSV, Taproot, Ordinals, BIP-110)
- Original synthesized chiptune soundtrack (WebAudio, nothing sampled)
- Keyboard (arrow keys) on desktop, tap left/right side on mobile

## Nostr leaderboard
Scores are signed Nostr events, so no accounts or servers are involved.
- Signing: NIP-07 browser signer (e.g. Alby, nos2x). Submitting is desktop-only for now
- Identity: NIP-05 verified name, kind-0 profile metadata
- Score event: kind 30078 (replaceable), tags `d=block-climber-v1-score`, `t=block-climber-v1`
- Read directly from public relays over WebSocket

Known limits: scores are client-side and can be forged; relays are best-effort.

## Run locally
Open `index.html` in a browser, or `python3 -m http.server 8000` and visit http://localhost:8000.

## Author
Anda: anda@nostrplebs.com
