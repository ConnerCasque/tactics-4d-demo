# Tactics 4D

You control a sphere and a pyramid in a turn-based fight on a four-dimensional grid. Take out every orange enemy before you lose both of your units.

## Play the demo (v0.1.4)

Extract the whole ZIP and keep the files together. You don't need Steam, Godot or Rust to play.

| Download | How to start | Checksum |
| --- | --- | --- |
| [Windows (x86-64)](https://github.com/ConnerCasque/tactics-4d-demo/releases/download/v0.1.4/Tactics4D-Demo-Windows-v0.1.4.zip) | Double-click `Tactics4D.exe`. | [SHA-256](https://github.com/ConnerCasque/tactics-4d-demo/releases/download/v0.1.4/Tactics4D-Demo-Windows-v0.1.4.zip.sha256) |
| [Linux (x86-64)](https://github.com/ConnerCasque/tactics-4d-demo/releases/download/v0.1.4/Tactics4D-Demo-Linux-v0.1.4.zip) | Open a terminal in the extracted folder and run `sh Launch.sh`. | [SHA-256](https://github.com/ConnerCasque/tactics-4d-demo/releases/download/v0.1.4/Tactics4D-Demo-Linux-v0.1.4.zip.sha256) |

## Try this before you move

Click **+3** on the colored scale on the right. The faint orange cube turns solid and your units fade. Press **Home** to get back to your sphere.

Nobody moved. You just switched between two 3D slices of the board. The fourth coordinate, **C**, tells you which slice a unit is on. Your units start at C = 0 and the cube starts at C = +3.

The scale shows your units on the left and enemies on the right. If one of your units looks like a ghost, click it to find out which slice it's on.

## Your first round

The nearest enemy starts six steps away. You can move two steps each round, so you'll need to close the gap first.

1. Find the sphere with the white ring. Click **Move**, then click a dot toward the orange sphere.
2. You can try as many dots as you like within two steps of your starting cell. **Undo Move** backs up one move. The gold dot marks your starting cell.
3. Click **Confirm Move**, then **Wait**. With the default rules, pick a direction to guard and click **Confirm**.
4. Take the pyramid's turn. Then the enemies get theirs.

You can split those two steps across axes. To take one step along C and one along X, click **Move**, pick the next slice on the scale, then click a dot one step away along X.

Switching units discards an unconfirmed move. If you click **Wait** with a move pending, the game asks whether to keep it.

## Attacking

Click **Attack** to see what you can hit within two steps. Other units don't block attacks. If a number on the C scale has a red border, click it to see the target on that slice.

**Aim for the red enemy.** A red dot can be an empty cell. Each line matches its dot, and by default the dots closest to the camera are blue while the farthest are red. Hover over an enemy in range to preview the damage, then click to attack.

You can move and attack in either order. **Attacking locks in any move you're previewing.** Doing both ends that unit's turn. Use **Wait** to skip an action.

**Where did the extra enemy come from?** An enemy that moves but still can't attack has a 30% chance to split. It needs an even number of hit points and an empty neighboring cell. A 6 HP enemy splits into two 3 HP enemies. The new one acts next round.

## Facing

Open **Cardinal Demo** beside **Reset** and compare steps 5 and 6. Neither piece moves, but the cube turns to face +C. The same hit now deals 3 damage instead of 4. Press **Esc** to return to your fight.

Attacking sets your facing for the rest of the turn, even if you move afterward. If you haven't attacked, **Wait** lets you choose your guard. The dots then show how much damage you'd take from each position.

Changing **Facing** at the top of the screen restarts the fight and saves your choice.

- **Cardinal** (default) lets you guard one direction. Front hits, including diagonals, deal 3 damage. Side hits deal 4, rear diagonals 5 and backstabs 6.
- **Double** lets you guard two directions on different axes. Say you guard +X and +C. A hit from (+X, +C) deals 2 damage. A hit from (−X, −C) deals 6. If the attacker is behind you on one of those axes and level with you on the other, you take 5. All other hits deal 3.
- **Off** makes every hit deal 3 damage.

## Controls

| Control | Action |
| --- | --- |
| Left-click | Select a unit, destination or target on the current slice |
| Right-drag | Orbit the board |
| Mouse wheel | Zoom |
| **1** / **2** / **3** / **4** | Choose which axis to browse (X, Y, Z or C) |
| **Page Up** / **Page Down** | Step through slices on that axis |
| **Home** | Return to the selected unit's slice |
| **Esc** | Leave targeting, cancel guard selection or exit the walkthrough |
| **G** | Cycle through Wireframe, Glass, Tactical and Dots |
| **Reset** | Restart the fight with the same camera and grid style |

If the grid gets in the way, press **G** until you reach **Tactical**. Open **Experimental** at the bottom of the screen to adjust line thickness, dot size, depth colors, ghost blur and wall lighting.
