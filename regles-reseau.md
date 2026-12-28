# Créer son réseau : les règles (version 1)

Pour ouvrir un fichier : dans `carte-monde-interactive.html`, clique sur **Modifier**, puis **Ouvrir un réseau**.
Pour débuter, copie `exemples/exemple-reseau.json` et change les villes.

Pour créer un fichier sans écrire de JSON : dessine ta ligne sur la carte, puis, dans **Modifier**, remplis **Créer le fichier de mon réseau** et clique sur **Créer le fichier**.
Tes notes de ville n'y sont ajoutées que si tu coches la case.

Pour les signes : dans **Modifier**, nomme jusqu'à 3 signes sous **Légende**, puis clique sur une ville et coche les siens.

## L'idée

Un réseau = un fichier texte `.json`. On l'ouvre dans la carte, elle dessine.
L'auteur donne les villes et les liaisons. La carte s'occupe du style : droites, 45°, arrondis, stations carrées.

## Exemple complet

```json
{
  "format": "carte-reseau",
  "version": 1,
  "titre": "Mon réseau",
  "auteur": "Prénom ou organisation",
  "source": "https://exemple.org/mes-donnees",
  "date": "2026-12-28",
  "licence": "CC-BY-4.0",
  "signes": {
    "principal": { "nom": "Site principal", "dessin": "plein" },
    "relais": { "nom": "Relais", "dessin": "vide" }
  },
  "villes": [
    { "id": "paris", "nom": "Paris", "pays": "FR", "lat": 48.86, "lon": 2.35, "signes": ["principal"], "texte": "Le point de départ." },
    { "id": "londres", "nom": "Londres", "pays": "GB", "lat": 51.51, "lon": -0.13, "signes": ["relais"] },
    { "id": "new-york", "nom": "New York", "pays": "US", "lat": 40.71, "lon": -74.01, "signes": ["relais"] }
  ],
  "lignes": [
    {
      "nom": "Atlantique",
      "couleur": "#0050d7",
      "texte": "De Paris à New York, par Londres",
      "liaisons": [
        { "de": "paris", "a": "londres" },
        { "de": "londres", "a": "new-york", "style": "pointille", "par": [[-20, 49]] }
      ]
    }
  ]
}
```

## Les règles

### Le fichier
1. `format`, `version`, `titre`, `villes` et `lignes` sont obligatoires. `titre` : 80 caractères au maximum.
2. `auteur`, `source`, `date` et `licence` sont facultatifs, mais affichés dans le panneau s'ils sont là.
3. 2 Mo au maximum, en UTF-8.

### Les villes
4. `id`, `nom`, `lat` et `lon` sont obligatoires. `lat` et `lon` sont des nombres, sans guillemets.
5. `id` est unique : minuscules sans accent, chiffres et tirets.
6. `lat` va de -90 à 90, `lon` de -180 à 180, en degrés décimaux.
7. `pays` est le code à deux lettres (FR, BE, US). Si la carte connaît déjà la ville à cet endroit, elle utilise sa position à elle.
8. Une ville côtière qui tombe dans l'eau est ramenée sur la terre la plus proche. Sans terre proche, elle reste dans l'eau et la carte le signale.
9. `texte` : une phrase, 200 caractères au maximum.
10. 500 villes au maximum.

### Les signes
11. Quatre dessins : `plein`, `vide`, `petit`, et `aucun` pour un simple passage. Sans signe, la ville est un carré vide.
12. Trois signes au maximum par fichier, tous carrés, avec chacun son dessin. Une ville peut en avoir plusieurs : ils se superposent.

### Les lignes
13. `nom` (60 caractères), `couleur` et `liaisons` sont obligatoires. `texte` : 120 caractères au maximum. 50 lignes au maximum. Une ligne peut aussi avoir `villes`, une liste d'`id` : elle fixe l'ordre des étapes et montre des villes sans liaison.
14. `couleur` s'écrit `#rrggbb`.
15. `de` et `a` reprennent l'`id` d'une ville du fichier.
16. `style` vaut `normal` (par défaut), `branche` (teinte foncée) ou `pointille`.
17. `par` donne des points de passage `[lon, lat]`, par exemple pour contourner une côte. 60 au maximum.
18. Une liaison qui traverse le Pacifique sort d'un bord de la carte et rentre de l'autre.

### Ce que la carte garantit
19. Une erreur n'efface rien. La carte dit quelle règle n'est pas respectée, et à quel endroit. Un champ inconnu est ignoré et signalé.
20. Le fichier ne contient que des données : aucun code n'est exécuté, rien n'est envoyé sur Internet. Ta carte en cours est mise de côté, et revient quand tu fermes le réseau.
21. Un fichier version 1 restera lisible par les versions suivantes.

## Le choix du JSON

- **JSON** : précis, vérifiable automatiquement, déjà utilisé par le bouton « Sauvegarde JSON ».
- **Tableur (CSV)** : plus simple pour débuter. Pas encore lu par la carte.
- **GeoJSON** : standard des cartes, mais sans notion de ligne, de couleur ni de station. Pas encore lu par la carte.

## Rendre la carte libre

| Partie | Licence | Ce que ça permet |
|---|---|---|
| Le code | MIT | Tout, en gardant la mention de l'auteur |
| Le dessin de la carte | CC BY 4.0 | Réutiliser et modifier, en citant l'auteur |
| La police Brusseleir | OFL (déjà la sienne) | Rien à changer, joindre son texte de licence |
| Les réseaux | Choisie par chaque auteur | Champ `licence` du fichier |

Le détail est dans `LICENCES.md`.
