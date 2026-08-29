# Dead Air — a CRT-terminal map tool for a horror tabletop RPG

> A "tactical information system" companion app for a horror tabletop campaign: a pan/zoom hand-drawn town map with draggable markers, role-based access codes, a proximity-based fog-of-war that redacts classified intel behind animated static, live multiplayer sync, and proximity-crossfaded ambient audio — all wrapped in a convincing scanline-and-phosphor terminal.

🔗 **Live app:** https://dead-air-app.vercel.app (access codes are handed out at the table — ask me for a demo code)

This repo is an overview of a closed-source project. The source is private — I'm happy to walk through it in an interview.

<p align="center">
  <img src="screenshots/admin-map.jpg" width="900" alt="Operator map view">
</p>

---

## Overview

I run a homebrew *Kids on Bikes* campaign set in a fictional Pacific Northwest town in 1991 — Twin Peaks by way of *Control*. Players are investigators with government "data chips" that grant different clearance levels. Dead Air is the terminal they log into during sessions: the map, the personnel files, the classified documents — and, for the GM, the controls that decide what each player is allowed to see and when the static clears.

## Screenshots

| Boot / login | Session room code |
|---|---|
| ![Login](screenshots/login.jpg) | ![Room code](screenshots/room-code.jpg) |

| Personnel | Files (redacted intel) |
|---|---|
| ![People](screenshots/people.jpg) | ![Files](screenshots/files.jpg) |

| Operator (GM) controls | Player view (limited clearance) |
|---|---|
| ![Admin](screenshots/admin.jpg) | ![Player map](screenshots/player-map.jpg) |

<p>
  <img src="screenshots/mobile-login.jpg" width="220" alt="Mobile login">
  <img src="screenshots/mobile-map.jpg" width="220" alt="Mobile map">
</p>

## Features

- **Role-based access** — each player's chip serial unlocks a clearance level (file access, personnel access, cartographic access, location intel, or full operator access); the UI, tabs, and data each role can see are derived from that access.
- **Session rooms** — the GM creates a room with a generated code (`FOGGY-HARBOR-42` style) and players join it; state syncs live through Firebase Realtime Database. An **offline mode** runs the same UI with no sync.
- **Map** — a hand-drawn town map with pan/zoom, draggable party and character markers, a registered-locations list, and a location-intel side panel; the GM can set the party's position and re-position characters and files.
- **Fog of war** — classified text is hidden behind **animated canvas static** and only resolves when the party is close enough to the location that holds it.
- **Files & people** — dossiers with redaction, discoverable documents, and personnel records that fill in as the investigation progresses.
- **Ambient audio** — location-based ambience that crossfades by proximity.
- **Import/export** — the whole session state as JSON, for backups and prep between sessions.
- **Mobile layout** — a collapsible info panel so the map stays usable on a phone at the table.

## Technologies

React · TypeScript · Vite · Tailwind CSS · Canvas 2D · Firebase Realtime Database · Web Audio · Vercel

## Engineering notes

- **The static is the product.** The redaction effect is a canvas noise field animated per frame over the hidden text; it had to look like a dying CRT, stay cheap enough for a phone, and resolve smoothly as proximity changes.
- **One state, many clearances.** The room state is a single document; every view derives what it may render from the user's access flags rather than duplicating data per role, so the GM's changes show up for every player instantly and consistently.
- **Offline-first at the table.** The same components run against local state when there's no connection, and the GM can export/import state so a bad venue Wi-Fi never ends a session.
- Companion print pipeline (separate project): Python/ReportLab generators for a redacted-dossier GM screen, player reference cards, and pre-filled character sheets in the same visual language.

## Status

Built January 2026 (~6k lines) and used in live sessions since.

## Process

Built solo with Claude Code as a pair-programmer; the setting, mechanics, and art direction are my own campaign material.

---

*Bret Merritt · [GitHub](https://github.com/bretm9) · [LinkedIn](https://www.linkedin.com/in/bret-merritt) · merrittbret9@gmail.com*
