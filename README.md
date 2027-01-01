# JourneyMapEnhancements

A small client-side Fabric mod that makes [JourneyMap](https://modrinth.com/mod/journeymap) nicer to use on servers.

Servers can tell JourneyMap to turn off the minimap, hide your coordinates, block cave mapping, limit the radar, and so on. This mod ignores those instructions on your end, so JourneyMap behaves the way it does in singleplayer. It also adds a 3D speed readout and fixes one minor minimap annoyance.

JourneyMap is not included. You need to install it yourself.

## What it does

### Ignores server restrictions

When a server sends its JourneyMap settings to your game, the mod overrides them before JourneyMap applies them:

- **General:** JourneyMap and the minimap are always on, and your coordinates are always shown.
- **Mapping:** surface, topographic, biome and cave mapping are all allowed, and the render range limits are removed.
- **Waypoints:** waypoints, in-game beacons, death points and multiplayer settings are all allowed.
- **Radar:** the radar is on for players (with their names), villagers, animals and mobs. The radar range is raised to 512 blocks horizontally and 320 vertically, and each category can show up to 128 entities.

### Movement Speed (3D) info slot

JourneyMap's built-in Movement Speed slot only counts horizontal movement. This mod adds a second slot that also counts vertical movement, so falling, flying and climbing show up in the number. It displays as `Speed (3D): 12.34 blocks/sec`.

To use it, open JourneyMap's minimap settings and pick **Movement Speed (3D)** for one of the info slots. The mod also renames the built-in slot to **Movement Speed (2D)** so the two are easy to tell apart.

### Minimap font scale fix

When another player is outside the minimap's area, JourneyMap pins them to the edge of the map. Their name used to shrink to a tiny size there. It now uses the font scale you set for the minimap.

## What it can't change

Some restrictions are enforced by the server, so changing them on your side would do nothing. The mod leaves these alone:

- Teleporting from the map
- Player radar data the server filters out (you only see the players it sends you)
- Global-waypoints-only mode

## Requirements

- Minecraft 26.4.1
- Fabric Loader 0.19.5 or newer
- Java 25 or newer
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [JourneyMap](https://modrinth.com/mod/journeymap) 26.3-6.0.0 or newer (currently built against 26.4.1-6.0.13)

## Installation

1. Install Fabric Loader for Minecraft 26.4.1.
2. Put Fabric API, JourneyMap and the JourneyMapEnhancements jar in your `mods` folder.
3. Start the game.

You only need it on the client. Nothing has to be installed on the server.

If a JourneyMap update changes the code this mod hooks into, the game will refuse to start instead of quietly running without the mod. If that happens, check for an updated version of JourneyMapEnhancements.

## Building from source

```
./gradlew build
```

The jars end up in `build/libs/`. To start a development client, run `./gradlew runClient`.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
