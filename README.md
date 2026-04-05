# Snap to Ground

A Unity editor and runtime tool that snaps GameObjects to the terrain/ground surface using physics raycasting.

## Features

- **Runtime snapping:** Automatic ground alignment on game start
- **Editor tool:** Menu command + keyboard shortcut for batch snapping in the editor
- **Physics-based:** Uses raycasting to find the actual ground surface
- **Undo support:** Full undo/redo in the editor
- **Optional spawning:** Runtime component can spawn prefabs after snapping

## Requirements

- **Unity 2019.4+** (or compatible version)
- **C#** scripting support

## Installation

1. Copy both `.cs` files to your Unity project:
   - `SnapToGround2.cs` (runtime component)
   - `SnapToGroundEditor.cs` (editor tool)

2. Ensure each target GameObject has a **Collider** component

## Usage

### Runtime (Automatic on Start)

1. Attach `SnapToGround2.cs` to any GameObject with a collider
2. Configure optional parameters in the inspector:
   - `objectToSpawn` — optional prefab to instantiate after snapping
   - `spawnDelay` — delay before spawning (seconds)
3. On game start, the object automatically snaps to the ground

### Editor (Manual Snapping)

1. **Select one or more GameObjects** in the scene hierarchy (all must have colliders)
2. **Use the menu:** `GameObject Tools / Snap to Ground`
3. **Or use the keyboard shortcut:** `Ctrl+G` (Windows/Linux) or `Cmd+G` (macOS)
4. All selected objects snap to the ground beneath them
5. **Undo** with `Ctrl+Z` if needed

## Configuration

### `SnapToGround2.cs` (Runtime)

Edit in the inspector or code:
```csharp
public GameObject objectToSpawn = null;
public float spawnDelay = 1.0f;
```

### `SnapToGroundEditor.cs` (Editor)

Menu item name and keyboard shortcut can be edited in the code:
```csharp
[MenuItem("GameObject Tools/Snap to Ground %g")]  // %g = Ctrl+G on Windows, Cmd+G on Mac
```

## How It Works

1. **Runtime:** On `Start()`, fires a raycast downward from the collider's lowest point
2. **Raycast hit:** Moves the object to align with the hit surface
3. **No ground:** Object stays in place if no ground is detected
4. **Optional spawn:** After snapping, optionally instantiates a prefab nearby

## Requirements for Objects

- **Must have a Collider:** At least one collider component (BoxCollider, SphereCollider, CapsuleCollider, etc.)
- **Ground geometry:** A terrain mesh or ground collider to raycast against

## Notes

- Works with any collider type (Box, Sphere, Capsule, Mesh, etc.)
- Raycast fires downward in world space; results depend on gravity direction
- Editor tool respects all undo/redo operations
- Both runtime and editor components work independently; you can use either or both
