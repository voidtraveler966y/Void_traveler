# coloredblocks-api

A small Cloudflare Worker that shows the latest versions of my Minecraft mods on my personal website
([Void Traveler](https://voidtraveler966y.github.io/Void_traveler/)).

Mods it reads (all published by me on CurseForge as **McModder**):

- [ColoredBlocks By McModder](https://www.curseforge.com/minecraft/mc-mods/coloredblocks-by-mcmodder)
- [Horse Stats By McModder](https://www.curseforge.com/minecraft/mc-mods/horse-stats-by-mcmodder)

## What it does

- Reads data for **my own mods only** from the CurseForge API (read-only).
  The mods are listed in an allow-list inside `worker.js`; requests for any other project are rejected.
- Returns the latest version, release date, supported Minecraft versions and loader, download count and changelog as simple JSON.
- Links to the official CurseForge file pages. **No mod files are hosted or redistributed**; all downloads go through CurseForge.
- Responses are cached for 1 hour per mod, so the CurseForge API is called about 24 times a day per mod
  (about 50–75 requests per day in total).

## Endpoints

`GET /coloredblocks`
`GET /horsestats`

Example response:

```json
{
  "name": "ColoredBlocks By McModder",
  "version": "1.3.0",
  "fileName": "coloredblocks-1.3.0-neoforge-1.21.1.jar",
  "fileUrl": "https://www.curseforge.com/minecraft/mc-mods/coloredblocks-by-mcmodder/files/...",
  "fileDate": "2026-11-28T00:00:00Z",
  "releaseType": "Release",
  "mcVersions": ["1.21.1"],
  "loaders": ["NeoForge"],
  "totalDownloads": 1234,
  "changelog": ["..."]
}
```

## Setup

1. Create a Cloudflare Worker and paste `worker.js`.
2. Add the CurseForge API key as a **secret** named `CF_API_KEY`
   (the key is never stored in this repository or shown to website visitors).
3. Deploy.

Author: McModder
