# Fizzpixl 1.0.0

Fizzpixl 1.0.0 is a browser-based pixel editor with drawing and text tools, selection transforms, multiple project images, a reorderable frame-based animation editor, MP4 export, gradients, and reusable stencils. It runs locally without a build step or external dependencies.

## Run

Open `index.html` in a modern web browser. The editor creates a 680 × 480 canvas when it starts.

## Drawing

Choose a tool from the toolbar, then draw on the canvas:

- **Pencil** and **Eraser** draw with the selected brush size. Erasing paints black.
- **Bucket Fill** fills a connected area with the current color.
- **Eyedropper** picks a color from the canvas.
- **Line**, **Rectangle**, **Filled Rectangle**, **Circle**, and **Filled Circle** draw shapes.
- **Selection** lets you select, move, copy, cut, and paste rectangular areas.

Use the color swatches, color picker, or **Color** hex field to choose a color. The hex field accepts three- or six-digit values, with or without `#`. Brush sizes, zoom, and the pixel grid can be adjusted with the controls below the toolbar.

### Gradients

Choose the **Gradient** tool, set the start color with the color controls and the end color in **Gradient to**, then drag across the canvas to preview and apply a linear gradient.

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `B` | Pencil |
| `E` | Eraser |
| `G` | Bucket Fill |
| `I` | Eyedropper |
| `L` | Line |
| `M` | Selection |
| `[` / `]` | Decrease / increase brush size |
| `Escape` | Clear the selection |
| `Ctrl`/`Cmd` + `Z` | Undo |
| `Ctrl`/`Cmd` + `Shift` + `Z` or `Y` | Redo |
| `Ctrl`/`Cmd` + `C` / `X` / `V` | Copy / cut / paste selection |
| `Ctrl`/`Cmd` + `S` | Save project |
| `Ctrl`/`Cmd` + `Shift` + `S` | Export current canvas as PNG |

## Animation editor

Each project image has its own animation timeline:

1. Draw on the canvas to create the current frame.
2. Select **Blank Frame** to add an empty frame after the current one, or **Duplicate Frame** to copy it.
3. Click a frame thumbnail to edit that frame. Use **Delete Frame** to remove the selected frame.
4. Set the playback speed between 1 and 60 FPS, then select **Play** to preview the looping animation. Select **Stop** to return to editing.
5. Keep **Onion skin** enabled to see differently colored previews of non-black pixels from the previous and next frames that differ from the current frame. Turn it off whenever you want an unobstructed canvas.

The timeline always retains at least one frame. Playback temporarily disables canvas editing and frame controls.

## Stencils

Open **Stencil editor and library** to draw reusable 32 × 32 stencils. Select **New Stencil** before drawing a new one; choose a saved stencil to edit it. Left-click or drag to add pixels and right-click or drag to erase them. Name and save each stencil; the library persists in this browser. Choose a stencil in the list, select the **Stencil** tool, then click the canvas to stamp it in the current color. Use **Export Stencil** and **Import Stencil** to transfer stencil JSON files between browsers.

## Project files and export

- Enter an optional name and select **New File** to add another image to the project. If the name is blank, a unique `untitled` filename is generated. Use the project selector to switch between images.
- **Save PNG** exports the current canvas frame as a PNG.
- **Save Project** downloads the project as an `.fizzpixl` file, including its images, animation frames, and playback speeds.
- **Load Image** imports an image onto the current canvas.
- **Load Project** opens a saved project. The editor supports Fizzpixl 1.0.0 and earlier 0.9.0, 0.8.0, 0.7.0, 0.6.0, 0.5.0, 0.4.0, and legacy 0.3.0 projects.

Undo history is maintained separately for the currently edited frame and is reset when switching frames.
