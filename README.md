<h1 align="center">Adobe Substance 3D Designer 2026 - Procedural Material Authoring for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-06b6d4?style=flat" alt="Release 2026"></p>

<p align="center"><i>Adobe Substance 3D Designer 2026 - procedural texturing, node graphs, PBR maps, material authoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Adobe Substance 3D Designer 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Run the Setup</h2>

<p align="center">
  <a href="https://lukmandogan.github.io/adobe-substance-3d-designer-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a graph-wide search panel (Ctrl+Shift+F) that indexes every node, parameter and comment across open packages.
* Improved graph cooking speed by up to 40% on large node networks through incremental dependency caching.
* Fixed an export failure where 16-bit TIFF maps could lose their alpha channel when the output resolution exceeded 8192 px.
* Updated the USD exporter to respect per-output color space overrides set in the Output nodes.
* Removed the legacy "Default sRGB" fallback in MDL export dialogs in favor of the color space defined in the package settings.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3.1 | 2025-11-18 | Graph-wide search, incremental cooking, TIFF alpha fix |
| 2026.3.0 | 2025-10-22 | Node graph search, USD export update, MDL defaults |
| 2026.2.4 | 2025-09-09 | Atlas scatter fixes, faster bitmap import |
| 2026.2.2 | 2025-07-28 | New parametric pattern nodes, package compression |
| 2026.1.5 | 2025-06-12 | First 2026 maintenance build, stability fixes |

## Core features

* Build materials as node graphs with procedural generators, blend operators and pattern nodes.
* Export PBR texture sets as PNG, TGA, TIFF, EXR or JPEG directly from Output nodes.
* Author parametric patterns and tiling generators that stay editable after export.
* Publish materials as SBSAR packages for reuse in other Substance applications.
* Preview graphs on 2D and 3D viewports with real-time parameter tweaking.
* Share and version graphs through packaged .sbs files and library collections.
* Connect to MDL and USD pipelines with dedicated export paths.
* Batch-export texture sets across multiple output resolutions in a single run.

## Migration from previous versions
​
Existing .sbs and .sbsar packages from the 2025 line open in 2026 with automatic graph conversion, but packages that relied on the deprecated sRGB fallback in MDL export will now inherit the color space from package settings, so check any MDL outputs before republishing. Custom workspaces saved under 2025 are not imported automatically and must be recreated or copied from the backup folder.

Before removing the 2025 release, copy your workspace and preferences from `%APPDATA%\Adobe\Adobe Substance 3D Designer\2025`, then install 2026 into a separate folder, launch it, and point the library paths at your existing `.sbs` collections. After you confirm graphs and exports behave correctly, uninstall 2025; keep the 2025 config backup until you no longer need to compare outputs.

## FAQ

### Can I open packages authored in Substance 3D Designer 2025?
Yes. The 2026 release reads .sbs and .sbsar files from the 2025 line and converts graphs on first save; older packages remain untouched on disk until you re-save them.

### Which texture formats does the Output node write in 2026?
PNG, TGA, TIFF (8 and 16 bit), EXR and JPEG, with per-output color space and resolution settings. The USD export path writes textures alongside the scene description.

### How do I move my custom nodes between machines?
Copy the custom nodes folder from `%APPDATA%\Adobe\Adobe Substance 3D Designer\2026\nodes` to the same path on the target machine, then restart Designer so the node library reindexes.

### Does a 2026 package still publish as an SBSAR for other Substance tools?
Yes. Publish to SBSAR from the Package menu as before; parameters, exposed output nodes and color space settings carry through to the published package.
​
## Notes
​
Adobe and Substance 3D Designer are trademarks of Adobe Inc. Windows is a trademark of Microsoft Corporation. This page covers the Windows desktop release of Adobe Substance 3D Designer 2026; other platforms and Adobe's cloud services are outside its scope.

<!-- m:2227d03583 -->
