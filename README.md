<h1 align="center">Carbide Create - 2D CAD and CAM Toolpath Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-e11d48?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Carbide Create - CNC toolpath software, vector drawing, G-code export, engraving</i></p>

<p align="center"><img src="./assets/cover.png" alt="Carbide Create on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Install in One Click</h2>

<p align="center">
  <a href="https://juliasantoso76.github.io/carbide-create/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Carbide Create

Carbide Create is a 2D CAD/CAM application from Carbide 3D for the Windows desktop. It combines vector drawing, toolpath generation, and G-code export so CNC routing and engraving users can design parts and produce machine-ready files in one place.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU / Display | 1280x720, OpenGL 2.1 | 1920x1080, dedicated GPU |
| Storage | 200 MB free | 1 GB free on SSD |
| Interface | USB port for controller | USB 2.0 or 3.0 direct connection |

## Recipes

### Recipe 1: Create a profile cut around a rectangle
​
Set up a simple outside contour cut on a rectangular part blank.

1. Open a new job and set the stock width, height, and thickness in the Job Setup dialog.
2. Select the Rectangle tool and drag a shape, then type exact dimensions in the Width and Height fields.
3. Open the Toolpath panel, choose Profile, pick a flat end mill, and set the cut depth.
4. Choose Outside/Right for the offset direction, then click OK and preview the path.

**Gotcha:** If the profile offset is set to Inside the bit cuts the hole instead of the part, so verify the offset side before exporting.

### Recipe 2: V-carve text onto a sign blank

Engrave lettering with a V-bit for sharp interior corners.

1. Select the Text tool, click the canvas, type your words, and set the font and height in the Text panel.
2. Choose the V-carve toolpath and assign a V-bit from the tool library.
3. Set the flat depth if you want a level bottom, or leave it for a full-depth V cut.
4. Click OK, review the toolpath preview for uncut islands, and save the job.

**Gotcha:** Fonts with very thin strokes can fall below the V-bit tip radius and produce gaps, so pick a font with adequate stroke weight.

### Recipe 3: Export G-code for a GRBL-based controller

Produce a machine-ready file from a finished toolpath.

1. Confirm all toolpaths are computed with no red error markers in the Toolpath list.
2. Click Save G-code and choose the post processor that matches your controller.
3. Name the file, select the .nc or .gcode extension, and save to a folder you can reach from the machine.
4. Open the file in a sender like Carbide Motion and verify the tool numbers and zero position.

**Gotcha:** Multiple toolpaths using different bits require a tool change, so order toolpaths by bit and re-zero Z between them.

### Recipe 4: Import an SVG or DXF drawing
​
Bring existing vector artwork into a job for toolpathing.

1. Use File > Import and select the SVG or DXF file from disk.
2. Scale the imported vectors to the correct size using the Transform panel and confirm units.
3. Check for open vectors with the vector validation tool and join any gaps.
4. Assign an appropriate toolpath to the closed shapes.
​
**Gotcha:** Imported SVGs often arrive at 96 DPI, so dimensions can be off by a large factor until you rescale to actual size.

### Recipe 5: Pocket a recessed area inside a shape

Clear a shallow recess with an inside offset toolpath.

1. Draw the pocket boundary as a closed vector and select it.
2. Open the Pocket toolpath, choose a flat end mill smaller than the pocket width, and set the depth.
3. Set the stepover to roughly 40 to 50 percent of the bit diameter.
4. Preview to confirm the bit clears the corners and leaves the intended wall finish.

**Gotcha:** A bit larger than the pocket's smallest radius leaves uncut corners, so check the preview corners before cutting.

### Recipe 6: Set up a two-sided job with alignment holes

Machine both faces of a part using registration pins.

1. In Job Setup, enable the two-sided option and define the flip axis and alignment method.
2. Draw matching alignment holes on both the top and bottom views.
3. Create the toolpaths for the top face, then switch to the back view and add the bottom toolpaths.
4. Export the G-code, drilling the alignment holes first so the blank can be flipped precisely.

**Gotcha:** The flip axis and the alignment hole positions must match the physical jig exactly, or the two faces will be offset.

## FAQ

### How do I change the default units between inches and millimeters?

Open the Job Setup dialog and switch the unit selector at the top. Existing vectors keep their values but the display and new entries use the chosen unit, so recheck dimensions after switching.

### Can Carbide Create open files from other CAD programs?

It imports SVG and DXF files, which covers most 2D vector exports. Native 3D formats such as STEP or STL are not supported, so flatten 3D models to 2D profiles before importing.

### Why is my toolpath missing from the preview?

A toolpath with an unresolved vector warning, an invalid tool, or a depth beyond the stock will not compute. Fix the red markers in the Toolpath panel and click recompute.

### How do I save a toolpath setup to reuse later?

Save the job as a .c2d file, which keeps vectors, tools, and toolpaths together. Reopen that file, swap the geometry, and recompute to reuse the tool settings.

## Notes

Carbide Create and Carbide 3D are trademarks of their respective owner. This page is an unofficial reference for Windows users and is not affiliated with or endorsed by the vendor. Feature names and dialog labels reflect the current desktop release.

<!-- m:62503a1009 -->

