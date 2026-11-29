# ATLAS File Studio Plugin

**Languages:** [Deutsch](README.de.md) · [English](README.md) · [Français](README.fr.md)

[![ATLAS Repository hinzufügen](assets/atlas-repository-button.svg)](https://rockbaer2007.github.io/atlas-file-studio-plugin/install.html)

ATLAS File Studio is the second independent ATLAS plugin line. It prepares a scoped Home Assistant file editor with file tree, editor surface, syntax highlighting, YAML validation, upload/download flows and direct deep links to files.

The language selector offers German, English and French. French currently covers the header, key toolbar controls and upload notices; file dialogs and workflow messages are not fully localized yet.

The image preview can hand SVG, PNG, JPG/JPEG and WebP files to the separately installed ATLAS Icon Studio. The transfer opens a new tab and uses a short-lived browser-local key with File Studio's already approved file endpoint; it does not upload or duplicate the file.

## Plugin

<img src="plugins/file-studio/icon.svg" alt="ATLAS File Studio icon" width="96" height="96">

<p>
  <strong>ATLAS File Studio</strong><br>
  Plugin ID: <code>atlas.plugin.file-studio</code><br>
  Version: <code>0.1.54</code>
</p>

## Install in ATLAS

Use the install page:

`https://rockbaer2007.github.io/atlas-file-studio-plugin/install.html`

Or add the repository JSON directly in ATLAS Administration:

`https://raw.githubusercontent.com/rockbaer2007/atlas-file-studio-plugin/main/repository.json`

## Security Model

- default root: `/config`
- add-on directory: `/addons`, only after Administration approval
- free root access: disabled by default
- package version: `0.1.52`
- toolbar symbols use local SVG files; binary plugin assets are Base64-encoded in install packages.

This repository is for ATLAS plugin testing and later File Studio development. It is not a Home Assistant add-on repository.

## Build and release checks

Version 0.1.52 corrects the catalog/package mismatch without changing File Studio
UI or data formats. The manifest is the metadata source; building synchronizes
the package, embedded manifest and catalog. The catalog revision advances only
when its plugin metadata changes. Existing user data is not migrated.

```sh
node scripts/build-plugin-package.mjs
node scripts/build-plugin-package.mjs --check
node --test scripts/build-plugin-package.test.mjs
```

The read-only check fails on stale files. CI runs it before generation so an
outdated committed catalog cannot be silently repaired during validation.

## Access indicator

File Studio shows active filesystem permissions in a compact, regular-weight notice. Each approved path has a distinct color, making paths such as `/config/www`, `/addons` and `/parent-of-config` easier to scan. See [the German README](README.de.md) or [the French README](README.fr.md).

## Shared plugin layout

Terminal 0.1.11, File Studio 0.1.53, Icon Library 0.1.10 and Icon Studio 0.1.18 share a compact full-width shell: Auto/Light/Dark theme controls, Plugin Hub and DE/EN/FR on the right. Existing settings are preserved. File Studio can hide its tree and file list independently; an explicitly saved width limit remains respected.

Icon Library defaults to “All available HA icon sets” and searches bundled MDI, saved collections, supported static files in approved `/config/www/` paths and reachable HA adapters offering an icon list. Icon set, search and source fields sit side by side on larger screens. Sets without a list or inaccessible from this window cannot be discovered automatically. Clicking copies the complete icon code. Local HTTP pages use a copy fallback; if the browser blocks both methods, the selected code is offered for manual copying.

## File-tree footer from 0.1.54

The access-scope notice stays inside the file-tree column at the bottom. Header, favorites and status keep their space; only the tree scrolls in the remaining area. Long scope paths wrap. Settings, tree state and files are unchanged. The notice was verified to remain inside its panel on `.193`.

## User report from production use, 29 November 2026

After installing the update, the user reports a successful practical test on their production system so far: everything appears to be working correctly. This report supplements the documented functional checks on `.193`.
