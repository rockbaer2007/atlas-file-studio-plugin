# ATLAS File Studio

Plugin ID: `atlas.plugin.file-studio`

<img src="icon.svg" alt="ATLAS File Studio icon" width="96" height="96">

Version: `0.1.52`

ATLAS File Studio prepares a scoped Home Assistant file editor:

- file tree
- editor surface
- image preview for PNG, JPG/JPEG, SVG, GIF, WebP, BMP and ICO\n- ZIP content preview without extraction
- image preview for PNG, JPG/JPEG, SVG, GIF, WebP, BMP and ICO
- open SVG, PNG, JPG/JPEG and WebP images directly in the external ATLAS Icon Studio
- ZIP content preview without extraction
- syntax highlighting
- YAML validation
- upload and download
- direct deep links to files, including export folders below `/config`
- `/config` as default root
- `/addons` only after Administration approval
- no free root access by default

In the image preview, use **Open with Icon Studio** to send supported files to the separately installed Icon Studio plugin. Raster files open there as previews; simple SVG path files are imported into its monochrome icon set. Both plugins must run on the same ATLAS server. The handoff uses a short-lived key in this browser and the approved File Studio file endpoint; the file itself is not copied or uploaded.

## Shared ATLAS layout / Gemeinsamer Aufbau / Interface commune

DE: Volle Arbeitsbreite, gemeinsame Kopfzeile mit Designwahl und Plugin Hub sowie DE/EN/FR rechts. Vorhandene Einstellungen bleiben erhalten.

EN: Full-width workspace, shared header with theme selection, Plugin Hub and DE/EN/FR on the right. Existing settings are preserved.

FR : Espace de travail pleine largeur, en-tête commun avec choix du thème, Plugin Hub et DE/EN/FR à droite. Les réglages existants sont conservés.

## Dateibaum-Fußbereich ab 0.1.54

Der Freigabehinweis bleibt innerhalb der Dateibaum-Spalte am unteren Rand. Kopf, Favoriten und Status behalten ihren Platz; nur der Baum scrollt im verbleibenden Bereich. Lange Freigabepfade brechen um. Einstellungen, Baumzustand und Dateien werden nicht verändert. Auf `.193` wurde geprüft, dass der Hinweis innerhalb des Rahmens bleibt.

## File-tree footer from 0.1.54

The access-scope notice stays inside the file-tree column at the bottom. Header, favorites and status keep their space; only the tree scrolls in the remaining area. Long scope paths wrap. Settings, tree state and files are unchanged. The notice was verified to remain inside its panel on `.193`.

## Pied de l’arborescence à partir de 0.1.54

L’indication des chemins autorisés reste en bas, à l’intérieur de la colonne d’arborescence. En-tête, favoris et état conservent leur place ; seul l’arbre défile dans l’espace restant. Les longs chemins passent à la ligne. Réglages, état de l’arbre et fichiers restent inchangés. Le maintien du message dans son cadre a été vérifié sur `.193`.
