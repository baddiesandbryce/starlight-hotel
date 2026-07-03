# 🏨 Starlight Grand Hotel

A pretend-hotel game you play with friends. One person is a **guest** checking into
the hotel; the others run the **front desk, bellhop, housekeeping, concierge, or
manager**. Guests book rooms, order room service, and message the staff — and the
staff race to help them and earn tips.

It's one self-contained HTML file. No install, no build step. Open it and play.

## How to play

1. Open the site (or `index.html`) on **each person's device**.
2. Everyone types the **same Hotel Code**.
3. One person picks **I'm a Guest**, the others pick a **staff job**.
4. Guests send requests; staff reply and earn tips. Have fun!

> You need **2+ devices/tabs** — it's a multiplayer game, so you need at least a
> guest and a staff member.

## How it's built

- `index.html` — the game (this is what gets served online).
- `hotel.html` — the exact same file; the source of truth I edit.
  After editing, copy it over: `cp hotel.html index.html`.
- Devices talk to each other over [ntfy.sh](https://ntfy.sh) — a free public
  message channel. There's no server of our own.

Made with 💛 at the Starlight Grand.
