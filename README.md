# NESCraft

*[Français](LISEZMOI.md)*

A first-person sandbox for the **NES**, in the spirit of a rudimentary
Minecraft. The world is a grid of cells rendered in pseudo-3D by raycasting.
Chop trees, dig the mine, craft tools and build a cabin: walls, door, roof,
furniture, torches. The world is saved.

- **MMC3** cartridge (mapper 4, TKROM board), 256 KB PRG-ROM, CHR-ROM and 8 KB
  of battery-backed PRG-RAM (save).
- Written entirely in 6502 assembly (ca65 / ld65).
- Tested on **Mesen 2**; target: a real NTSC NES with an Everdrive N8 Pro.

## Trailer

[▶ Watch the trailer (47 s)](nescraft_trailer_en.mp4)

## Play

Download `nescraft.nes` from the [latest release](../../releases/latest).
The game starts in English; pick **LANGUAGE** in the title screen menu to switch
to French (the choice is saved).

- **Emulator**: Mesen (recommended), FCEUX, Nestopia, RetroArch… (mapper 4,
  MMC3). The game is saved automatically (the emulator's `.sav` file).
- **Real NES**: with a flash cartridge such as the Everdrive N8 Pro.

---

## Controls

### In game

![Controls guide — NES controller](docs/controls_en.jpeg)

| Button | Action |
|---|---|
| **D-pad ▲ / ▼** | Move forward, backward |
| **D-pad ◄ / ►** | Turn |
| **Hold B + ◄ / ►** | Strafe (placing is then cancelled) |
| **A** | Strike the targeted block, enemy or sheep with the selected tool (bare hand otherwise: it only breaks trees). The hand on a door opens or closes it; on a workbench, chest or furnace, uses it; on a bed, offers to sleep until morning; on the cave or the ladder, goes down into the mine or back up. With meat selected: eats it (raw: half a heart, cooked: 2 hearts) |
| **B** (on release) | Places the selected item against the targeted face, or in front of you if nothing is targeted. A placed door extends the targeted block (panel perpendicular to the targeted face) |
| **Select** | Enters or leaves selection mode |
| **Start** | Pause |

### Selection mode (Select)

| Button | Action |
|---|---|
| **◄ / ►** | Previous / next inventory slot (the player doesn't move) |
| **A** or **Select** | Confirms the choice: back to the game |
| **B** | Small menu under the inventory: **CRAFT** (2×2 grid), **DROP** (the whole slot disappears, after a NO / YES confirmation), **CANCEL** |

### Chest, crafting and furnace screens

| Button | Action |
|---|---|
| **D-pad** | Moves the cursor |
| **A** | Chest: takes the item. Crafting: puts one unit of the current inventory slot; on the result, crafts it. Furnace: puts the ore or the fuel, takes the ingots |
| **B** | Chest: stores the current slot. Crafting: takes one unit back |
| **A on EXIT** or **Start** | Back to the game (the grid and the furnace go back into the inventory) |
| **Select** | Inventory selection mode (choose the item to place); **A** confirms the choice, **B** offers to drop the slot (NO / YES) |

### Pause menu (Start)

**▲ / ▼** to choose, **A** to confirm, **Start** or **B** to resume.

- **RESUME**
- **BACK TO START**: the island's starting point
- **RESET ISLAND**: the island goes back to its original state (with confirmation)
- **NEW WORLD**: another random island (with confirmation)
- **MUSIC YES / NO**
- **TITLE SCREEN**: back to the title screen (the game is already saved)

### Title screen

**Start** (or A) shows the game choice (**▲ / ▼**, **A** to confirm, **B** to go
back): **CONTINUE** or **ERASE** (with confirmation) if there is a save,
otherwise **NEW GAME**; then **LANGUAGE** (A switches between English, the
default, and French; the choice is saved) and **CREDITS**. Only one save: the
MMC3's 8 KB PRG-RAM can't hold more. It keeps about 1000 modified cells; past
that, the farthest felled trees are forgotten (they grow back) to make room for
new buildings.

A well-known old code, entered before Start, has a little effect on the next
new game…

### Music and sounds

Three original tunes: day (and the title screen), calm; night, danger lurks;
the mine, gloomy. The tune changes at nightfall and in the mine.

Effects: hits and broken blocks, sword, creaking or slamming door, placed
block, crafting (with a little fanfare the first time an item is crafted),
furnace fire, munching when you eat, cries of nearby creatures (bleats, growls, yelps) and their death
cries, a "tink" when a hit does nothing (unbreakable block, tool too weak).
With a single half-heart left, it blinks and you hear your heartbeat.

---

## Recipes

Shapes can be placed anywhere in the grid, as in Minecraft. The **2×2** grid
opens with Select, B, CRAFT; the **3×3** grid with the hand (A) on a
**workbench**. A recipe more than 2 cells wide or tall needs the workbench.

Legend: `B` wood, `P` planks, `S` stick, `R` stone, `C` coal, `F` iron ingot,
`L` wool, `·` empty cell.

### Materials

| Result | Shape | Grid |
|---|---|---|
| 4 planks | `B` | 2×2 |
| 4 sticks | `P`<br>`P` | 2×2 |
| 4 bricks | `R R`<br>`R R` | 2×2 |
| 4 torches | `C`<br>`S` | 2×2 |

### Building and furniture

| Result | Shape | Grid |
|---|---|---|
| Workbench | `P P`<br>`P P` | 2×2 |
| 6 roofs | `P P P` | workbench |
| 3 doors | `P P`<br>`P P`<br>`P P` | workbench |
| Chair | `S ·`<br>`P P`<br>`S S` (or its mirror) | workbench |
| Chest | `P P P`<br>`P · P`<br>`P P P` | workbench |
| Bed | `L L L`<br>`P P P` | workbench |
| Furnace | `R R R`<br>`R · R`<br>`R R R` | workbench |

### Tools

Wood (`P`), stone (`R`) or iron (`F`) for the head, always sticks for the
handle. Axes also accept their mirror.

| Result | Shape | Grid |
|---|---|---|
| Axe | `X X`<br>`X S`<br>`· S` | workbench |
| Pickaxe | `X X X`<br>`· S ·`<br>`· S ·` | workbench |
| Sword | `X`<br>`X`<br>`S` | workbench |

`X` = `P` (wood), `R` (stone) or `F` (iron).

Wear: wood 32 hits, stone 64, iron 128; a tool stored in the chest comes back
out as new. You need a pickaxe for stone and brick, and a stone pickaxe for
iron ore.

### Furnace

The hand (A) on a furnace opens its screen: **iron ore** in the ore slot,
**fuel** in its own slot (coal: 4 ingots, wood: 2, planks: 1). One iron ingot
every 4 s while the screen is open. **Raw meat** also goes in the ore slot: it
gives cooked meat at the same pace.

## Mine

The mine entrance (a cave in a mound of rocks) is hidden somewhere on each
island, far from the starting area: you have to explore to find it. It holds
coal and iron ore.

## The dragon

A **golden gate** is hidden on each island, farther away than the cave. It
leads to a mysterious room: a block of gold (only the iron pickaxe can break
it) guards an iron door, behind which the island's dragon awaits.

The green and gold dragon walks around its arena, spits fireballs (one heart
each) and bites up close. Only **stone** and **iron** swords hurt it (iron hits
harder). Wounded, it gets restless: faster, more fire, then it turns red and
gold. Defeated, it leaves a **diamond**: taking it (A) ends the adventure,
showing your play time. Dying in the arena costs nothing: you come back to the
room with your whole inventory.

## Sheep

Twenty-two sheep roam each island by day. At night they hide, except the one
you already have in sight. Killed, they often give **meat** and sometimes
**wool** (for the bed), then another one appears elsewhere.
