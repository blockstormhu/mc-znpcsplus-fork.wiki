# Installation

## Requirements

| | |
|---|---|
| Server software | Spigot, Paper, Folia (`folia-supported: true` in `plugin.yml`), ArcLight according to upstream's README |
| Minecraft | 1.8 to 26.2 according to upstream's README (the Spigot page lists tested versions up to 1.21) |
| Java | 8 or newer (whatever your server version needs) |
| Required plugins | None. PacketEvents and the other libraries are shaded into the jar |
| Optional plugins | [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) for placeholders in holograms, names, the tab list and some actions |

`plugin.yml` also lists ServersNPC, ProtocolLib, ProtocolSupport, ViaVersion, ViaBackwards, ViaRewind and
Geyser-Spigot as soft dependencies. They are only there so ZNPCsPlus loads after them; none of them is needed.

## Getting the plugin

This fork publishes no releases and has no CI. Since it has no code changes, use upstream's builds:

| Source | What you get |
|---|---|
| [SpigotMC resource](https://www.spigotmc.org/resources/znpcsplus.109380/) (upstream) | Latest stable release (2.0.0 at the time of writing) |
| [GitHub releases](https://github.com/Pyrbu/ZNPCsPlus/releases) (upstream) | Same stable releases (latest: v2.0.0) |
| [Jenkins](https://ci.pyr.lol/job/ZNPCsPlus/) (upstream) | Development builds of the `2.X` branch, version `2.1.0-SNAPSHOT` |

The source in this repository is version `2.1.0`, which is newer than the last stable release. If you need what is in
this repository, take a Jenkins build or build it yourself (below).

## Installing

1. Put the jar into your server's `plugins` folder.
2. Restart the server. Don't use `/reload`.
3. Edit `plugins/ZNPCsPlus/config.yaml` if needed (see [Configuration](Configuration)), then run `/npc reloadconfig`
   or restart.
4. Give yourself the `znpcsplus.command.npc` permission (operators have it by default) and run `/npc` to see the
   command list. See [Commands and Permissions](Commands-and-Permissions).

Upgrading from ZNPCsPlus 1.x: when the plugin finds an old `plugins/ZNPCsPlus/data.json` (and no `data` folder), it
moves the old folder to `plugins/ZNPCsPlusLegacy` and converts the NPCs automatically on startup. If that fails, the
error is written to `conversion.log` in the plugin folder.

## Building from source

The project uses Gradle (wrapper included, Gradle 8.5) with two modules, `api` and `plugin`.

Requirements:

- A JDK to run Gradle (8 to 21).
- A **JDK 8** installed on the machine. The build uses a Java 8 toolchain and no toolchain download is configured, so
  Gradle must be able to find an installed JDK 8 (it detects common install locations; otherwise set
  `org.gradle.java.installations.paths` in `~/.gradle/gradle.properties`).

```bash
git clone https://github.com/BlockStormHU/mc-znpcsplus-fork.git
cd ZNPCsPlus
./gradlew build
```

The plugin jar is `plugin/build/libs/ZNPCsPlus-2.1.0.jar` (built by the Shadow plugin, with all libraries relocated
inside it). The version comes from `build.gradle`; when the `BUILD_ID` environment variable is set (as on Jenkins) it
gets a `-SNAPSHOT` suffix.

For testing, `./gradlew :plugin:runServer` starts a local Paper 1.21.11 test server with the plugin, using Java 21
(the run-paper Gradle plugin downloads the server).
