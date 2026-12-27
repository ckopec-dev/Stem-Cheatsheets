# Blender Cheatsheet

## Tutorials

- [Donut 2026](https://www.youtube.com/watch?v=z-Xl9tGqH14)
- [ABSOLUTE Beginner Basics.. Blender For Noobs 2025](https://www.youtube.com/watch?v=peSv5IT5Ve4)

## Basic interface

- Viewport: main window to view the scene. In a new scene, it contains a camera, cube, and a lamp.

## Basic navigation

- **Select** object: left click
- **Add** item to scene: shift + A
- **Remove** item from scene: left-click to select, then Delete key
- **Orbit** selected object: middle mouse click
- **Pan** around entire scene: shift + middle mouse click
- **Zoom** in/out: mouse wheel
- **Focus** on selected object: num pad .
- **Move** selected object: g (for grab) + mouse move, left mouse click to release
  - To lock movement to an axis, press x, y, or z after the g
- **Scale** selected object: s (for scale) + mouse move, left mouse click to release
  - To lock movement to an axis, press x, y, or z after the s
- **Rotate** selected object: r (for rotate) + mouse move, left mouse click to release
  - To lock movement to an axis, press x, y, or z after the r
- **Extrude** selected object: e (for extrude) + mouse move, left mouse click to release
- Above also work in edit mode. You can, for example, scale a single face
- Cycle mode (object/edit): tab
- Add **edge** (loop cut): ctrl-R
- Add **bevel**: ctrl-B (smooths)
- Render the scene as an image: F12
- Switch to camera view: num pad 0
- Change properties (e.g. color) of an object in the Properties window

## Modeling

- Make selected object appear smoother: right-click, select Shade Smooth
- Edit the object's mesh: change "Object Mode" to "Edit Mode" (upper left 2nd menu). Left-click to select mesh point. G to grab point and move and left-click to release.
- Edit with proportional editing: o-key. Now grabbing affects everything in the circle, which can be adjusted with the mouse wheel.
- Duplicate selected object: shift-D

## Scripting

- You can run scripts directly through Blender's bundled Python executable in headless mode

`blender --background --python your_script.py`

## From Donut Tutorial

- orbit: middle-mouse click, drag
- pan: shift middle-mouse click, drag
- zoom: mouse scroll wheel
- fly to selected object: numpad period 
- delete selected object: delete
- add new object: menu->add->mesh->object
        - add object window (e.g. torus) is available initially. 
- change shading of selected object: right-click, shade
- move selected object: g (for grab)
- rotate selected object: r (for rotate)
- scale selected object: s (for scale)
- lock g/r/s to axis: press x/y/z (e.g. g then x)
- switch mode (menu or tab): object/edit
- switch selection type (menu): vertex(1)/edge(2)/face(3)
- delete a face: select it and delete (or x), and confirm
- make object thicker: add solidify modifier (applies to entire mesh)
- smooth edges: add subdivision surface modifier (change levels viewport to change the number of times it increases/decreases the geometry)
- add loop cut (increase edges/vertices): ctrl-R
- add loop cut to a single face: select case, then ctrl-I. use mouse to adjust, then left-click to place. if you need to modify after it's been placed, press G twice to edit
