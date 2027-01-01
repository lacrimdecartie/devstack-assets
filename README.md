# devstack-assets

Icons für die Container auf Unraid. Das Repo ist öffentlich, damit Unraid die Bilder ohne Anmeldung laden kann.

![Übersicht der App-Icons](preview.png)

## Verwendung

Im Unraid-Template steht die Adresse der Datei auf `main`:

```xml
<Icon>https://raw.githubusercontent.com/lacrimdecartie/devstack-assets/main/grimoire.png</Icon>
```

Dateien deshalb nicht umbenennen oder löschen, solange ein Template sie verwendet.

## Dateien

Reihenfolge wie in der Übersicht, zeilenweise von links nach rechts.

| App        | prod             | test                  |
| ---------- | ---------------- | --------------------- |
| pdfwerk    | `pdfwerk.png`    | `pdfwerk-test.png`    |
| vulnguard  | `vulnguard.png`  | `vulnguard-test.png`  |
| bambuddy   | `bambuddy.png`   | –                     |
| unraid     | `unraid.png`     | –                     |
| code       | `code.png`       | –                     |
| druckwerk  | `druckwerk.png`  | `druckwerk-test.png`  |
| grimoire   | `grimoire.png`   | `grimoire-test.png`   |
| start      | `start.png`      | `start-test.png`      |
| link       | `link.png`       | –                     |

Nicht in der Übersicht: `icon-prod.png` und `icon-test.png`, die allgemeinen Icons ohne App-Bezug (256 × 256).

## Neues Icon

- PNG, 512 × 512, abgerundete Ecken, ausserhalb transparent
- Die test-Variante trägt unten das gelbe Schild «TEST» und heisst `<app>-test.png`.
- Danach `preview.png` und die Tabelle oben ergänzen.
