<h1 align="center">Corel Particleshop - Brush Plugin for Particle Effects on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1668b0?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Corel Particleshop - particle brush plugin, photo editing effects, hair and smoke brushes, layer painting on Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Corel Particleshop on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Download for Windows 10/11</h2>

<p align="center">
  <a href="https://noahrojas.github.io/corel-particleshop/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Light Trail particle category with 12 presets that paint onto the active layer in PaintShop Pro and Photoshop hosts.
* Fixed a crash when applying smoke brushes to 16-bit RGB documents larger than 8000 px on the long edge.
* Improved brush preview rendering speed by roughly 40 percent when switching between particle categories in the Brush Library panel.
* Removed the legacy 32-bit host bridge, so only 64-bit hosts are detected at startup.
* Updated the bundled brush pack to include 30 new hair and fur presets with adjustable strand density.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-10 | Light Trail category, faster brush previews, 30 new presets |
| 2026.1 | 2025-11-18 | 16-bit document fixes, strand density slider, panel layout cleanup |
| 2025.3 | 2025-08-05 | Smoke brush rework, host detection fixes, brush pack update |
| 2025.2 | 2025-05-21 | Layer mask support, PNG export fix, startup time reduction |
| 2025.1 | 2025-02-04 | New particle engine, preset search, Windows 11 taskbar fix |

## Core features
​
* Paint particle-based effects such as hair, smoke, fur, and light directly onto layers in supported host applications.
* Choose from categorized brush presets in the Brush Library panel and adjust particle count, size, and flow per brush.
* Apply effects non-destructively by painting to a separate layer or layer mask above the source image.
* Control strand direction and spread with on-canvas brush strokes and host pressure-tablet input.
* Export finished particle work to PNG, TIFF, and PSD through the host application's own save and export menus.
* Switch between particle categories without reloading the plugin or restarting the host editor.
* Use the bundled brush packs across PaintShop Pro, Photoshop, and other supported 64-bit hosts.
​
## Migration from previous versions

Version 2026.2 drops the 32-bit host bridge, so 32-bit editors are no longer detected and will not load the plugin. Custom brushes saved in the old `.psbrush` format are read and converted automatically on first launch, but the converted copies are written to the new brush library folder and the originals are left untouched. Settings moved from the per-user AppData folder to a versioned folder under `%APPDATA%\Corel\ParticleShop\2026`.

Before upgrading, open the Brush Library panel and export any custom presets you want to keep as a backup. After installing 2026.2, launch your host application once so the plugin can import the previous settings and convert old brush files, then confirm your presets appear in the Brush Library panel before removing the older version.

## FAQ

### Can I paint ParticleShop effects on a layer mask instead of the image layer?

Yes. Select the layer mask in the host's Layers panel before opening the plugin, and strokes are applied to the mask rather than the pixel layer.

### Which host applications detect the plugin after the 2026.2 update?

Only 64-bit hosts are detected, including PaintShop Pro, Photoshop, and other editors that support the plugin bridge. 32-bit editors will not see ParticleShop in their plugin menus.

### Do custom brushes carry over when I move to a new Windows PC?

Copy the contents of `%APPDATA%\Corel\ParticleShop\2026` to the same path on the new machine, then start the host application so the library refreshes.

### Why does a brush stroke look different from the preview thumbnail?

The thumbnail shows the brush at default particle count and size. Stroke output depends on the count, size, and flow values set in the Brush Settings panel and on the zoom level of the document.

## Notes

Corel and ParticleShop are trademarks of Corel Corporation. Host application names are used only to identify compatibility. Brush presets and bundled packs are provided under the Corel license terms included with the installer.

<!-- m:8b91262783 -->
