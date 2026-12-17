# League of Legends Toolbox

**Live site:** https://jojosefixu.github.io/lol-toolbox/

A web app for browsing every League of Legends champion in one place.

- Search champions by name or title
- Filter by role: Assassin, Fighter, Mage, Marksman, Support, Tank
- Sort by difficulty, attack, defense or magic rating, base health, attack range or move speed
- Open any champion for their lore blurb, Riot's 0–10 ratings, base stats with per-level growth, and a link to their full page on the [League of Legends Wiki](https://wiki.leagueoflegends.com/)
- Browse champion to champion with the arrow buttons or ← / → keys, or jump to a random one
- Link straight to a champion with a URL like `.../lol-toolbox/#Ahri`

## How it works

The app is a single `index.html` file with plain HTML, CSS and JavaScript, hosted on GitHub Pages.

1. On load it asks Riot's public [Data Dragon](https://developer.riotgames.com/docs/lol#data-dragon) service for the list of game versions and picks the newest patch.
2. It downloads that patch's `champion.json`, which holds every champion's name, title, roles, ratings and base stats, plus the champion portrait and splash art URLs.
3. The data is cached in the browser's `localStorage`, keyed by patch version. On later visits, if the patch hasn't changed, the app loads instantly from the cache instead of downloading again. If the network fails, it falls back to the cached copy.
4. Search, filters and sorting run on the in-memory list, so they update instantly as you type.

Text from the API is escaped before it is placed on the page, so the app never inserts outside data as raw HTML.

## Planned features

- Player lookup with match history using the Riot Games API (needs a server to keep the API key private)
- Item and rune pages
- Side-by-side champion comparison

## Legal

League of Legends Toolbox isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
