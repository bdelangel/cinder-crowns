# Cinder Crowns

A single-file, turn-based hex war game that runs in any modern browser. Lead your realm across a generated map of land, sea and mountains, take every rival capital, and be the last crown standing. No build step, no dependencies, no server.

Inspired by the classic Hex Empire formula: cities recruit troops, armies march hex by hex, ports let fleets set sail, and morale swings every battle.

## Play

Open `index.html` in a browser, or host the repo with GitHub Pages and visit the page URL.

Works on desktop, iPad and iPhone (portrait and landscape, notch aware, with a full screen button).

## Features

- **Generated maps** in four sizes (Small 24x15 up to Huge 78x48) and several world types, with a map preview and a New map button
- **1 to 5 AI rivals** at four skill levels
- **Land and sea warfare**: ports let armies sail and land on any coast; amphibious attacks fight at -25%
- **Port rule**: an army leaving a port cannot hit an enemy port in the same order, so you must put to sea first
- **Morale, terrain and city defence** all shape battles
- **Peace treaties** and a once-per-war **rally speech**
- **Rail transfer** (optional): move all or part of an army between your own cities for a few orders
- **Size menu**: send all, half, a third, a quarter, all but one, or an exact number of troops
- **Configurable rules**: movement presets or custom land and sea speed, orders per turn, capped or unlimited army size
- **Saving**: autosave in the browser, save and load files, and a Save and refresh button if anything freezes

## Controls

| Action | Mouse / touch | Keys |
| --- | --- | --- |
| Select an army | Click or tap it | |
| Move or attack | Click or tap a highlighted hex | |
| Choose troops to send | Size button | 1 all, 2 half, 3 third, 4 quarter |
| End turn | End turn button | Enter |
| Pan and zoom | Drag, pinch or scroll | |

## Saving

- **Autosave** writes to your browser's local storage on that device after every move and when you leave the page. Clearing site data erases it.
- **Save to file** downloads a `.json` file. **Load save file** restores it on any device.
- **Save and refresh** (in the menu) saves, reloads the page and resumes your war.

## Project layout

The whole game is one file: `index.html`. The rules engine is a pure-logic script at the top of the file (`HexCore`), followed by the renderer, UI and setup screen.

## Hosting on GitHub Pages

1. Rename the game file to `index.html` and push it to the repo
2. In the repo, open Settings, then Pages
3. Set the source to the `main` branch, root folder
4. Your game will be live at `https://<your-username>.github.io/cinder-crowns/`

## License

Choose a license that suits you, for example MIT. Add it as `LICENSE`.
