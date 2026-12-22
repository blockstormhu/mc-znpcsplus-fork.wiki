# Installation

## Requirements

| | |
|---|---|
| Server software | Spigot, Paper, Folia (`folia-supported: true` in `plugin.yml`), ArcLight according to upstream's README |
| Minecraft | 1.8 to 26.4, one jar for all of them (this fork was tested on 1.8.8, 26.1.2 and 26.4.1; Folia was not tested) |
| Java | 8 or newer (whatever your server version needs) |
| Required plugins | None. PacketEvents and the other libraries are shaded into the jar |
| Optional plugins | [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) for placeholders in holograms, names, the tab list and some actions |

`plugin.yml` also lists ServersNPC, ProtocolLib, ProtocolSupport, ViaVersion, ViaBackwards, ViaRewind and
Geyser-Spigot as soft dependencies. They are only there so ZNPCsPlus loads after them; none of them is needed.

## Getting the plugin

Download the jar from the [releases of this fork](https://github.com/BlockStormHU/mc-znpcsplus-fork/releases). Each
release also has a `SHA256SUMS` file. With both files in the same folder, `sha256sum --check SHA256SUMS` tells you if
the download is intact.

Upstream publishes its own builds on [SpigotMC](https://www.spigotmc.org/resources/znpcsplus.109380/) and
[Jenkins](https://ci.pyr.lol/job/ZNPCsPlus/). They don't have the changes of this fork.

## Installing

1. Put the jar into your server's `plugins` folder.
2. Restart the server. Don't use `/reload`.
3. Edit `plugins/ZNPCsPlus/config.yaml` if needed (see [Configuration](Configuration)), then run `/npc reloadconfig`
   or restart.
4. Give yourself the `znpcsplus.command.npc` permission (operators have it by default) and run `/npc` to see the
   command list. See [Commands and Permissions](Commands-and-Permissions).

Coming from upstream's ZNPCsPlus 2.x: stop the server, replace the old jar and start again. The NPCs and the config stay
as they are. Make sure that only one ZNPCsPlus jar is in the `plugins` folder.

Upgrading from ZNPCsPlus 1.x: when the plugin finds an old `plugins/ZNPCsPlus/data.json` (and no `data` folder), it
moves the old folder to `plugins/ZNPCsPlusLegacy` and converts the NPCs automatically on startup. If that fails, the
error is written to `conversion.log` in the plugin folder.

## Building from source

The project uses Gradle (wrapper included, Gradle 8.5) with two modules, `api` and `plugin`.

You need a **JDK 21**. The code is compiled for Java 8, so the jar runs on old servers too.

```bash
git clone https://github.com/BlockStormHU/mc-znpcsplus-fork.git
cd mc-znpcsplus-fork
./gradlew build
```

The build also runs the unit tests. The plugin jar is in `plugin/build/libs/` (built by the Shadow plugin, with all
libraries relocated inside it). Set the version with `-PpluginVersion=<version>`.

For testing, `./gradlew :plugin:runServer` starts a local Paper 26.4.1 test server with the plugin, using Java 25
(the run-paper Gradle plugin downloads the server).
