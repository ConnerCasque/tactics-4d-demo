# Tactics 4D

**[Download the Linux x86-64 demo](https://github.com/ConnerCasque/tactics-4d-demo/releases/latest/download/Tactics4D-Demo-Linux-v0.1.1.zip)** | [Release notes and checksum](https://github.com/ConnerCasque/tactics-4d-demo/releases/latest)

Extract the ZIP, open a terminal in the extracted folder and run **sh Launch.sh**. No Steam, Rust or Godot installation is needed.

### New in v0.1.1

Press **G** to switch to Dots. The dots now fade evenly around the selected unit as you orbit. Hold the camera still to see the stars drift at three different speeds.

### Playtest guide

    
    TRY THIS FIRST
    Left-click the second sphere, then press F. It moves one step along C,
    the fourth spatial axis. The first unit becomes a ghost. Click the green
    0 segment on the gauge to visit its slice and select it again.
    
    The white ring marks your selection. Colored boxes show legal moves.
    Units can share three coordinates, but cannot share all four. A solid
    unit takes click priority over a ghost. Click a ghost for its layer.
    
    CONTROLS
    A / D           X minus / plus
    Q / E           Y minus / plus
    W / S           Z minus / plus
    R / F           C minus / plus
    1 / 2 / 3 / 4   Hide X / Y / Z / C and show the other three axes
    Page Up / Down  Browse the hidden axis without moving a unit
    Home            Return to the selected unit's slice
    Right drag      Orbit the board
    Mouse wheel     Zoom
    G               Cycle Wireframe, Glass, Tactical and Dots
    
    The gauge arrow shows the selected unit's color coordinate. The white
    border marks the viewed C slice. Dots beside the gauge count units.
    The grid style is saved locally. Unit positions reset on launch.
    Close the window to quit.