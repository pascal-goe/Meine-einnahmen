# Einnahmen – private PWA

## Inhalt
Installierbare PWA mit Offline-Grundfunktionen, lokaler Speicherung, Monats-/Jahresauswertung, Vorlagen, Excel-/JSON-Import und -Export sowie optionaler Google-Drive-Sicherung.

## Vor dem Upload
1. `app.js`, `index.html`, `styles.css`, `sw.js`, `manifest.webmanifest` und `icon.svg` in das GitHub-Repository hochladen.
2. Keine Excel-Datei, JSON-Sicherung, Zugangsdaten oder Einnahmen-Dateien hochladen.
3. In Google Cloud unter **APIs & Dienste → Anmeldedaten → OAuth 2.0-Webclient** bei „Autorisierte JavaScript-Quellen“ genau diese Origin eintragen:
   `https://pascal-goe.github.io`
   Nicht den Unterpfad `/Meine-einnahmen/` eintragen.
4. Die OAuth-Web-Client-ID in der App unter Einstellungen → Google Drive eintragen. Sie ist eine öffentliche Client-ID, kein Client-Secret.
5. Die Drive API muss aktiviert sein. OAuth-Zustimmungsbildschirm muss den privaten Google-Testnutzer enthalten, solange die App im Testmodus ist.

## GitHub Pages
Repository → Settings → Pages → Deploy from a branch → `main` / `/(root)`. Danach:
`https://pascal-goe.github.io/Meine-einnahmen/`

## Excel-Import
Import wird im Browser verarbeitet. Für die hochgeladene Arbeitsmappe werden die Monatswerte aus den Jahresblättern 2023–2026 eingelesen. Weil die Tabellen nur Monatsbeträge enthalten, werden sie beim Import jeweils auf den ersten Tag des Monats datiert. Wenn ein Monatsbetrag in mehreren Zellen vorkommt, werden daraus mehrere Einträge. Bitte nach dem Import die Summen mit der Originaldatei vergleichen.

## Google Drive
Die App verwendet `drive.file`. Sicherungen werden als `Einnahmen-private-sicherung.json` in deinem Drive angelegt. Jeder Klick auf „Jetzt sichern“ legt derzeit eine neue Datei an; ältere Sicherungen können manuell in Drive entfernt werden. Ein Zugriff auf beliebige andere Drive-Dateien ist nicht vorgesehen.

## Datenschutz & technische Hinweise
- Einnahmen, Vorlagen und Einstellungen liegen in `localStorage` dieses Browsers.
- Das Löschen des Browser-Speichers oder ein Gerätewechsel ohne Sicherung kann lokale Daten entfernen.
- Offline funktionieren Kernansicht und Dateneingabe; Excel-Bibliothek und Google-Anmeldung benötigen beim ersten Laden eine Internetverbindung. Die Excel-Bibliothek wird von jsDelivr geladen und ist im Service Worker nicht als lokale Datei gebündelt.
- Google OAuth erfordert eine gültige Client-ID und korrekt konfigurierte OAuth-Einstellungen.
- Dies ist eine clientseitige private App, keine Ende-zu-Ende-verschlüsselte Cloud-Anwendung. Das Google-Drive-Backup liegt als JSON-Datei in deinem Drive.
