# MMIND Fernwartung (Android)

Angepasster Build von [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.5 für den Fernwartungsdienst
der MMIND GmbH, Schaan (Liechtenstein). Download für Kunden: https://support.mmind.ai

## Änderungen gegenüber RustDesk 1.5.5

Basis: `rustdesk/rustdesk` Tag `1.5.5` (Commit `c8fcee5`), `rustdesk/hbb_common` Commit `4aa4ed2`
(als Unterordner eingebettet statt Submodul). Der erste Commit dieses Repos ist der unveränderte Stand,
alle Änderungen stehen im zweiten Commit:

- `libs/hbb_common/src/config.rs`: Standard-Server `support.mmind.ai` und dessen öffentlicher Schlüssel.
- `flutter/android/app/build.gradle`: App-Kennung `ai.mmind.fernwartung` (läuft neben einer RustDesk-App).
- `AndroidManifest.xml`, `strings.xml`: App-Name «MMIND Fernwartung».
- `flutter/lib/common.dart`: kein Update-Hinweis auf die Hersteller-App.
- `.github/workflows`: nur `bridge.yml` (unverändert) und `mmind-android.yml` (Android-Teil aus
  `flutter-build.yml`, arm64 und armv7, mit unserem Signaturschlüssel).

## Lizenz

RustDesk steht unter der GNU Affero General Public License v3 (siehe `LICENCE`). Diese Fassung ebenfalls.
Der vollständige Quellcode jeder ausgelieferten App ist dieses Repository zum jeweiligen Commit.
«RustDesk» ist ein Name des RustDesk-Projekts; MMIND ist nicht mit dem Projekt verbunden.

## Build

`gh workflow run mmind-android -R mmind-zeno/mmind-fernwartung-android`
