# Carte du monde façon métro

[English](README.md)

Une carte du monde dessinée comme un plan de métro : droites, angles à 45°, arrondis et stations carrées. On y suit huit grandes lignes, et on y crée son propre réseau.

![La carte du monde avec huit grandes lignes en couleur](carte-monde.svg)

## Essayer

**En ligne :** [carl-lambert.github.io/metro-world-map/fr.html](https://carl-lambert.github.io/metro-world-map/fr.html)

**Sans connexion :** télécharge le dossier, puis ouvre `fr.html` dans un navigateur. Rien à installer.

- `fr.html` présente le projet.
- `carte-monde-interactive.html` est la carte. Ce fichier suffit à lui seul.
- `world-map-interactive.html` est la même carte en anglais.

## Créer son réseau

1. Dans la carte, clique sur **Modifier**.
2. Place tes villes et relie-les.
3. Sous **Légende**, nomme jusqu'à 3 signes, puis coche-les ville par ville.
4. Sous **Partager mon réseau**, donne un titre, puis clique sur **Copier le lien de mon réseau**.

Le réseau est rangé dans le lien : il n'y a pas de fichier à héberger. Pour un très grand réseau, utilise plutôt **Créer le fichier**.

Pour ouvrir le fichier de quelqu'un d'autre : **Modifier**, puis **Ouvrir un réseau**. Le format et ses 21 règles sont dans [regles-reseau.md](regles-reseau.md).

## Mettre son réseau sur son site

```html
<iframe src="https://carl-lambert.github.io/metro-world-map/carte-monde-interactive.html?reseau=https://ton-site.org/mon-reseau.json"
  title="Carte de mon réseau" width="100%" height="700" style="border:0"></iframe>
```

Le guide complet : [Pour les développeurs](https://carl-lambert.github.io/metro-world-map/developpeurs.html).

## Exemples

| Fichier | Contenu |
|---|---|
| [exemple-reseau.json](exemples/exemple-reseau.json) | Un petit réseau pour débuter |
| [exemple-marin.json](exemples/exemple-marin.json) | Quatre routes de la mer |
| [exemple-colomb.json](exemples/exemple-colomb.json) | Les quatre voyages de Christophe Colomb |
| [exemple-magellan.json](exemples/exemple-magellan.json) | Le premier tour du monde, de Magellan à Elcano |
| [exemple-gama.json](exemples/exemple-gama.json) | Les trois voyages de Vasco de Gama |

Les mêmes exemples existent en anglais dans le dossier `exemples`.

## Vie privée

La carte n'envoie rien sur Internet. Si l'adresse indique un réseau, elle télécharge seulement ce fichier. Ton travail est gardé dans ton navigateur, sur ton appareil.

## Limites connues

- La carte française et la carte anglaise gardent chacune leur travail. Pour passer de l'une à l'autre, crée un fichier de réseau puis ouvre-le.
- Douze micro-États ne sont pas dessinés, pour rester lisible.
- Les tracés sont simplifiés. Ils ne servent pas à naviguer.

## Licences

Le code est sous licence MIT, le dessin de la carte sous CC BY 4.0, la police Brusseleir sous SIL Open Font License 1.1. Le détail est dans [LICENCES.md](LICENCES.md).

Pour citer le dessin : « Carte du monde façon métro, Carl Lambert, CC BY 4.0 ».
