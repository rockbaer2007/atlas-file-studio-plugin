# ATLAS File Studio Plugin

**Sprachen:** [Deutsch](README.de.md) · [English](README.md) · [Français](README.fr.md)

ATLAS File Studio ist ein unabhängiges ATLAS-Plugin für die Dateiverwaltung in freigegebenen Home-Assistant-Pfaden.

Die Toolbar verwendet lokale SVG-Symbole. Binärdateien im Installationspaket werden Base64-kodiert, damit sie bei der Installation unverändert bleiben.

Die Oberfläche bietet DE/EN/FR. Französisch umfasst derzeit Kopfzeile, zentrale Werkzeugleisten-Steuerelemente und Upload-Hinweise; Dialoge und Meldungen der Dateiabläufe sind noch nicht vollständig lokalisiert.

In der Bildvorschau lassen sich SVG-, PNG-, JPG/JPEG- und WebP-Dateien an das separat installierte ATLAS Icon Studio übergeben. Die Datei öffnet sich in einem neuen Tab. Die Übergabe nutzt einen kurzlebigen Schlüssel im lokalen Browser und den bereits freigegebenen File-Studio-Dateizugriff; die Datei wird nicht hochgeladen oder dupliziert.

## Version und Veröffentlichungsprüfung

**0.1.52** korrigiert die Abweichung zwischen Katalog, Manifest und Paket.
Oberfläche und Datenformate bleiben unverändert. Das Manifest ist die Quelle
der Metadaten; der Paketbau synchronisiert auch den Katalog. Dessen Revision
steigt nur bei geänderten Plugin-Metadaten.

```sh
node scripts/build-plugin-package.mjs
node scripts/build-plugin-package.mjs --check
node --test scripts/build-plugin-package.test.mjs
```

Die lesende Prüfung erkennt veraltete Artefakte; CI prüft vor dem Paketbau.
Vor Updates weiterhin Einstellungen, Dateien, Projekte und Plugin-Daten sichern.

## Freigabeanzeige

File Studio zeigt aktive Dateifreigaben in einem kompakten Hinweisfeld mit normaler, etwas kleinerer Schrift. Jeder freigegebene Pfad ist farblich gekennzeichnet. So lassen sich beispielsweise `/config/www`, `/addons` und `/parent-of-config` schneller unterscheiden.

Weitere Informationen und Installation: [englische README](README.md).

## Gemeinsamer Plugin-Aufbau

Terminal 0.1.11, File Studio 0.1.53, Icon-Bibliothek 0.1.10 und Icon Studio 0.1.18 verwenden denselben kompakten Seitenrahmen: volle Arbeitsbreite, Designwahl Auto/Hell/Dunkel, Plugin Hub und DE/EN/FR rechts. Vorhandene Einstellungen bleiben erhalten. File Studio erlaubt das getrennte Ausblenden von Dateibaum und Dateiliste; eine ausdrücklich gespeicherte Breitenbegrenzung bleibt gültig.

Die Icon-Bibliothek startet mit „Alle verfügbaren HA-Iconsets“ und sucht über MDI, gespeicherte Sammlungen, unterstützte statische Dateien im freigegebenen `/config/www/` sowie erreichbare HA-Adapter mit Namensliste. Iconset, Suche und Quelle stehen auf großen Bildschirmen nebeneinander. Nicht auflistbare oder aus diesem Fenster nicht erreichbare Sets können weiterhin nicht automatisch durchsucht werden. Ein Klick kopiert den vollständigen Icon-Code. Für lokale HTTP-Seiten gibt es einen Kopier-Fallback; blockiert der Browser auch diesen, erscheint der markierte Code zum manuellen Kopieren.

## Dateibaum-Fußbereich ab 0.1.54

Der Freigabehinweis bleibt innerhalb der Dateibaum-Spalte am unteren Rand. Kopf, Favoriten und Status behalten ihren Platz; nur der Baum scrollt im verbleibenden Bereich. Lange Freigabepfade brechen um. Einstellungen, Baumzustand und Dateien werden nicht verändert. Auf `.193` wurde geprüft, dass der Hinweis innerhalb des Rahmens bleibt.

## Nutzerrückmeldung zum Produktivbetrieb vom 29.11.2026

Der Nutzer meldet nach Installation des Updates einen bisher erfolgreichen Praxistest auf seinem Produktivsystem: Soweit erkennbar ist alles in Ordnung. Diese Rückmeldung ergänzt die dokumentierten Funktionsprüfungen auf `.193`.
