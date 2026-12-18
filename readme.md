# Minecraft plugins

Kotlin plugins for the Minecraft server of my small online community, [cactu.cc](https://cactu.cc). They add railways with automatic routing, satellite maps of the world, locked dimensions and a link between the game and the website's backend.

They are made for one server, but each plugin is a separate Maven project, so you can build only the ones you need.

## Plugins

| Plugin | What it does |
| --- | --- |
| [`ccSatellite`](ccSatellite) | Players build satellite stations, and the plugin draws a top-down map of the terrain around them |
| [`ccReporter`](ccReporter) | Reports advancements, deaths, joins and quits to the backend |
| [`ccApiLink`](ccApiLink) | The HTTP connection to the backend, used by the two plugins above |
| [`ccRails`](ccRails) | Railway stations: click a rail with a book that names a station, and the minecart finds its way there |
| [`ccCreative`](ccCreative) | A separate creative world with its own inventory and a protected spawn. `/creative` switches between the worlds |
| [`ccDimensions`](ccDimensions) | Keeps the Nether and the End closed until players open them with special tasks |
| [`ccQol`](ccQol) | Tombstones for valuable items, decorative heads, mannequins and banners worn as hats |
| [`ccChat`](ccChat) | Chat format, private messages, clickable links and highlighted player names |
| [`ccSpawn`](ccSpawn) | Gives each new player a random spawn point, away from other players when possible |
| [`ccBoats`](ccBoats) | Riding a boat on ice slowly freezes the player |
| [`ccBase`](ccBase) | An empty plugin that only writes to the log |

Most in-game messages are in Polish.

## How it works with the website

```mermaid
flowchart LR
  subgraph server [Minecraft server]
    reporter[ccReporter] --> link[ccApiLink]
    satellite[ccSatellite] --> link
  end
  link -- game events and maps --> backend[cactu.cc backend]
  backend -- game events --> bot[Discord bot]
  backend -- maps --> website[cactu.cc website]
```

- **`ccApiLink`** is only the connection and holds no game logic. It sends requests in the background, so the server does not wait for them, and tries again when the backend is down.
- **`ccReporter`** listens to game events and hands them to `ccApiLink`. When a player reconnects many times in a row, it waits and reports only the final state.
- **`ccSatellite`** draws the maps for the satellite page of the website. It also keeps them as PNG files on the server.

## The satellite maps

A station is a structure in the game: an amethyst block with a lodestone and a lightning rod on top, surrounded by rings of copper blocks. More rings give a larger radius.

Drawing a map means reading a lot of blocks, and the server does this safely only on its main thread. The plugin splits the work to avoid lag:

1. It waits until the last player leaves the server.
2. It loads the chunks asynchronously and takes a snapshot of each one on the main thread.
3. It draws the image from the snapshots on another thread, one pixel per block.

The colours come from Minecraft's own map colours. Slopes, shadows, water depth and altitude are added on top, so hills and shores are easy to see. Chunks that do not exist yet are never generated and stay transparent.

## Build

You need JDK 25 and Maven. `ccSatellite` and `ccReporter` use `ccApiLink`, and `ccDimensions` uses `ccSpawn`, so install those two first:

```sh
git clone https://github.com/Evolveye/minecraft-plugins.git
cd minecraft-plugins
mvn -f ccApiLink/pom.xml install
mvn -f ccSpawn/pom.xml install
```

Then build any plugin:

```sh
mvn -f ccSatellite/pom.xml package
```

The `.jar` file is in the plugin's `target` folder. Copy it to the `plugins` folder of a [Paper](https://papermc.io) server, together with the plugins it depends on.

| Paper version in `pom.xml` | Plugins |
| --- | --- |
| 26.3 or newer | `ccApiLink`, `ccQol`, `ccReporter`, `ccSatellite` |
| 26.1.2 | `ccCreative`, `ccRails` |
| 1.21.11 | `ccBase`, `ccBoats`, `ccChat`, `ccDimensions`, `ccSpawn` |

`ccApiLink` also needs two settings: the backend address (`backend-origin` in its `config.yml`) and the secret in the environment variable `CC_API_LINK__EXTERNAL_API_SECRET`. Without the secret it turns itself off, and so do `ccReporter` and `ccSatellite`.

Plans for the future are in [TODO.md](TODO.md).

## License

ISC
