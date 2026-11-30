# adventskalender-inhalte

Die Inhalte fuer Kathis Adventskalender-App. Dieses Repo wird ueber
GitHub Pages ausgeliefert; die App laedt `content.json` bei jedem Start neu.

## Am einfachsten: die Tuerchen-Werkstatt

**<https://juliii161-cyber.github.io/adventskalender-inhalte/werkstatt/>**

Die Seite liegt in diesem Repo unter `werkstatt/index.html` und wird ueber
GitHub Pages ausgeliefert. Laptop und Handy, einfach die Adresse aufrufen.

> Die aeltere Fassung als Claude-Artifact
> (<https://claude.ai/artifact/LPPcpgF112qsawmimtfXCJ>) kann **nicht**
> speichern: Ein Artifact laeuft in einem abgeschotteten Rahmen, der gar
> keine Abrufe nach aussen zulaesst -- auch nicht zu GitHub. Genau darum
> steht die Werkstatt jetzt hier.

Dort stehen alle 24 Tuerchen als Kalender, mit Vorschau, wie es bei Kathi
aussieht. Ausfuellen und unten auf **Auf GitHub speichern** druecken -
die Werkstatt schreibt `content.json` selbst in dieses Repo. Kein JSON von
Hand, kein Kopieren.

Dafuer braucht die Werkstatt einmalig einen **Fine-grained Token** mit
`Contents: Read and write`, und zwar **nur auf dieses Repo**. Wie man ihn
anlegt, steht in der Werkstatt unter "Wie ich den Schluessel anlege". Er
liegt allein im localStorage des Browsers - nicht in diesem Repo, nicht im
Seitencode, nicht in einem Commit.

**Bilder und Tonaufnahmen** laedt die Werkstatt genauso hoch: beim
jeweiligen Feld auf "Datei auswaehlen", fertig. Der Dateiname traegt sich
selbst ein, grosse Bilder werden vorher verkleinert.

Die Notloesung bleibt: Text kopieren und hier im GitHub-Editor einsetzen.

**Der Entwurf liegt im localStorage des Browsers**, in dem du arbeitest.
Auf einem anderen Geraet holt die Werkstatt beim ersten Oeffnen den Stand
aus `content.json` -- der ist also die eigentliche Quelle, nicht der
Entwurf.

Die Seite traegt `noindex`, taucht also nicht in Suchmaschinen auf. Wer
die Adresse kennt, kann sie aber oeffnen: Das Repo ist oeffentlich, und
die Planungsnotizen (Preise, wer zahlt) stehen mit drin.

## Wie es benutzt wird

Nach dem Speichern braucht GitHub Pages **etwa eine Minute**, bis die neue
Datei ausgeliefert wird. Danach ist sie in der App sichtbar, sobald diese
neu gestartet oder aus dem Hintergrund geholt wird. Die App muss dafuer
**nicht** neu installiert werden.

Die App holt die Datei bei jedem Start und bei jeder Rueckkehr neu, und
zwar ausdruecklich **an jedem Zwischenspeicher vorbei**. Welcher Stand
geladen ist, steht in der App unter Einstellungen -> "Stand der Inhalte"
(dort erscheint das Feld `aktualisiert`).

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

**Schritt 1 - die Animation.** Rubbeln, aufreissen, Schleife ziehen.

**Schritt 2 - das Geschenk**

1. Titel, Text, Bild, `hinweis`, `datum_uebergabe`, `noch_etwas`
2. **`mitfinanziert_von`** - mit einem kleinen runden Bild pro Person

Darunter ein Knopf. Was darauf steht, haengt von der `art` ab:

| `art` | auf dem Knopf |
|---|---|
| `mitbringen` | Zur Entschaedigung noch ein Lied |
| sonst | Und jetzt noch dein Lied |

**Schritt 3 - das Persoenliche**

3. **Das Lied** - `lied_link` und `lied_warum`. Der Knopf "Anhoeren"
   oeffnet Kathis Spotify-App. Steht vor dem Text, damit sie Play
   druecken und dann lesen kann, waehrend die Musik laeuft.
4. **`erinnerung`** - eine Erinnerung, oder etwas, das du an ihr magst.
   Ueberschrift in der App: "FUER DICH"

Beim Nachlesen steht alles auf einer Seite, ohne Animation.

Ein Tag **ohne** Lied und Erinnerung bekommt gar keinen Knopf.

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

Am einfachsten direkt aus der Werkstatt hochladen - beim Feld auf
**Datei auswaehlen**. Sie legt die Datei in `bilder/` bzw. `audio/` ab und
traegt den Namen ein. Bilder ueber 900 kB werden dabei auf hoechstens
1600 Pixel verkleinert, damit Kathi keine Megabytes laedt.

Von Hand geht es auch: Datei in `bilder/` bzw. `audio/` legen und die
vollstaendige Pages-URL in `bild_url` / `audio_url` eintragen:

```
https://juliii161-cyber.github.io/adventskalender-inhalte/bilder/tag09.jpg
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
