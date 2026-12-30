# Tactics 4D | Demo v0.1.3

Extract the entire ZIP before playing. Keep all files together. No Steam, Godot or Rust installation required.

- [Download Windows x86-64](https://github.com/ConnerCasque/tactics-4d-demo/releases/download/v0.1.3/Tactics4D-Demo-Windows-v0.1.3.zip)  Run Tactics4D.exe. [SHA-256](https://github.com/ConnerCasque/tactics-4d-demo/releases/download/v0.1.3/Tactics4D-Demo-Windows-v0.1.3.zip.sha256)
- [Download Linux x86-64](https://github.com/ConnerCasque/tactics-4d-demo/releases/download/v0.1.3/Tactics4D-Demo-Linux-v0.1.3.zip)  Open a terminal in the extracted folder and run sh Launch.sh. [SHA-256](https://github.com/ConnerCasque/tactics-4d-demo/releases/download/v0.1.3/Tactics4D-Demo-Linux-v0.1.3.zip.sha256)

## Playtest guide

Press G or click the Grid button to cycle through Wireframe, Glass, Tactical and Dots. Tactical outlines only occupied cells and legal moves on the current slice. Dots adds gently moving points at the cell centers behind those same outlines. The boundary and ghosts remain visible. The game remembers your choice.

Left-click a solid sphere or pyramid to select it. A white ring and cell outline mark the selection. Colored outlines show available moves. Two units may share any three coordinates. A move into an occupied four-dimensional cell is blocked.

Player colors indicate C. Circles and triangles on the left track the sphere and pyramid. Red squares on the right track enemies. Clicking a ghost tells you which slice to browse before selecting it. A solid unit takes priority over a ghost at the same projected position. Home returns to the selected unitâ€™s slice.

Choose Move and click highlighted cells repeatedly. The range stays within two shared X, Y, Z and C steps of the round-start cell (gold when available). Bright gauge levels indicate reachable depths and the unit's current depth. Escape exits Move. Switching units discards the current preview. Confirm Move locks it in. Undo Move reverses one move at a time while the return path is clear. Wait asks whether to keep a pending preview. When both finish, their current cells become the next round's origins. Attack outlines all cells within two shared steps across X, Y, Z and C in red, even through occupied cells. Empty cells are preview-only. Enemy cubes turn bright red when in range. Browse to its slice and click the red cube. Clicking a valid enemy confirms any pending move and attacks. Damage depends on the Facing setting. Both players and the first enemy start at 10 HP. Defeated units leave the board. Victory or defeat restarts the encounter after three seconds. Reset restarts immediately and keeps the camera and grid style. Right drag and zoom work during enemy turns. After both players finish, enemies pursue and attack in sequence. An enemy that moved but still cannot attack has a 30% chance to split if its HP is even and a neighboring cell is free. Each half starts full at half the previous current HP. Copies act next round. Attack and Confirm Move in either order to finish automatically.

Keys 1â€“4 hide X, Y, Z or C. Page Up/Down browse the hidden axis. Click a color to browse C. The arrow tracks the piece's C coordinate even when another axis is hidden. Right drag orbits and scroll zooms.

Radius 5 gives 11 levels per axis and 14,641 cells.

## Facing

Choose Facing at the top of the board. Confirming a change restarts the encounter and saves the setting.

- **Off** deals 3 damage for every hit.
- **Cardinal** (default) guards one signed axis. Front, front diagonal, side, rear diagonal and back hits deal 3, 3, 4, 5 and 6.
- **Double** guards two different signed axes. For example, guarding +X and +C reduces a hit from +X+C to 2. A hit from -X-C deals 6. A rear hit with the other guarded axis neutral deals 5. Everything else deals 3, including +X-C and straight +X. Distance along a single axis never counts as two directions.

Choose Wait before attacking to set a guard. Click a selected direction to clear it or its opposite to reverse it. Browse slices to see the colored damage preview. Confirm ends the turn. Cancel or Esc returns to the previous action. White and cyan arrows show facing, with a signed label for a hidden direction.

In Attack, hover over an in-range enemy to see its guard, expected damage and your resulting facing. Attacking locks that facing through any later movement this turn. Ties favor the current guard, then X, Y, Z, C order. Enemies face the player they attack or pursue. Split copies inherit the parent's guard.

## Facing walkthrough

During a player turn, choose Cardinal Demo beside Reset. Back and Next step through nine examples. Replay returns to the start. Orbit and zoom freely. Exit Demo or Esc restores the encounter. The sphere coordinates are in X, Y, Z, C order relative to the cube. The walkthrough always uses Cardinal rules and leaves the current game unchanged.

## Experimental depth effects

Open Experimental at the bottom of the screen. Scroll to see all controls. Effects start off and your preferences are saved. Reset Defaults restores the original view.

- Try Exaggerated Perspective for a stronger difference in apparent size between near and far cells.
- Right-drag with Lenticular Effect enabled to reveal ghost units as you orbit. Dimensional Depth of Field softens ghosts on more distant slices.
- Choose Move or Attack to see Box Scaling, Box Ripple and Depth Color Gradient. The closest box starts blue and the farthest ends red. Each effect has its own reverse switch.
- Enable Boundary Light Waves to see soft light across the walls. Turn off Continuous Motion to freeze the waves while keeping camera parallax.
