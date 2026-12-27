# Dirt Digger drill map

See the holes you have drilled in Dirt Digger on a map, plan your mine, and get help with the first hours of Rags to Riches. Unofficial fan tool, not made by Zirtola Games.

## How to use it

1. Open the map page in Chrome on Windows.
2. In File Explorer, go to `%LOCALAPPDATA%\GranitePit\Saved\SaveGames`.
3. Drag the `Sites` folder onto the page and leave the tab open. The map updates every time the game saves.

You can also press **Pick the Sites folder**. Then you load the save again yourself to update the map.

Pressing F5 keeps the map, but Chrome drops the page's access to the folder, so drag `Sites` in again to keep it updating.

## What it shows

- Every hole, coloured by grade, gold per m², cover over the pay, pay thickness or depth to bedrock
- Layers and samples for each hole, and how far is left to dig to the pay
- Where you have dug and filled
- Roads, and the rivers and water in your save
- Contours (height lines) that follow your pits and piles. They are off at first
- An optional estimate of the grade between holes
- Your machines and map pins
- A sortable list of holes, and CSV export
- Shops and the material yard (Claim 1)
- English and Norwegian, with a short tour and a Help page

Turn layers on and off under **Show on the map**.

## New to the game?

The map starts in a simple view.

- **Getting started**: a list for the first hours of Rags to Riches. You can also mark where you panned and how much gold you found.
- **Plan the mine**: suggests where to start digging and up to three places for the wash plant, and says why. Pick one of them on the map, or choose your own place. Suggestions stay off the road.
- **Money**: about how much your wash plant makes an hour, and how long to save for the next machine.

## Conveyors

Draw the area you want to dig and tick **Conveyors**. The map then:

- splits the area into stages and shows them in colour, in the order to dig them
- draws belts from the hopper to the wash plant, and for tailings back into the hole you have finished
- counts the belt sections, hopper and generators you need, and what you are missing
- shows whether it pays to move the wash plant along the way

You can move the plant, the hopper and the dump, or draw the belt yourself.

## Advanced view

Press **Advanced** for more:

- Draw a section through the ground
- Suggestions for where to drill next
- Gold left in ground you have already dug
- How much gold your wash plants lose
- Loans, number of trucks, and which blocks to dig first

The figures are estimates from your own holes and samples. Machine prices are approximate, so check them in the shop. The conveyor plans have not been tried out in the game yet.

You can load the game's own map as the background from your installed game (`GranitePit-Windows.pak`). This works for Claim 1 only.

## Modded maps

Modded maps are partly supported, and have not been tested with a real one yet.

| | Claim 1 and Black Fork | Modded maps |
|---|---|---|
| Holes, digging, water, machines and pins | Yes | Yes |
| Plan the mine and conveyors | Yes | Yes |
| Roads | Built in | Draw them, or load them from the map file (`.ddmap`) |
| Contours | Whole map | Only where the ground has been changed |
| Shops and the material yard | Claim 1 only | No |

If you have a modded map where something is wrong, please tell me which map it is.

## Privacy

The page reads your save in your own browser and never changes it. Nothing is uploaded. Your browser remembers the map while the tab is open, and the game map if you load it. Your pan samples and the roads you add stay in the browser until you delete them.

Tested on Claim 1 with a save from Dirt Digger 0.5.18.
