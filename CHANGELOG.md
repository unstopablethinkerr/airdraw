# AirCanvas changelog

Each version below is one update pushed to the repo. To label them in git, find each commit with `git log --oneline` and tag it, e.g. `git tag v3 <commit-id>` then `git push --tags`.

## v12 (current)
- **Rotation fix (flat, in-plane only):** a shape rotated while drawing now spins flat on the page. The start corner stays pinned and the opposite corner follows the cursor, measured along the shape's own rotated axes. It no longer stretches or looks tilted back and forward.
- The twist is read from the knuckle line (index → pinky knuckles), so tilting the hand forward or back no longer rotates anything (v11 turned a pure tilt into about 7° of rotation; v12 gives 0°). An 8° dead zone, and a hand seen edge-on, are both ignored.

## v11
- **Activation gate:** hands are locked until their cursor enters the ✋ zone in the top bar. Going back into the zone, or holding ✌️ with the draw hand, pauses. It can be turned off in ⚙.
- **Click offset fixed:** a pinch clicks the button you were resting on just before you pinched. The yellow outline shows the button under the cursor. Hover-to-click is off by default.
- **Pointer mode** (toolbar button, or hold 🤟 with the draw hand): hands only click buttons and never draw.
- **Polygon** with 3–20 sides replaces Triangle. The star point count uses the same Sides setting.
- **Rotation:** twist the control hand while drawing a shape, use the rotate handle on a selected object, or pinch and twist the control hand while holding an object.
- **Defaults:** colour B white, smoothing 40.
- A hand that comes back elsewhere in view keeps its correct role.
- Tutorial: new "Activate your hands" step. Printable gesture sheet in `docs/`.

## v10
- 🧲 **Snap:** grid, corners and ends of existing objects, 15° line angles.
- ✋ **Select tool:** move, resize by corner squares, scale with control-hand pinch, Copy, Delete. All of it can be undone.

## v9
- Panels scale to fit any screen height (no scrolling), and the canvas ends where the panels begin.
- **Zoom:** − % + buttons, mouse wheel. Control-hand ✊ fist moves the paper.
- Fix: the paper no longer shifts when the fist opens (pans from the palm, stops on the first open frame, short hold before panning).

## v8
- Fill options: Off / Solid (colour B with an A outline) / Gradient A→B. SVG export keeps real gradients.

## v7
- Smoother drawing: pen stabilizer, smoothing on release, strokes start and end at the hand's true position (fixes unclosed stars), 📐 Straight mode.
- Everything moved to the right side: camera top-right, compact top bar, minimal hand chips.
- Drag sliders (pinch and slide) for Size, Opacity, Smoothing and Depth.
- New can be undone.

## v6
- Compact right panel: − / + steppers, Fill toggle, Layout and Symmetry side by side. 3D selection buttons moved to the toolbar.

## v5
- Palm eraser stays exactly where the cursor was (no jump to the palm centre).

## v4
- Two-column left toolbar, so every tool is on screen.

## v3
- In-app interactive tutorial (13 steps, auto-corrects left/right).
- Undo and Redo are buttons only (fist and thumbs-up gestures removed).
- Left/right matches a user sitting in front of a laptop camera by default.
- Undo/Redo and File buttons always reachable.

## v2
- Stable hand roles: hands are tracked by position, roles locked while both are in view, so the draw and control hands no longer swap.
- Option: one visible hand always draws.

## v1
- First release: 2D drawing (9 brushes, 6 shapes, layouts, symmetry), 3D sculpting (tubes, ribbons, primitives, materials), two-hand gestures, recognition feedback, PNG/JPG/SVG and STL/GLB/OBJ export, project save/open (.aircanvas.json), autosave. All libraries and the hand model bundled.
