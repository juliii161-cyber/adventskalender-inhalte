# adventskalender-inhalte

Die Inhalte fuer Kathis Adventskalender-App. Dieses Repo wird ueber
GitHub Pages ausgeliefert; die App laedt `content.json` bei jedem Start neu.

## Wie es benutzt wird

Aenderungen an `content.json` sind nach dem Push sofort in der App sichtbar,
sobald sie neu gestartet oder aus dem Hintergrund geholt wird. Die App muss
dafuer **nicht** neu installiert werden.

Hat das Handy kein Netz, zeigt die App den letzten gespeicherten Stand.

## Aufbau von content.json

```json
{
  "version": 1,
  "aktualisiert": "2026-11-25",
  "tuerchen": [
    { "tag": 1, "titel": "...", "art": "versteckt", "hinweis": "..." }
  ]
}
```

### Felder pro Tag

| Feld | Pflicht | Bedeutung |
|------|---------|-----------|
| `tag` | ja | 1 bis 24 |
| `titel` | nein | Ueberschrift des Tuerchens |
| `text` | nein | der eigentliche Text |
| `art` | nein | `digital`, `versteckt` oder `mitbringen` (Vorgabe: `digital`) |
| `bild_url` | nein | vollstaendige URL zu einem Bild in `bilder/` |
| `audio_url` | nein | vollstaendige URL zu einer Tondatei in `audio/` |
| `link` | nein | z. B. eine Playlist |
| `hinweis` | nein | wo das Geschenk versteckt liegt (zu `art: versteckt`) |
| `datum_uebergabe` | nein | "Bekommst du am ..." (zu `art: mitbringen`) |

Alles ausser `tag` ist optional. Fehlt ein Feld, laesst die App es einfach
weg. Ist ein Tuerchen noch ganz leer, zeigt sie einen freundlichen
Platzhalter.

### Die drei Arten

- **`digital`** - der Inhalt steckt in der App: Text, Bild, Ton, Link
- **`versteckt`** - das Geschenk liegt bei Kathi versteckt, `hinweis` sagt wo
- **`mitbringen`** - Julian bringt es mit, `datum_uebergabe` sagt wann

## Bilder und Ton

Dateien in `bilder/` bzw. `audio/` legen und die vollstaendige
Pages-URL in `bild_url` / `audio_url` eintragen, zum Beispiel:

```
https://<benutzername>.github.io/adventskalender-inhalte/bilder/tag09.jpg
```

Die App legt geladene Medien lokal ab, damit sie auch ohne Netz wieder
erscheinen.

## Achtung

Dieses Repo ist **oeffentlich** - das ist fuer GitHub Pages noetig. Es
sollte also nichts drin stehen, was nicht in fremde Haende darf. Die
Inhalte sind ohne die App zwar kaum zu finden, aber auch nicht geschuetzt.
