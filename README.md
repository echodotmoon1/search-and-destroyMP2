# Dustline

Browser tactical shooter (Three.js). Offline vs bots, or online with friends.

## Put it on GitHub Pages

1. Create a repository and upload every file in this folder (keep them at the top level, next to `index.html`).
2. Repository **Settings → Pages → Build and deployment**: Source = "Deploy from a branch", Branch = `main`, folder `/ (root)`. Save.
3. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.

No build step and no server needed.

## Online play

- **Host online**: your browser runs the match and shows a 5-character room code (also in the pause menu, with a "Copy invite link" button).
- **Join online**: friends enter the code, or just open the invite link (`...?join=CODE`).
- Up to 10 players. Bots fill every empty slot and take over if someone leaves.
- The host picks game type (Search & Destroy / Team Deathmatch), mode and bot difficulty.
- The match keeps running while the host's pause menu is open or the tab is in the background, but it ends for everyone if the host closes the tab.
- Cheat codes are disabled in online matches.

How it works: players connect directly over WebRTC using [PeerJS](https://peerjs.com/). PeerJS's free public broker (`0.peerjs.com`) is only used for the handshake; its public STUN/TURN servers help players behind home routers connect. Very strict school or office networks can block WebRTC; if a friend can't connect, try a different network or have someone else host.

## Roles (v9)
Every match, you and each bot get a random role (no duplicates within a team). Each role has a passive perk and a gadget on **4** (uses refill every round in S&D, every life in TDM).

| Role | Perk | Gadget (4) |
|---|---|---|
| Rusher | Momentum: +10% move speed | Overdrive: +30% speed for 3s (2 uses) |
| Support | Field Medic: you and nearby teammates regen 4 HP/s after 3s without damage | Stim Gun: heal the teammate you aim at, or yourself, +40 HP (3 uses) |
| Anchor | Fortified: spawn with at least 50 armor | Trip Mine: arms after 1.5s, max 2 out (2 uses) |
| Flanker | Backstab: +15% damage to enemies facing away, footsteps silent to bots | Recon Dart: marks enemies near the aim point for 5s (2 uses) |
| Roamer | Tracker: enemies that shoot you are marked for 3s | Pulse Scan: marks enemies within 20m for 3s (1 use) |
| Predator | Bloodlust: every kill grants +7.5% damage for 3s and marks nearby enemies once | Hunter's Mark: marks the enemy in your crosshair for 6s (2 uses) |

Marked enemies show a red diamond through walls and on the radar for the whole team.

## Friendly fire
Hosts choose Friendly fire On/Off in the menu (Host online) or the pause menu. Off blocks all damage between teammates (your own rocket/grenade damage to yourself still applies). Offline matches always have it on.
