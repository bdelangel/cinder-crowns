# Cinder Crowns
 
A turn-based hex war game in a single HTML file. You rule one of up to six realms on a generated map of land, sea, forest, hills and mountains. Recruit troops in your cities, march and sail your armies, and take every rival capital to win.
 
No build step, no dependencies, no server. It runs in any modern browser on desktop, iPad and iPhone (portrait and landscape, notch aware, with a full screen button).
 
The ruleset follows the classic Hex Empire formula, with extra options for bigger maps and faster play.
 
## Play
 
Open `index.html` in a browser, or host the repo with GitHub Pages and open the page URL (see Hosting below).
 
## How to win
 
Capture every rival **capital** (the castle). When a capital falls, that whole realm passes to the conqueror: its land and cities change hands and its armies scatter. If your own capital falls, your war is over (you can keep watching the rest). Games end in a stalemate after 400 turns, awarded to the realm holding the most.
 
## How a turn works
 
- **Orders.** Each turn you get a limited number of orders (the dots at the top). Every army can act **once** per turn, and each action spends one order.
  - Classic rules: 5 orders every turn.
  - Overhaul rules: 5 orders, plus 1 for every two cities you hold.
  - Or set your own number with the Orders per turn slider.
- **Select an army** (tap or click it). Highlighted hexes are where it can move. Red hexes are enemies it can attack, with your **chance to win** shown as a percentage.
- **Move** onto an empty hex, or onto your own army to **merge** (a stack tops out at 99 troops).
- **Size** button: choose how many troops to send: All, Half, a third, a quarter, all but one, or an exact number with a slider. Keys 1 to 4 pick the first four presets. The troops left behind can still act.
- **End turn** when you are done. The rivals then play their turns one after another.
 
## Cities, recruiting and supply
 
- **Cities** recruit troops for their owner every turn: towns give 2, capitals give 3 plus 1 for every 15 land hexes you hold.
- **Ports** (anchor icon) are coastal cities where armies can set sail.
- **Supply cap** (on by default): your realm can feed 20 troops plus 16 per city, and recruiting stops at that limit. Turn on **Unlimited army** to remove the cap.
- Capturing a city also captures the land around it, which feeds recruiting and morale.
 
## Land and sea
 
- **Movement.** Classic rules: 1 hex on land, 2 at sea per order. Overhaul rules: 2 on land, 5 at sea. Both are adjustable (land 1 to 4, sea 1 to 8).
- **Terrain.** Plains cost 1. Forest and hills cost 2 (when you move more than 1 hex). **Mountains are impassable.**
- **Strike within movement** (on by default, can be turned off). An attack costs one point of an army's move, so it can only hit enemies within its movement range: 1 hex on Classic, 2 on Overhaul (at sea, up to the sea move). Turn it off and armies march first and then strike, reaching one hex farther.
- **Stopping rules.** Entering an enemy city, or a hex next to an enemy army, ends a march.
- **Ports and fleets.** An army standing in a friendly port can set sail across the sea or a lake and land on any shore. Landing on an enemy is an **amphibious assault at -25% strength**.
- **Put to sea first.** An army in a port can sail out onto the sea, or attack an enemy fleet there, but it cannot land on or attack any **land hex** by sea in the same order. It has to be at sea first; on a later order it can land or strike from the water. On land, a port army moves exactly like any other army, so a port never gives extra land reach. This applies to the rivals too.
 
## Combat
 
Strength is troops multiplied by morale, then adjusted by where the defender stands:
 
| Defender is on | Bonus |
| --- | --- |
| A city | +20% |
| A capital | +35% |
| Hills | +30% |
| Forest | +15% |
 
The attacker gets -25% if it came by sea. The winner keeps survivors scaled by how lopsided the fight was. The hover or tap preview shows your odds before you commit.
 
## Morale
 
Every army has morale (the bar under it, 0 to 99) which scales strength from **-40% to +40%**.
 
- Winning raises morale, especially against bigger forces.
- Losing battles or cities nearby, sailing (-3 per turn) and marching without supply lower it.
- Armies recover inside your land, fastest in cities.
- Realm morale sets the spirit of newly recruited troops.
 
## Diplomacy
 
- **Peace treaties.** Offer a rival a truce from its card. It accepts if the war is going badly for it or it is busy elsewhere. A treaty lasts **12 turns**: neither side may attack or enter the other's land. One treaty per rival. Breaking one early costs morale and makes every rival trust you less. Rivals will also offer peace to you.
- **Rally speech.** Once per war, a speech gives every army +22 morale.
- **Rival behaviour.** Each rival picks a main enemy (shown on its card) and has its own personality: Aggressive, Cautious, Expansionist or Opportunist. Rivals avoid all ganging up on one realm unless it is running away with the game.
 
## Optional: Rail transfer
 
Off by default. When on, select an army standing in one of your cities and tap another of your cities (they glow purple) to send the chosen number of troops there for a few orders (default 2, adjustable 1 to 6). The arriving army merges with any army already there and cannot act again that turn. Useful on big maps so you do not march across the world one hex at a time. Only you can use it; the AI does not.
 
## Setup options
 
| Setting | Options |
| --- | --- |
| World type | Pangaea, Continents, Islands, Archipelago, Lakeland, Inland Sea, Twin Kingdoms, Highlands, Random |
| Map size | Small 24x15, Medium 36x23, Large 52x32, Huge 78x48 hexes |
| Rivals | 1 to 5 |
| Rival skill | Recruit, Captain, General (+1 order), Warlord (+2 orders and +1 recruit per city) |
| Starting army | Small 8, Normal 12, Large 20, Huge 35 troops |
| Movement | Classic, Overhaul or custom |
| Orders per turn | Default or any number up to 30 |
| Strike within movement | on / off |
| Unlimited army | on / off |
| Peace treaties | on / off |
| Rally speech | on / off |
| Rail transfer | on / off, plus order cost |
| Rival speed | Slow, Normal, Fast, Instant |
| Autosave | on / off |
 
The setup screen shows a live preview of the generated map. Press **New map** until you like it; the war starts on exactly that map. **Same map again** after a game replays it.
 
## Controls
 
| Action | Mouse / touch | Keys |
| --- | --- | --- |
| Select an army | Click or tap it | Space: next army |
| Move or attack | Click or tap a highlighted hex | |
| Troops to send | Size button | 1 all, 2 half, 3 third, 4 quarter |
| End turn | End turn button | Enter |
| Pan | Drag | |
| Zoom | Pinch or scroll | |
| Jump around | Tap the minimap | F whole map, H your capital |
| Cancel | Tap empty ground | Esc |
 
## Saving
 
- **Autosave** writes to your browser's local storage on that device after every move and when you leave the page. Clearing site data erases it.
- **Save to file** (menu) downloads a `.json` file. **Load save file** restores it on any device.
- **Save and refresh** (menu) saves, reloads the page and resumes your war. A red bar offers the same button if the game hits an error or a rival's turn takes too long.
 
## Project layout
 
Everything lives in one file, `index.html`:
 
1. **`HexCore`**: the rules engine and AI. It is pure logic with no DOM access, so it can be tested in Node (create a game, step the AI, serialize and load).
2. **Renderer and UI**: canvas map drawing, the HUD, menus and the setup screen.
 
## Hosting on GitHub Pages
 
1. Save the game file as `index.html` in the repo root.
2. In the repo, open **Settings, then Pages**.
3. Set the source to the `main` branch and the `/ (root)` folder.
4. The game will be live at `https://<your-username>.github.io/cinder-crowns/`.
 
The game loads its fonts from Google Fonts. Offline it falls back to system fonts.
 
## License
 
Add a `LICENSE` file of your choice (for example MIT).
 
