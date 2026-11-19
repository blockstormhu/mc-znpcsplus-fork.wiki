# ZNPCsPlus

ZNPCsPlus is a Spigot plugin for creating NPCs: fake entities (player NPCs with skins, villagers, zombies and most
other entity types) that players can click to run commands, receive messages or switch servers on a proxy network.
NPCs are sent to players as packets only, so they are not real entities in the world. NPCs can carry holograms, look
at nearby players, be hidden behind a permission and be stored in YAML, SQLite or MySQL.

This repository is BlockStorm's fork of [Pyrbu/ZNPCsPlus](https://github.com/Pyrbu/ZNPCsPlus), the project by Pyr and
D3v1s0m.

## What this fork changes

Nothing. The fork has no code changes: it is a mirror of upstream's `2.X` branch, kept so BlockStorm can patch the
plugin if it ever needs to. Only the README and this wiki differ from upstream. Bugs in the plugin itself are best
reported [upstream](https://github.com/Pyrbu/ZNPCsPlus/issues).

The pages in this wiki were written against the source code in this repository (plugin version `2.1.0`). Where they
disagree with upstream's own [wiki](https://github.com/Pyrbu/ZNPCsPlus/wiki), the code was taken as correct.

## Pages

- [Installation](Installation): requirements, where to download the plugin, how to build it from source
- [Commands and Permissions](Commands-and-Permissions): the `/npc` command tree, actions, holograms, skins, key properties and permissions
- [Configuration](Configuration): `config.yaml`, storage types, data folder layout, importing from other NPC plugins
- [Original README](Original-README): the upstream README, unchanged

For the complete lists of NPC types and properties, see upstream's wiki pages
[NPC Types](https://github.com/Pyrbu/ZNPCsPlus/wiki/NPC-Types) and
[Properties](https://github.com/Pyrbu/ZNPCsPlus/wiki/Properties). For the Java API, see upstream's
[API page](https://github.com/Pyrbu/ZNPCsPlus/wiki/API). Those pages are maintained upstream and may not match the
current code exactly.
