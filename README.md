# Turtle Deck — TFT Personal Match Coach

Turtle Deck is a private, self-hosted personal dashboard used by only two
people (myself and my partner) for our own daily life — mail, work schedule,
and small personal tools. This repository documents one module of it: a
Teamfight Tactics stats coach built for my own account only.

## What it does

- Pulls my ranked TFT match history (`account-v1`, `league-v1`, `match-v1`)
  and shows placement trend, rank (LP) progression, and comp / augment / unit
  stats aggregated from matches I've actually played.
- Generates post-game coaching notes based strictly on that aggregated data
  (e.g. "you keep running comp X but it underperforms — comp Y has a better
  average placement over N games"). Recommendations only ever reuse
  item/unit/augment combinations that already appear in my own match history
  — nothing hypothetical is invented.
- This is a reflective, after-the-fact analysis tool checked between games —
  not a live overlay, not an in-game assist, and not something that plays or
  solves the game for the user. It just helps me understand my own patterns
  faster than manually reviewing 20 matches by hand.

## Usage pattern

- Refreshed at most once per hour automatically, plus an optional manual
  refresh.
- New match-detail calls are throttled (250ms between requests) and only
  fetch matches not already cached, so call volume stays low and steady.
- Not a public product, not monetized, no users beyond the developer.

## Access

Private, self-hosted for personal use — not publicly deployed, no public
instance or demo link. This repository exists to document the project for
the Riot Developer Portal Personal API key application.
