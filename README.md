<h1 align="center">On1 Effects 2026 - Non-Destructive Photo Effects Editor for Windows 10/11</h1>

<p align="center"><i>On1 Effects 2026 is a layered photo effects editor built around stackable filters, AI-assisted masking, and reusable preset libraries. It is aimed at portrait and landscape photographers who want to shape a raw or JPEG image without committing edits to the original file. The program runs as a standalone editor or as a plugin host companion on a Windows desktop.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="On1 Effects 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://martinsnatalie.github.io/on1-effects-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About On1 Effects 2026

On1 Effects 2026 is a non-destructive photo effects editor from On1, a software company known for its photo editing suite. Unlike a single-purpose filter app that bakes changes into an exported copy, it keeps every adjustment on a live layer stack so the source image is never altered. That layer-first model is the main thing that sets it apart from simpler one-click filter tools.

The program was built for photographers who work with raw files and camera JPEGs on Windows and want to apply a look, then refine it selectively. It reads common raw formats alongside TIFF, PSD, and JPEG, and it can sit next to Lightroom or Photoshop as a round-trip plugin, or run entirely on its own. On a typical machine it lives alongside a catalog or folder-based workflow rather than replacing it, so the original files stay where they are and effects are applied on top.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU | 2 GB VRAM, OpenGL 3.3 | 4 GB VRAM or more, current drivers |
| Storage | 4 GB free for install | SSD with 20 GB free for scratch and previews |
| Host app | Standalone only | Photoshop or Lightroom plugin for round-trip editing |

## What It Does

* Stacks multiple effects as reorderable layers that can each be toggled, blended, and masked independently.
* Detects subjects and skies automatically to build editable masks for selective adjustments.
* Applies brush-driven local edits that paint adjustments onto specific areas of the frame.
* Saves any combination of layers as a reusable preset and organizes presets into named libraries.
* Reads raw, TIFF, PSD, and JPEG files and keeps the edit history non-destructive until export.
* Exports finished images to JPEG, TIFF, PNG, and PSD with layer data preserved where the format allows.
* Runs as a plugin inside Photoshop and Lightroom for round-trip edits on an open document.

## Why It's Useful

When you shoot a portrait and want to soften skin in one area while leaving eyes and hair sharp, a global filter slider is the wrong tool. On1 Effects 2026 lets you paint that adjustment only where you want it, then go back and change the strength later because nothing was baked in. That matters most when a client asks for a revision a week after you delivered a proof.

Landscape work brings the opposite problem: a sky that needs more contrast than the foreground, or a foreground that needs warming without turning the clouds orange. AI masking makes the sky selection a couple of clicks instead of a manual lasso, and the layer stack lets you balance each part separately. If you have ever exported three versions of the same file just to compare a look, keeping the edits live saves that loop.

The preset library matters for anyone who edits in volume. A wedding photographer who has dialed in a consistent color treatment can save it once and apply it across an entire shoot, then tweak the individual frames on top. Because presets are stored as layer configurations rather than flattened looks, the starting point stays adjustable instead of locking you into a single fixed result.

## Getting Started

1. Run the On1 Effects 2026 installer, accept the license, and let it finish, then launch the program from the Start menu.
2. Open Settings > Preferences and set the Scratch Disk folder to a location on your fastest drive so previews render quickly.
3. Open a test photo with File > Open, or drag a raw file onto the canvas to confirm the program can read your camera format.
4. Add one effect from the Filters panel on the right, then click the mask icon on that layer and let the AI subject detection run.
5. Adjust the effect strength slider, then use File > Export to save a JPEG copy and confirm the original file is untouched.

## Common Tasks

**Soften skin on a portrait without blurring the eyes.** Add a Skin Retouching filter, click the layer mask, and choose AI Subject to start, then paint the mask away from the eyes and mouth with the brush tool. Lower the layer opacity to taste and compare against the original with the before and after toggle.

**Replace a dull sky with a brighter one.** Apply a Sky filter, open its mask, and run AI Sky detection so only the sky is selected. Adjust exposure and color inside the mask, then feather the mask edge if the horizon line looks harsh.

**Save a look for an entire shoot.** Build the layer stack you want on one image, then click the preset menu and choose Save Preset to store it in a named library. On the next photo, open the Presets panel, select the library, and click the preset to apply the same stack.

**Send an edit back to Photoshop.** With a document open in Photoshop, choose File > Automate > On1 Effects to launch the plugin, make your layer edits, and click Apply. The result returns to Photoshop as a new layer so the original stays intact.

## FAQ

### Can I use On1 Effects 2026 without Lightroom or Photoshop installed?
Yes. The standalone editor opens and exports files on its own, and the plugin options are only needed if you want round-trip editing from a host application.

### Does the program change my original raw files?
No. Edits stay on the layer stack and are written to a sidecar or the program's own catalog entry, and the source file is only read, never overwritten.

### Can I mix effects from different presets on one photo?
Yes. Applying a preset loads its layers into the stack, and you can add more effects, reorder them, or mask individual layers on top of what the preset already did.

### What happens to my presets if I reinstall the program?
Presets are stored in a user folder that survives a normal uninstall, and you can also export a library to a file and reimport it on another machine.

## Notes

On1 Effects is a trademark of On1, Inc. Windows is a trademark of Microsoft Corporation. This page is an independent description and is not published by or affiliated with On1, Inc.