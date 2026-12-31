## Overview
This is 4-spatial-dimensions tactics game. Final Fantasy Tactics is a 2-spatial-dimensions game.
What that means is in FFT, an unit needs to be at the "quadrants" (X,Y) and an attack needs to match those same 2 quadrants for an attack to land.
In 3D, a unit at position (X,Y,Z+1) would not be hit by an attack with a position of (X,Y,Z-1), because the attack would miss along the Z axis.
The same is true for 4D. If a unit is at (X,Y,Z,C+1) and you try to attack at (X,Y,Z,C-1) the attack will miss.

## Flanking

There are 3 "facing" settings. The first is a "no flanking mode", labeled -> "Facing / off". This means the game does not care what direction you attack from and all damage is the same.

The second setting is a "one face mode" labeled -> "Facing / Cardinal". This means you choose one axis and choose to face in the + or - of that direction. If the attacking unit is behind an other unit, and they are both "facing" the same direction (IE: the are both +X) that is a backstab as shown in the diagram below. 

              +X --->

    [A >] ---------> [D >]

    Attacker         Defender
    Facing +X        Facing +X
    
The next diagram is a side attack
```text
           +X --->   
           [A ](0X)
              v
              |
              |
              v
           [D >](+X)
```

I phrase this strangely because things get much stranger in the next flanking option.

The third setting has 2 axis of rotation, something possible because of the 4th spatial dimension. This is labeled -> "Facing / Double".
The basics are: you have 2 backs/fronts. This means you can have combinations of flanks leading to situations like these:


DOUBLE FACING — BACKSTAB

    +Y
     ^
     |
     |                [D +X +Y]
     |               /
     |              /
     |             /
     |    [A +X +Y]
     |
     +---------------------------> +X

    Attacker          Defender
    Facing +X +Y      Facing +X +Y


DOUBLE FACING — REAR FLANK

    +Y
     ^
     |
     |
     |  [A +X +Y] -------> [D +X +Y]
     |
     |
     +------------------------------> +X

    Attacker              Defender
    Facing +X +Y          Facing +X +Y


DOUBLE FACING — MIXED FLANK

    +Y
     ^
     |    [A +X -Y]
     |             \
     |              \
     |               \
     |                [D +X +Y]
     |
     +---------------------------> +X

    Attacker          Defender
    Facing +X -Y      Facing +X +Y


DOUBLE FACING — FRONTAL ATTACK

    +Y
     ^
     |
     |                [A -X -Y]
     |               /
     |              /
     |             /
     |    [D +X +Y]
     |
     +---------------------------> +X

    Attacker          Defender
    Facing -X -Y      Facing +X +Y

These options can happen in any pair of the 4 dimensions.

If you have another questions, please message me on Discord.


 
## Controls

| Control | Action |
| --- | --- |
| Left-click | Select a unit, destination or target on the current slice |
| Right-drag | camera controls |
| Mouse wheel | Zoom |
| **1** / **2** / **3** / **4** | Choose which axis to browse (X, Y, Z or C) |
| **Page Up** / **Page Down** | Step through C dimension on that axis |
| **Home** | Return to the selected unit's slice |
| **Esc** | Leave targeting, cancel guard selection or exit the walkthrough |
| **Reset** | Restart the fight with the same camera and grid style |

