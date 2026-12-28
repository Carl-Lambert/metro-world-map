# Create your network: the rules (version 1)

To open a file: in `world-map-interactive.html`, click **Edit**, then use **Open a network**.
To get started, copy `exemples/example-network.json` and change the cities.

To create a file without writing JSON: draw your line on the map, then, in **Edit**, fill in **Create my network file** and click **Create the file**.
Your city notes are only included if you tick the box.

For symbols: in **Edit**, name up to 3 symbols under **Legend**, then click a city and tick the ones it should have.

## The idea

One network = one `.json` text file. You open it in the map, and the map draws it.
The author gives the cities and the links. The map takes care of the style: straight lines, 45° angles, rounded corners, square stations.

The field names are in French, so that the same file works in both the French and English maps.

## Full example

```json
{
  "format": "carte-reseau",
  "version": 1,
  "titre": "My network",
  "auteur": "First name or organisation",
  "source": "https://example.org/my-data",
  "date": "2026-12-28",
  "licence": "CC-BY-4.0",
  "signes": {
    "main": { "nom": "Main site", "dessin": "plein" },
    "relay": { "nom": "Relay", "dessin": "vide" }
  },
  "villes": [
    { "id": "paris", "nom": "Paris", "pays": "FR", "lat": 48.86, "lon": 2.35, "signes": ["main"], "texte": "The starting point." },
    { "id": "london", "nom": "London", "pays": "GB", "lat": 51.51, "lon": -0.13, "signes": ["relay"] },
    { "id": "new-york", "nom": "New York", "pays": "US", "lat": 40.71, "lon": -74.01, "signes": ["relay"] }
  ],
  "lignes": [
    {
      "nom": "Atlantic",
      "couleur": "#0050d7",
      "texte": "From Paris to New York, via London",
      "liaisons": [
        { "de": "paris", "a": "london" },
        { "de": "london", "a": "new-york", "style": "pointille", "par": [[-20, 49]] }
      ]
    }
  ]
}
```

## The field names

| In the file | Meaning |
|---|---|
| `titre`, `auteur`, `source`, `date`, `licence` | Title, author, source, date, licence |
| `signes` | Symbols |
| `villes` | Cities |
| `lignes` | Lines |
| `nom`, `texte` | Name, text |
| `dessin` | Drawing: `plein` (solid), `vide` (hollow), `petit` (small), `aucun` (none) |
| `pays`, `lat`, `lon` | Country, latitude, longitude |
| `couleur` | Colour |
| `liaisons` | Links |
| `de`, `a`, `par` | From, to, by way of |
| `style` | `normal`, `branche` (branch), `pointille` (dashed) |

## The rules

### The file
1. `format`, `version`, `titre` (title), `villes` (cities) and `lignes` (lines) are required. `titre`: 80 characters at most.
2. `auteur`, `source`, `date` and `licence` are optional, but shown in the panel when present.
3. 2 MB at most, in UTF-8.

### Cities
4. `id`, `nom` (name), `lat` and `lon` are required. `lat` and `lon` are numbers, without quotes.
5. `id` is unique: lower case without accents, digits and hyphens.
6. `lat` goes from -90 to 90, `lon` from -180 to 180, in decimal degrees.
7. `pays` is the two-letter country code (FR, BE, US). If the map already knows the city at that place, it uses its own position.
8. A coastal city that falls in the water is moved to the nearest land. With no land nearby, it stays in the water and the map says so.
9. `texte`: one sentence, 200 characters at most.
10. 500 cities at most.

### Symbols
11. Four drawings: `plein` (solid), `vide` (hollow), `petit` (small), and `aucun` (none) for a simple waypoint. Without a symbol, the city is a hollow square.
12. Three symbols at most per file, all square, each with its own drawing. A city can have several: they stack.

### Lines
13. `nom` (60 characters), `couleur` (colour) and `liaisons` (links) are required. `texte`: 120 characters at most. 50 lines at most. A line can also have `villes`, a list of `id`s: it sets the order of the stops and shows cities without links.
14. `couleur` is written `#rrggbb`.
15. `de` (from) and `a` (to) use the `id` of a city in the file.
16. `style` is `normal` (default), `branche` (darker shade) or `pointille` (dashed).
17. `par` gives waypoints `[lon, lat]`, for example to go around a coast. 60 at most.
18. A link that crosses the Pacific leaves one edge of the map and comes back on the other.

### What the map guarantees
19. An error erases nothing. The map says which rule is broken, and where. An unknown field is ignored and reported.
20. The file contains only data: no code is run, nothing is sent over the Internet. Your current map is set aside, and comes back when you close the network.
21. A version 1 file will stay readable by later versions.

## Why JSON

- **JSON**: precise, can be checked automatically, already used by the “JSON backup” button.
- **Spreadsheet (CSV)**: easier to start with. The map cannot read it yet.
- **GeoJSON**: a standard for maps, but with no notion of line, colour or station. The map cannot read it yet.

## Keeping the map free

| Part | Licence | What it allows |
|---|---|---|
| The code | MIT | Anything, as long as the author’s notice is kept |
| The map drawing | CC BY 4.0 | Reuse and change it, crediting the author |
| The Brusseleir typeface | OFL (its own licence) | Nothing to change, include its licence text |
| Networks | Chosen by each author | The file’s `licence` field |

See `LICENCES.en.md` for details.
