# Diktat – Android-Updates

Öffentliche Versionsdatei und APK-Releases für Diktat. Das **Quell-Repo ist privat**; diese Dateien sind absichtlich ohne Anmeldung erreichbar. Es liegt **kein GitHub-Token** in der App.

- Versionsdatei: https://raw.githubusercontent.com/Yasin611/talka-updates/main/version.json
- APK: jeweils das GitHub-Release, auf das `apkUrl` in der Versionsdatei zeigt.

Google Drive ist für die APK ungeeignet: bei größeren Dateien erscheint oft eine HTML-Zwischenseite („Download bestätigen“), die der DownloadManager nicht als APK erkennt.

## Neue Version veröffentlichen

Gleicher Debug-Keystore wie bisher, sonst erlaubt Android die Aktualisierung nicht.

1. Im privaten Repo `Yasin611/diktat` `versionCode` und `versionName` in `app/build.gradle.kts` erhöhen und bauen:
   `./gradlew :app:assembleDebug`
2. `version.json` in diesem Repo aktualisieren (neuer `versionCode`, `versionName`, `apkUrl`, `notes`) und nach `main` pushen. Die Manifest-URL in der App bleibt gleich.
3. APK als Release hochladen. Tag und Dateiname müssen zu `apkUrl` passen:

```
gh release create v1.0.3-mvp app/build/outputs/apk/debug/app-debug.apk \
  --repo Yasin611/talka-updates \
  --title "Diktat 1.0.3-mvp" \
  --notes "Kurz die Änderungen."
```

In der App: Startbildschirm → **Nach Updates suchen** → **Herunterladen und installieren** → Systemdialog bestätigen. Einmalig „Apps aus unbekannten Quellen“ für Diktat zulassen.
