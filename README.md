# DeepRead 1.6

Persönliche Web-App zu „Emotionale Beweglichkeit“. Die App läuft als statische Website ohne ChatGPT-Anmeldung, API-Schlüssel, Serverlogik oder externe Schriftarten.

## Privat verwenden

Die App enthält keine Zugangskontrolle. Jeder mit Zugriff auf das Deployment kann auch die einzelnen PDFs und Grafiken abrufen. Ein privates GitHub-Repository und noindex schützen die Website nicht vor Zugriff. Für die persönliche Nutzung vor dem Hochladen der Materialien auch die Produktionsdomain absichern. Bei Vercel schützt Standard Protection die Produktionsdomain nicht. Prüfe, ob All Deployments in deinem Tarif verfügbar ist. Teste anschließend in einem privaten Browserfenster die Startseite und /plan1.pdf.

## Lokal starten

Wechsle ins Verzeichnis mit dieser README und starte den lokalen Webserver mit Python 3.

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

Öffne http://127.0.0.1:8080/ im Browser. Die Folienansicht lädt PDFs per fetch und benötigt HTTP oder HTTPS.

## GitHub und Vercel

1. Entpacke die ZIP-Datei und übertrage ihren Inhalt in ein privates GitHub-Repository. vercel.json und public/ liegen direkt im Stammverzeichnis.
2. Importiere das Repository unter https://vercel.com/new und wähle Other. Das Root Directory bleibt das Stammverzeichnis. Lass den Build Command leer. Das Ausgabeverzeichnis public ist bereits konfiguriert.
3. Prüfe den Zugriffsschutz vor der Veröffentlichung. Falls du zuerst ein leeres Projekt einrichten willst, veröffentliche zunächst nur eine Platzhalterseite und ergänze die Materialien nach dem Einrichten des Schutzes.
4. Öffne die neue URL auf dem Handy und füge sie zum Startbildschirm hinzu.

## Aufbau und Daten

- public/index.html enthält das HTML-Grundgerüst und die Schriftlizenzen.
- public/styles.css enthält Layout und eingebettete Schriftarten.
- public/app.js enthält die Lerninhalte, Navigation, Übungen und den Kompass.
- Die zehn Lehrpläne, zehn Infografiken und die PDF mit den Kernideen liegen ebenfalls in public/. Beim Austausch eines Lehrplans müssen auch die Bytepositionen der Folien in mediaData aktualisiert werden.
- Lesestand, Lesezeichen und Bewertungen sind an Browser und Domain gebunden. Nutze „Sicherung“ in der bisherigen App zum Export und importiere die JSON-Datei auf der neuen Domain. Eingaben aus dem Kompass und den Übungen bleiben temporär.
- Die bisherige private Website wird durch diesen Export nicht geändert.

[Vercel Build-Konfiguration](https://vercel.com/docs/builds/configure-a-build) · [Zugriffsschutz](https://vercel.com/docs/deployment-protection)
# deep-reed
# deep-reed
