# QR-Weiterleitung

Der QR-Code zeigt immer auf dieselbe Adresse:

```
https://BENUTZERNAME.github.io/qr/
```

Diese Seite leitet sofort auf das eigentliche Ziel weiter. Das Ziel kannst du jederzeit ändern – der gedruckte QR-Code bleibt gleich.

## Ziel ändern

1. Auf github.com dieses Repository öffnen und `index.html` anklicken.
2. Oben rechts auf das Stift-Symbol (**Edit this file**) klicken.
3. In dieser Zeile nur die Adresse nach `url=` ersetzen:
   ```html
   <meta http-equiv="refresh" content="0; url=https://www.example.com/">
   ```
4. **Commit changes** klicken.

Nach etwa 1–10 Minuten ist das neue Ziel aktiv (GitHub braucht kurz zum Veröffentlichen, Handys halten die Seite bis zu 10 Minuten im Zwischenspeicher).

Enthält die neue Adresse ein `&`, schreibe es als `&amp;`.
Beispiel: `https://example.com/?a=1&amp;b=2`

## Weitere QR-Codes hinzufügen

Für jeden weiteren Code einen Ordner mit einer Kopie von `index.html` anlegen:

| Datei im Repository   | Adresse für den QR-Code                    |
|-----------------------|--------------------------------------------|
| `index.html`          | `https://BENUTZERNAME.github.io/qr/`       |
| `messe/index.html`    | `https://BENUTZERNAME.github.io/qr/messe/` |

Auf github.com: **Add file → Create new file**, als Namen `messe/index.html` eingeben und den Inhalt von `index.html` hineinkopieren.

Im QR-Code die Adresse **mit** Schrägstrich am Ende verwenden.

## Damit der QR-Code jahrelang funktioniert

- **GitHub-Benutzernamen nie ändern** und das Repository **nie umbenennen, löschen oder auf privat stellen**. Die Adresse im QR-Code hängt an beiden – nach einer Umbenennung ist sie tot, GitHub leitet `github.io`-Adressen nicht um.
- Das Repository muss öffentlich bleiben (GitHub Pages ist im kostenlosen Konto nur für öffentliche Repositories verfügbar). Es steht nichts Geheimes darin – nur die Zieladresse.
- Den GitHub-Zugang (Passwort, Zwei-Faktor-Wiederherstellungscodes) sicher aufbewahren. Wer das Konto verliert, kann das Ziel nicht mehr ändern.
- Nach jeder Änderung einmal mit dem Handy scannen und prüfen.
