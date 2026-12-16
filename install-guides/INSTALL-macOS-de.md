# Jenila Mix auf macOS installieren

Jenila Mix ist kostenlos.

## 1. Herunterladen und kopieren

1. Öffne die **[neueste Version](https://github.com/jenila-app/jenila-mix/releases/latest)** und lade
   `jenila-mix-<version>-macos-arm64.dmg` herunter.
2. Öffne die heruntergeladene Datei.
3. Ziehe **Jenila Mix** in den Ordner **Programme** (Applications).
4. Wirf das Laufwerk „Jenila Mix“ in der Finder-Seitenleiste aus.

## 2. Öffnen

Öffne **Jenila Mix** im Ordner Programme. macOS prüft die App einmal und fragt,
ob du eine aus dem Internet geladene App öffnen möchtest: klicke auf **Öffnen**.

## Download prüfen (optional)

Jede Version führt die SHA-256-Prüfsumme des Disk-Images in `SHA256SUMS.txt` auf:

```sh
shasum -a 256 ~/Downloads/jenila-mix-*-macos-arm64.dmg
```

Der Wert muss mit dem veröffentlichten Wert übereinstimmen.

## Erste Schritte

- Jenila Mix fragt nach Zugriff auf die Musikordner, die du hinzufügst; es lädt niemals Dateien hoch.
- Beim ersten Start erscheint eine kurze Einführung. Du kannst sie unter **Einstellungen › Über** erneut starten.
- Die KI-Modelle werden beim ersten Start von selbst einmalig von Hugging Face geladen und vor der Nutzung geprüft. Stems sowie die neuronale Beat- und Tonartanalyse brauchen sie; bis dahin sind Stems nicht verfügbar und die Analyse ist einfacher. **Einstellungen › Analyse** zeigt den Fortschritt und die Lizenz jedes Modells.

## Aktualisieren

Lade die neue Version herunter und ersetze die App im Ordner Programme. Deine
Bibliothek, Einstellungen und Analysen bleiben erhalten.

## Deinstallieren

Bewege Jenila Mix aus Programme in den Papierkorb. Die App-Daten liegen in
`~/Library/Containers/com.jenila.mix`; lösche diesen Ordner, um sie ebenfalls zu entfernen.
