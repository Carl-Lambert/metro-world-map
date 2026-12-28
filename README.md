# Metro-style world map

[Français](README.fr.md)

A world map drawn like a metro map: straight lines, 45° angles, rounded corners and square stations. Follow eight famous lines, or create your own network.

![World map with eight famous lines in colour](carte-monde.svg)

## Try it

**Online:** [carl-lambert.github.io/metro-world-map](https://carl-lambert.github.io/metro-world-map/)

**Offline:** download the folder, then open `index.html` in a browser. There is nothing to install.

- `index.html` presents the project.
- `world-map-interactive.html` is the map. It works on its own.
- `carte-monde-interactive.html` is the same map in French.

## Create your network

1. In the map, click **Edit**.
2. Place your cities and connect them.
3. Under **Legend**, name up to 3 symbols, then tick them city by city.
4. Under **Share my network**, give it a title, then click **Copy the link to my network**.

The network is stored in the link itself, so there is no file to host. For a very large network, use **Create the file** instead.

To open someone else's file: **Edit**, then **Open a network**. The format and its 21 rules are in [network-rules.md](network-rules.md).

## Put your network on your site

```html
<iframe src="https://carl-lambert.github.io/metro-world-map/world-map-interactive.html?network=https://your-site.org/my-network.json"
  title="Map of my network" width="100%" height="700" style="border:0"></iframe>
```

Full guide: [For developers](https://carl-lambert.github.io/metro-world-map/developers.html).

## Examples

| File | Content |
|---|---|
| [example-network.json](exemples/example-network.json) | A small network to start with |
| [example-sea-routes.json](exemples/example-sea-routes.json) | Four sea routes |
| [example-columbus.json](exemples/example-columbus.json) | The four voyages of Christopher Columbus |
| [example-magellan.json](exemples/example-magellan.json) | The first voyage around the world, from Magellan to Elcano |
| [example-da-gama.json](exemples/example-da-gama.json) | The three voyages of Vasco da Gama |

## Privacy

The map sends nothing over the Internet. If the address names a network, it only downloads that file. Your work is kept in your browser, on your device.

## Known limits

- The English and French maps each keep their own work. To move from one to the other, create a network file and open it.
- Twelve microstates are left out to keep the map readable.
- Routes are simplified and not for navigation.

## Licences

The code is under the MIT licence, the map drawing under CC BY 4.0, and the Brusseleir typeface under the SIL Open Font License 1.1. See [LICENCES.en.md](LICENCES.en.md).

To credit the drawing: "Metro-style world map, Carl Lambert, CC BY 4.0".
