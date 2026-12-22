# ZNPCsPlus

ZNPCsPlus is a Spigot plugin for creating NPCs: fake entities (player NPCs with skins, villagers, zombies and most
other entity types) that players can click to run commands, receive messages or switch servers on a proxy network.
NPCs are sent to players as packets only, so they are not real entities in the world. NPCs can carry holograms, look
at nearby players, be hidden behind a permission and be stored in YAML, SQLite or MySQL.

This repository is BlockStorm's fork of [Pyrbu/ZNPCsPlus](https://github.com/Pyrbu/ZNPCsPlus), the project by Pyr and
D3v1s0m.

## What this fork changes

- Support for Minecraft 26.3 and 26.4, and left clicks that work again since 26.1
- A player can only click NPCs that they can see and reach
- NPCs that can't be loaded are never overwritten, and a save is stored completely or not at all
- Fixes for imports, commands, skins, holograms and errors when NPCs change while players join
- An update notice that looks at the releases of this fork

The [README](https://github.com/BlockStormHU/mc-znpcsplus-fork#-what-this-fork-changes) has the full list. Both the NPC
files and the config are the same as upstream's, so you can switch in either direction by replacing the jar.

The pages in this wiki were written against the source code of this fork (version `2.1.0-bs.1`). Where they disagree
with upstream's own [wiki](https://github.com/Pyrbu/ZNPCsPlus/wiki), the code was taken as correct.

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
