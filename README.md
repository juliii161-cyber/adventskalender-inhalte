# adventskalender-inhalte

Die Inhalte fuer Kathis Adventskalender-App. Dieses Repo wird ueber
GitHub Pages ausgeliefert; die App laedt `content.json` bei jedem Start neu.

## Am einfachsten: die Tuerchen-Werkstatt

<https://claude.ai/artifact/LPPcpgF112qsawmimtfXCJ>

Dort stehen alle 24 Tuerchen als Kalender, mit Vorschau, wie es bei Kathi
aussieht. Ausfuellen, oben **JSON kopieren**, hier in `content.json`
einsetzen, **Commit changes**. Kein JSON von Hand.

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
| `erinnerung` | nein | der persoenliche Text, steht **ganz oben** |
| `lied_link` | nein | Spotify-Link zum Lied des Tages |
| `lied_warum` | nein | warum dieses Lied |
| `lied_titel` | nein | nur falls gewuenscht, steht sonst in Spotify |
| `lied_interpret` | nein | dito |
| `noch_etwas` | nein | Hinweis auf ein zweites Geschenk an dem Tag |
| `mitfinanziert_von` | nein | wer mitbezahlt hat |
| `titel_sofort` | nein | `true`: Ueberschrift schon am Tag selbst |

Alles ausser `tag` ist optional. Fehlt ein Feld, laesst die App es einfach
weg. Ist ein Tuerchen noch ganz leer, zeigt sie einen freundlichen
Platzhalter.

### Die Reihenfolge im Tuerchen

Kathi tippt das Tuerchen an und bekommt es in **drei Schritten**:

**Schritt 1 - das Persoenliche**

1. **Das Lied** - `lied_link` und `lied_warum`. Der Knopf "Anhoeren"
   oeffnet Kathis Spotify-App. Steht zuerst, damit sie Play druecken und
   dann lesen kann, waehrend die Musik laeuft.
2. **`erinnerung`** - eine Erinnerung, oder etwas, das du an ihr magst.
   Ueberschrift in der App: "FUER DICH"

Darunter ein Knopf: **"Und jetzt dein Geschenk"**

**Schritt 2 - die Animation.** Rubbeln, aufreissen, Schleife ziehen. Das
Lied laeuft dabei weiter.

**Schritt 3 - das Geschenk**

3. Titel, Text, Bild, Hinweis, Datum, `noch_etwas`
4. **`mitfinanziert_von`** - mit einem Kreis pro Person

Beim Nachlesen steht alles auf einer Seite, ohne Animation.

Ein Tag **ohne** Lied und Text springt gleich zur Animation.

```json
{ "tag": 16, "titel": "Powerbank", "art": "versteckt",
  "erinnerung": "Der Abend am See, als wir den letzten Bus verpasst haben.",
  "lied_link": "https://open.spotify.com/track/...",
  "lied_warum": "Lief auf unserer ersten langen Autofahrt.",
  "hinweis": "In der Schublade mit den Ladekabeln",
  "mitfinanziert_von": "Mama und Papa" }
```

### `titel_sofort`: wann Kathi die Ueberschrift sieht

Normalerweise erscheint sie erst **am Folgetag** - sonst waere der Titel
bei einem versteckten Geschenk der Spoiler. Mit `"titel_sofort": true`
steht sie schon am Tag selbst da, sinnvoll bei einem Gedicht oder Lied.

### `mitfinanziert_von`: drei Schreibweisen

```json
"mitfinanziert_von": "Mama und Papa"
"mitfinanziert_von": ["Oma", "Opa"]
"mitfinanziert_von": [{ "name": "Mama", "bild_url": "https://.../bilder/mama.jpg" }]
```

Ein Text wird an `und`, Komma, `&` und `+` getrennt - jede Person bekommt
ihren eigenen Kreis. Ohne Foto stehen dort die Anfangsbuchstaben. Du
schreibst **nur die Namen**, "Mitfinanziert von" setzt die App davor.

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

**Keine fremde Musik als Datei hier ablegen.** Das waere oeffentliches
Verbreiten. Praktisch heikel: Eine Beschwerde kann das Repo sperren, und
dann steht mitten im Dezember der ganze Kalender still, weil auch
`content.json` hier liegt. Fuer Lieder darum `lied_link` nach Spotify.
`audio_url` ist nur fuer eigene Aufnahmen gedacht.
