# Dead Air - a map and reference app for a horror tabletop RPG

> A companion app for my horror tabletop campaign, styled as a CRT terminal. It includes a hand-drawn map, draggable markers, access codes, multiplayer sync, and ambient audio. Classified information appears through animated static as the party approaches its location.

**Live app:** https://dead-air-app.vercel.app (players receive access codes at the table; ask me for a demo code)

This repository describes the app. The source code is private.

<p align="center">
  <img src="screenshots/admin-map.jpg" width="900" alt="Operator map view">
</p>

---

## Overview

I run a homebrew *Kids on Bikes* campaign set in a fictional Pacific Northwest town in 1991, inspired by *Twin Peaks* and *Control*. Players are investigators with government "data chips" that grant different clearance levels. They use Dead Air during sessions to view the map, personnel files, and classified documents. As the GM, I control what each player can see and which information is revealed as they move around town.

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

- **Role-based access:** Each player's chip serial sets their access to files, personnel, maps, and location information. Operators have full access. Tabs and visible data depend on those permissions.
- **Session rooms:** The GM creates a room with a generated code such as `FOGGY-HARBOR-42`. Players join with the code, and Firebase Realtime Database syncs the session. An offline mode uses local state.
- **Map:** A hand-drawn town map with pan and zoom, draggable markers, a location list, and an information panel. The GM can move the party, characters, and files.
- **Fog of war:** Animated canvas static covers classified text until the party is close enough to its location.
- **Files and people:** Redacted dossiers, discoverable documents, and personnel records that fill in during the investigation.
- **Ambient audio:** Location-based sounds crossfade as the party moves.
- **Import/export:** Save and load the session as JSON for backups and preparation between games.
- **Mobile layout:** The information panel collapses to leave more space for the map.

## Technologies

React · TypeScript · Vite · Tailwind CSS · Canvas 2D · Firebase Realtime Database · Web Audio · Vercel

## Engineering notes

- **Static effect:** A canvas noise field animates over hidden text. Its intensity changes with the party's distance from the location. I tuned it for phone performance and the CRT appearance.
- **Shared session state:** Each room uses one state document. Views use the player's access flags to determine which parts to show, while GM changes sync to everyone in the room.
- **Offline mode:** The same components can use local state without a connection. JSON import and export let the GM save and continue a session offline.
- **Printed materials:** A separate Python and ReportLab project generates a GM screen, player reference cards, and pre-filled character sheets with the same dossier design.

## Status

Built January 2026 (~6k lines) and used in live sessions since.

## Development

I built the app using Claude Code for coding assistance. The setting, mechanics, and art direction come from my own campaign.

---

*Bret Merritt · [GitHub](https://github.com/bretm9) · [LinkedIn](https://www.linkedin.com/in/bret-merritt) · merrittbret9@gmail.com*
